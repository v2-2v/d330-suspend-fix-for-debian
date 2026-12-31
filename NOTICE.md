# NOTICE / ライセンスと出典

このパッケージは以下の部品で構成されています。
各ファイルの著作権表示とライセンス表示は元のまま保持しています。

## i915 ドライバソース

- 出典: Linux 6.12.124 (stable) の `drivers/gpu/drm/i915` 一式と
  `drivers/platform/x86/intel_ips.h`
- ライセンス: ファイルごとに SPDX 表示あり
  (大半は MIT、一部 GPL-2.0)。カーネル全体は GPL-2.0
  (COPYING.kernel 参照)

## 修正パッチ (Lucas Moreno 氏)

- "drm/i915/bios: Fix reset sequence order on GLK VBTs with
  DEASSERT_RESET in INIT_OTP"
- 著者: Lucas Moreno <lucasgabmoreno@gmail.com>
- 投稿: intel-gfx メーリングリスト 2026-10-13 / 再送 2026-11-16
  https://lore.kernel.org/intel-gfx/20261116000030.8978-1-lucasgabmoreno@gmail.com/T/
- カーネルへの投稿として GPL-2.0 で提供されたもの
  (Signed-off-by 付き)
- 本パッケージでは 6.12 系 API に合わせ判定部分のみ調整
  (IS_GEMINILAKE(i915) を使用)。差分は
  0002-glk-reset-sequence-fixup-6.12.patch 参照。
  ソース中のコメントにも著者名と出典を明記しています

## dkms-prebuild.sh (v2-2v 氏)

- 出典: https://github.com/v2-2v/d330-backlight-only-fix
- ライセンス: BSD 3-Clause (LICENSE.v2-2v 参照)
- Copyright (c) 2026, v2-2v

## パッケージング

- dkms.conf / README / 本 NOTICE は上記を組み合わせるための
  付随ファイルです
