# NEC Aterm WG2600HP2 に OpenWrt を入れた記録

中古で手に入れた WG2600HP2 に OpenWrt 25.12.6 を焼いた。手順書どおりにやれば小一時間で終わる…はずだった。実際は、シリアルの文字化け、出てこない failsafe、root になれない admin シェル、コマンドが封じられた U-Boot と、想定外が次々に出てきて、結局まる半日がかりになった。最終的にちゃんとフラッシュから起動したので、同じ機種で詰まった人のために、ハマりどころを全部残しておく。

> **結果：成功。** フラッシュに焼いた OpenWrt 25.12.6 が、電源を入れるだけで自力起動して LuCI まで出た。

| 項目 | 内容 |
| --- | --- |
| 機種 | NEC Aterm WG2600HP2（SoC: Qualcomm IPQ8065 / ARMv7 2コア） |
| RAM / Flash | 512MB / 32MB SPI-NOR（Cypress S25FL256S） |
| 入れたもの | OpenWrt 25.12.6（ipq806x/generic） |
| 経路 | シリアルコンソール + TFTP |
| 使うイメージ | **無印 WG2600HP 用**（`nec_wg2600hp`）。HP2 専用イメージは無い |

- 体裁のいい HTML 版：[`report.html`](report.html)
- オフライン用 PDF：[`WG2600HP2_OpenWrt_実機レポート.pdf`](WG2600HP2_OpenWrt_実機レポート.pdf)

---

## 先に結論：通った手順だけ

詰まった話は下に全部書く。でも結果だけ知りたい人のために、実際に通ったルートを先に並べておく。前提は「シリアルがつながっていて、純正ファームか U-Boot のどちらかに入れる状態」。

**① U-Boot に入る**
電源を入れた直後から `Esc` を連打。パスワードは `chiron`。

**② U-Boot から initramfs を一発 TFTP 起動**
PC で TFTP サーバを立て、ダウンロードした `...-initramfs-uImage` を `wg2600hp-initramfs.bin` にリネームして置く。PC の LAN は `192.168.0.2`。

```sh
env set serverip 192.168.0.2
env set autostart yes
tftpboot 0x44000000 wg2600hp-initramfs.bin
```

**③ OpenWrt（RAM 上・root）が起動したらバックアップ**
ここからの mtd 番号は OpenWrt initramfs のもの。**純正シェルとは番号も名前も違う**ので注意（後述）。

```sh
echo '/dev/mtd9 0x0 0x10000 0x10000' > /etc/fw_env.config
cat /proc/mtd            # mtd10=PRODUCTDATA, mtd11=ART, mtd14=firmware
dd if=/dev/mtd11 of=/tmp/mtd11_ART.bin
dd if=/dev/mtd10 of=/tmp/mtd10_PRODUCTDATA.bin
dd if=/dev/mtd14 of=/tmp/mtd14_firmware_stock.bin
# → PC へ SCP で回収
```

**④ bootcmd を `nboot` 版に書き換え（これを忘れると焼いても起動しない）**

```sh
fw_setenv bootcmd 'nboot 0x44000000 1 0x860000'
fw_setenv autostart 'yes'
fw_setenv machid 1260
```

**⑤ sysupgrade イメージを送って書き込み**

```sh
# PC側: scp -O ...-nec_wg2600hp-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
sha256sum /tmp/...-sysupgrade.bin   # 公式の値と照合
mtd erase firmware
sysupgrade -n /tmp/...-sysupgrade.bin
```

以上。あとは自動で再起動して OpenWrt が立ち上がる。ここから下は、なぜこの手順になったのかの実録。

---

## 使うイメージの話（と公式 Wiki の罠）

まず大前提。WG2600HP2 専用の OpenWrt イメージは存在しない。ハードがほぼ同じ（コードネーム「ROTARY」が共通）の**無印 WG2600HP 用**を使う。

- 初回起動用：`openwrt-25.12.6-ipq806x-generic-nec_wg2600hp-initramfs-uImage`
- 書き込み用：`openwrt-25.12.6-ipq806x-generic-nec_wg2600hp-squashfs-sysupgrade.bin`

ここで一つ罠がある。OpenWrt 公式 Wiki の WG2600HP2 ページは、別機種の **HP3**（IPQ8062・QCA9984・筐体も別物）の情報とイメージ（`nec_wg2600hp3`）を載せている。中身が HP3 用なので、真に受けて HP3 イメージを焼くと起動しない。別機種イメージの誤焼きは文鎮化に直結するから、ここは本当に気をつけてほしい。必ず無印 `nec_wg2600hp` を使う。実際、自分はこの無印イメージで 25.12.6 が起動して、MAC も LAN ポートも正常に動いている。

問題のページはこれ → [OpenWrt Wiki: NEC Aterm WG2600HP2](https://openwrt.org/toh/nec/aterm_wg2600hp2)。ダウンロードリンク（Install / Upgrade URL）も、TFTP手順のコマンド例のファイル名も `nec_wg2600hp3` を指しているのが確認できる。しかもそのTFTP手順は `setenv` / `saveenv` を前提にしているが、実機のHP2のU-Bootでは `setenv` が Unknown command だった（後述の Phase 4）。要するに「HP3の情報を、動かないコマンドで、HP2のページに貼ってある」状態なので、手順ごと当てにしないほうがいい。

---

## Phase 0 — 変換アダプタで最初のつまずき

USB シリアル変換（CP2102）を挿したらドライバが無くて「コード28」。Silicon Labs 公式の CP210x Universal Windows Driver を入れたら認識した。ここはすぐ解決。

![CP2102 コード28](assets/01-cp2102-code28.png)

---

## Phase 1 — 文字化けとの長い戦い

最初の壁は文字化けだった。原因が3つ重なっていて、1個ずつ潰した。

### ① ボーレートが違う

Tera Term の初期値は 9600bps。これだと全面的に化ける。`設定 → シリアルポート`で 115200bps / 8N1 / フロー制御 none に変えると読めるようになった。

| 9600bps | 115200bps |
| --- | --- |
| ![](assets/02-teraterm-garble.png) | ![](assets/03-bootlog-garble.png) |

### ② ピンを穴に挿してるだけ

基板の UART はスルーホール。オスピンを挿すだけだと、ちょっと振動しただけで接触が切れて、まだ部分的に化ける。GND をしっかり固定するのが一番効いた。

![基板UART](assets/04-board-pins.jpg)

### ③ そもそも入力が届いていなかった

表示は出るのに、こっちのキー入力がルーターに届かない。犯人は変換アダプタ側だった。この手の安いアダプタには TTL / RS-485 切替スイッチと2連の DIP スイッチが付いていて、設定が合っていないと送信ラインが死ぬ。ルーターから外して TX と RX を直結し、キーを打って画面に返るか見る（ループバックテスト）と、「DIP 両方 ON」のときだけ送信できると分かった。ここで初めて双方向で通信できた。

| アダプタ | ループバック成立 |
| --- | --- |
| ![](assets/08-adapter-full.jpg) | ![](assets/09-loopback-qqqq.png) |

`q` を連打して画面に `q` が返ってきた瞬間は、地味だけど一番ほっとした。

---

## Phase 2 — failsafe が出ない

手順書は「起動中に `Press the [f] key ...` が出たら `f` を押して failsafe に入る」という前提。ところがこの個体は案内が出ず、純正ファームが最後まで起動してしまう。純正カーネルを見ると 2020-02-14 ビルド。このバージョンの NEC 純正ファームには、手順書が当てにしている failsafe の入口が無かった、というのが実際のところ。`f` の連打では入れないので、ここは別ルートを探すしかなかった。

![Please press Enter](assets/06-please-press-enter.png)

---

## Phase 3 — admin シェルの行き止まり

純正コンソールで `Enter` を押して Web と同じパスワードを入れると、NEC 純正の admin シェル（BusyBox）に入れた。少し期待したが、ユーザーは uid=100 の admin。U-Boot の環境変数（`/dev/mtd9`）には書けない。`su` も `sudo` も無く、`fw_printenv` に setuid も付いていない。要するに、ここから root には上がれない。admin シェルは深追いせず見切りをつけた。

| admin シェル / id / mtd | 書き込めない・setuid無し |
| --- | --- |
| ![](assets/11-admin-id-mtd.png) | ![](assets/12-fwprintenv-lock.png) |

---

## Phase 4 — U-Boot のロックを剥がす

権限で詰まったので、OS が起動する前の U-Boot を狙う。電源投入直後に `Esc` を連打し、パスワード `chiron` で `boot>` まで入れた。ところが `setenv` を打つと **Unknown command**。NEC がこのコマンドを無効化していて、`help` には名前だけ残っている状態だった。

![setenv unknown](assets/14-uboot-setenv-unknown.png)

`help` を眺めると、`setenv` / `printenv` は封印されているのに、傘にあたる `env` コマンドは生きていた。

> **ここが突破口。`setenv` の代わりに `env set` を使う。**
> 試しに空だった `serverip` を `env set serverip` で入れたら、環境サイズが 255→278 バイトに増えた。ちゃんと書けている。

| env print | env set serverip |
| --- | --- |
| ![](assets/18-envprint-1.png) | ![](assets/20-env-set-serverip.png) |

---

## Phase 5 — 一発 TFTP 起動で OpenWrt へ

PC に TFTP サーバ（Tftpd64）を立て、有線 LAN を `192.168.0.2` に設定。ダウンロードした initramfs を `wg2600hp-initramfs.bin` にリネームして置き、U-Boot から直接起動した。

```sh
# U-Boot (boot>)
env set autostart yes
tftpboot 0x44000000 wg2600hp-initramfs.bin
```

![tftpboot成功](assets/21-tftpboot-ok.png)

7,850,002 バイトの転送が終わると、`autostart=yes` のおかげでそのまま起動して、ついに `root@OpenWrt` が出た。これで admin の権限も U-Boot のロックも関係なくなる。ただし今は RAM 上で動いているだけで、本体はまだ純正のまま。ここが折り返し地点。

![OpenWrt root](assets/23-initramfs-root.png)

---

## Phase 6 — バックアップ（ここの mtd 番号に注意）

焼く前に、32MB フラッシュの大事な領域を `dd` で吸い出す。

ここで一番ハマりやすいのが mtd 番号。**純正シェルと OpenWrt initramfs では、同じ番号が別のパーティションを指す。** 下の2枚を見比べてほしい。

| 純正シェルの `/proc/mtd` | OpenWrt initramfs の `/proc/mtd` |
| --- | --- |
| ![](assets/11-admin-id-mtd.png) | ![](assets/24-proc-mtd.png) |

| | mtd14 | mtd15 | mtd16 | mtd17 |
| --- | --- | --- | --- | --- |
| 純正シェル | HLOS（2MB） | rootfs | rootfs_data | — |
| OpenWrt initramfs | **firmware（約23.6MB）** | kernel | rootfs | rootfs_data |

つまり純正シェルで `dd if=/dev/mtd14` をやると、24MB の firmware じゃなく 2MB の HLOS を吸ってしまう。**バックアップも書き込みも、全部 OpenWrt initramfs を起動してから**やること。なお PRODUCTDATA（mtd10）と ART（mtd11）は両方の環境で同じ番号なので、そこは気にしなくていい。

```sh
echo '/dev/mtd9 0x0 0x10000 0x10000' > /etc/fw_env.config
cat /proc/mtd
hexdump -C /dev/mtd9     # 全て ff なら U-Boot環境は未書き込み（後述）
dd if=/dev/mtd11 of=/tmp/mtd11_ART.bin
dd if=/dev/mtd10 of=/tmp/mtd10_PRODUCTDATA.bin
dd if=/dev/mtd14 of=/tmp/mtd14_firmware_stock.bin
```

![バックアップ](assets/28-backup-dd.png)

吸い出したら SSH 経由で PC に SCP 回収して、サイズが合っているか確認（ART=262,144 / PRODUCTDATA=196,608 / firmware=24,772,608 バイト）。

ART（無線のキャリブレーション）と PRODUCTDATA（MAC など）は、この個体だけの値で、消すと二度と戻せない。作業 PC だけじゃなく、別のドライブかクラウドにも早めに退避しておいたほうがいい。

---

## Phase 7 — bootcmd を直す（ここが一番大事）

純正の `bootcmd=bootipq` は、カーネルを 2MiB 固定でしか読まない。OpenWrt のカーネルは 2MiB を超えるので、このまま焼いても起動しない。OpenWrt の `fw_setenv`（mtd9 に直接書く）で `nboot` 版に変える。

```sh
fw_setenv bootcmd 'nboot 0x44000000 1 0x860000'
fw_setenv autostart 'yes'
fw_setenv bootdelay '2'
fw_setenv machid 1260
```

![新bootcmd](assets/33-fwprintenv-new.png)

補足が2つ。

まず `machid`。Phase 6 で見たとおり mtd9 は空（全 ff）だった。空の状態で `fw_setenv` すると、OpenWrt 側の汎用デフォルト環境をベースに書かれるので、元の NEC の値（`machid=1260` など）が落ちる。フラッシュから起動するときに使う値なので、手で補っておいた。

もう一つ、書いた後の `fw_printenv` に `ethaddr=02:00:11:22:33:44` という嘘 MAC が入る。これは U-Boot 自身の TFTP 用で、OpenWrt が使う本物の MAC は PRODUCTDATA から読むので実害は無い。気にしなくていい。

---

## Phase 8 — sysupgrade で書き込み

sysupgrade イメージを PC からルーターの `/tmp` に送り、SHA256 を照合してから焼く。

```sh
# PC側（Windows）
scp -O openwrt-...-nec_wg2600hp-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
# ルーター側（SSH）
sha256sum /tmp/openwrt-...-sysupgrade.bin   # → d06e262c...d0302 と一致
mtd erase firmware
sysupgrade -n /tmp/openwrt-...-sysupgrade.bin
```

> SCP はどっち向きでも **PC 側のプロンプトで打つ**。ルーターの SSH の中で `scp -O` を打つと、Dropbear の scp が `-O` を知らなくて `unrecognized option` になる。自分はこれを一回やらかした。

| SHA256一致 | sysupgrade実行 |
| --- | --- |
| ![](assets/37-sha256-match.png) | ![](assets/38-sysupgrade-run.png) |

`sysupgrade` を叩くと全セッションが閉じられて SSH が切れる。`Connection closed` はエラーじゃない。POWER ランプが点滅していれば書き込み中なので、終わるまで絶対に電源を切らないこと。

---

## Phase 9 — 起動確認

書き込みが終わると自動で再起動する。U-Boot が `nboot` でフラッシュから OpenWrt を読み込み、初回セットアップ（jffs2 の初期化、overlayfs のマウント）を経て通常起動した。

![overlayfs](assets/41-overlayfs.png)

`overlayfs` がマウントされたログは、initramfs じゃなく**本体に焼いた OpenWrt から起動している**証拠。これが出れば勝ち。

![LuCI成功](assets/42-luci-success.png)

LuCI まで到達。OpenWrt 25.12.6 / Model: NEC Aterm WG2600HP / ipq806x、Uptime が進んでいる＝電源だけで自力起動している。完了。

---

## 公式 Wiki に載っていなかったこと

同じ機種で詰まる人のために、今回効いた知見をまとめておく。

| 症状 | 実機での対処 |
| --- | --- |
| failsafe の案内が出ない（2020 以降の純正） | `f` 連打では無理。U-Boot（`Esc`+`chiron`）に切り替える |
| admin シェルで root になれない（`su` 無し / setuid 無し） | 深追いしない。OpenWrt を起動してから root を取る |
| U-Boot で `setenv` が Unknown | `env set` / `env print` を使う |
| `saveenv` が効くか不明 | 試していない。`env set` は効いたが、確実策として OpenWrt 起動後の `fw_setenv` で書いた |
| mtd9 が空で `fw_printenv` が Bad CRC | 異常じゃない。初回書き込み前の正常な状態。`machid` 等は手で補う |
| `bootipq` のままだと OpenWrt が起動しない（2MiB 固定読み） | `bootcmd` を `nboot 0x44000000 1 0x860000` に変える |
| mtd 番号が環境で変わる | バックアップも書き込みも OpenWrt initramfs 上で。純正シェルの番号とは別物 |
| SSH 内で `scp -O` が Unknown option | SCP は PC 側で打つ（ルーターの Dropbear scp は `-O` 非対応） |

---

## 焼いた後にやること

- root パスワードを設定する（LuCI の「No password set!」。SSH が素通しなので最優先）
- バックアップを別の場所にもコピー（ART・PRODUCTDATA は代替不可）
- タイムゾーンを `Asia/Tokyo` に（初期は UTC）
- 無線を有効化（国コードを `JP` にしてから各バンドを ON）
- WAN を回線に合わせて設定（PPPoE / IPoE など）
- 日本語化：`apk update` → `luci-i18n-base-ja`（25.12 は `opkg` ではなく `apk`）

---

## 免責

個人の作業記録です。ファームの書き換えはメーカー保証外で、文鎮化のリスクがあります。やるなら自己責任で。画像は作業時に撮った実機のスクショ（個体識別につながる MAC とユーザー名はマスク済み）、コマンドとハッシュ値は実機ログからの転記です。
