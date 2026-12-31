# d330-i915 DKMS 4.0 (Debian 13 / kernel 6.12 向け)

Lenovo IdeaPad D330 (Gemini Lake) で、サスペンド復帰や DPMS オフ→オンの
後に内蔵画面が真っ黒になる問題への修正版 i915 ドライバです。

## 中身

- ベース: Linux 6.12.124 (stable) の drivers/gpu/drm/i915 一式
  - Debian 13 のカーネル (6.12 系) と同世代
- 修正: Lucas Moreno 氏のパッチ
  "drm/i915/bios: Fix reset sequence order on GLK VBTs with
   DEASSERT_RESET in INIT_OTP"
  (intel-gfx 2026-10-13 投稿 / 2026-11-16 再送)
  - VBT の MIPI_SEQ_DEASSERT_RESET が空で、リセット処理が
    MIPI_SEQ_INIT_OTP に入っている機種で、両者を入れ替えて
    リセットを DSI ホスト起動より前に実行する
  - 6.12 系の API に合わせ、判定は IS_GEMINILAKE(i915) を使用
- v2-2v 氏のバックライト回避策は含みません
  (根本修正が効くかの切り分けを明確にするため)

差分は 0002-glk-reset-sequence-fixup-6.12.patch を参照。

## 注意

- 未検証: 実機 (D330-10IGM) でのビルド・動作確認はまだです
- Secure Boot が有効だと未署名モジュールは読み込まれません。
  まず無効化してテストしてください (MOK 署名は未検証)
- カーネルが 6.12 系から大きく離れたらビルドできなくなる
  可能性があります。その場合は新しいカーネルの i915 ソースに
  パッチを当て直してください

## インストール (Debian 13)

```sh
sudo apt-get install -y dkms linux-headers-$(uname -r) build-essential

# 旧バージョンがあれば先に外す
sudo dkms remove -m d330-i915 -v 3.0 --all 2>/dev/null || true
sudo dkms remove -m d330-i915 -v 2.0 --all 2>/dev/null || true

sudo cp -a d330-i915-4.0 /usr/src/d330-i915-4.0
sudo dkms add -m d330-i915 -v 4.0
sudo dkms build -m d330-i915 -v 4.0
sudo dkms install -m d330-i915 -v 4.0
sudo update-initramfs -u
sudo reboot
```

## 確認

```sh
dkms status
modinfo i915 | head        # filename が updates/dkms 配下なら差し替え成功
```

カーネル起動オプションに drm.debug=0x1e を付けると、修正が
発動したときに次のログが出ます:

```
Running INIT_OTP (GPIO/delay only) as DEASSERT_RESET
```

テスト: DPMS オフ→オン / サスペンド→復帰 / 画面回転 / 再起動を
各 10 回程度繰り返し、画面が戻るか確認してください。
回避策としてサスペンドや画面ブランクを無効化していた場合は、
テスト前に有効化し直してください。

## ロールバック

```sh
sudo dkms remove -m d330-i915 -v 4.0 --all
sudo update-initramfs -u
sudo reboot
```

画面が上がらない場合は GRUB で旧カーネルを選ぶか、
リカバリモード / SSH 経由で上記ロールバックを実行してください。
