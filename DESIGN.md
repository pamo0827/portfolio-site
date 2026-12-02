---
version: alpha
name: Watanabe Yoshikatsu — Portfolio
description: rfc-editor.org の RFC 情報ページの構成に倣った、プレーンテキスト文書風のポートフォリオ。
colors:
  primary: "#002d3c"
  on-primary: "#ffffff"
  primary-hover: "#001d2c"
  surface: "#ffffff"
  on-surface: "#000000"
  on-surface-soft: "#1e2939"
  muted: "#4a5565"
  link: "#1c62b6"
  link-hover: "#155dfc"
  tag: "#d3e3ff"
  tag-border: "#b3b3ff"
  badge: "#18539b"
  notice-border: "#ffd13e"
  notice-ink: "#894b00"
  rule: "#d1d5dc"
  rule-strong: "#99a1af"
  dark:
    primary: "#00101c"
    surface: "#00070f"
    on-surface: "#ffffff"
    link: "#3cc0fd"
    tag: "#193cb8"
    badge: "#193cb8"
    notice: "#432004"
    notice-ink: "#ffdf20"
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.2
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.5
  mono-md:
    fontFamily: ui-monospace
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: 4px
  md: 6px
  lg: 8px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 32px
  container: 1280px
  content: 1160px
  sidebar: 400px
components:
  header:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
  header-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
  title:
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-lg}"
  title-series:
    textColor: "{colors.on-surface-soft}"
  link:
    textColor: "{colors.link}"
  link-hover:
    textColor: "{colors.link-hover}"
  tag:
    backgroundColor: "{colors.tag}"
    textColor: "{colors.link}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
  tag-edge:
    backgroundColor: "{colors.tag-border}"
  badge:
    backgroundColor: "{colors.badge}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.lg}"
  notice:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.notice-ink}"
    rounded: "{rounded.sm}"
  notice-edge:
    backgroundColor: "{colors.notice-border}"
  memo:
    textColor: "{colors.on-surface}"
    typography: "{typography.mono-md}"
  memo-note:
    textColor: "{colors.muted}"
  sidebar-tabs:
    textColor: "{colors.on-surface-soft}"
    typography: "{typography.label-sm}"
  divider:
    backgroundColor: "{colors.rule}"
  divider-strong:
    backgroundColor: "{colors.rule-strong}"
---

## Overview

rfc-editor.org の RFC 情報ページ（例: `/info/rfc2606/`）の画面構成をそのまま借りる。大きな文書タイトル、アクション列（X・GitHub・言語）、そして 72 桁の等幅本文と右側の目次サイドバー、という並び。ヘッダー、ロゴ、パンくず、タグ、分類バッジ、フッターは置かない。"RFC Editor" の名称も使わない。

## Colors

元ページの Tailwind 設定値をそのまま使う。`primary`（#002d3c）はブラウザのテーマ色に使い、本文リンクは `link`（#1c62b6）。初期表示はダークモードで、`colors.dark` の値を使う（背景 #00070f、リンク #3cc0fd）。表示は常にダークで、切り替えは置かない。

## Typography

UI は Inter、本文は等幅（ui-monospace 系、和文は Noto Sans JP にフォールバック）。タイトルは 48px / 600 で、名前の前半を 500、後半を 700 にして「RFC **2606**」の強弱を再現する。

## Layout

本文とサイドバーを合わせて最大 1280px。サイドバーは 400px 固定で、1024px 未満では隠す。等幅本文は 72 桁で、ASCII だけの行は `<pre>`、和文は折り返せるよう `<pre>` の外に置き、3 桁ぶん字下げする。ページ区切り（[Page N] の行）は置かない。

## Shapes

角丸は小さめ（4px / 6px / 8px）。タグの左端は clip-path で三角形にする。告知枠は左だけ 4px の太い線。

## Components

`header`, `tag`, `badge`, `notice`, `memo`, `sidebar-tabs` が主要部品。フッターは置かない。サイドバーのタブ（Contents / Links）は JS で切り替え、矢印キーにも対応する。サイドバーはスクロールしても画面上部に留まり、左上のボタン（左端の細い帯にカーソルを合わせると光る）で折りたためる。折りたたんだ状態は localStorage に残す。1024px 未満ではサイドバーを隠し、右端に固定した「Info」ボタンから右側のドロワーとして開く。

アクション列の言語ボタンで日本語と英語を切り替える。文言はすべて `data-l="ja"` と `data-l="en"` の組で持ち、`<html lang>` に合わない方を隠す。初期は日本語で、選んだ言語は localStorage に残す。和文は桁がそろわないので、日本語の目次は `<pre>` ではなく点線リーダー付きのリストで組む。

## Do's and Don'ts

- 元サイトのロゴ・名称・ドメインを載せない。構成と配色だけを借りる。
- `<pre>` に和文を入れない。全角幅が揃わず桁がずれる。
- 色は上の値以外を増やさない。
