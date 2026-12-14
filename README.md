# traiv プロトタイプ — entire project

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

### 全機能版（5タブ）

- `Full.dc.html` — 操作できる全機能版（再生して触る）
- `FGrid.dc.html` — ホーム：画像グリッド
- `FSheet.dc.html` — マップ：場所の詳細
- `FPlan.dc.html` — 計画（時間つき）
- `FLearn.dc.html` — まなぶ
- `FQuiz.dc.html` — 認定テスト
- `FRoute.dc.html` — ツール：経路検索
- `FEvent.dc.html` — ツール：イベント検索
- `FExplore.dc.html` — さがす（検索と地図）
- `FMap.dc.html` — さがす：地図
- `FTools.dc.html` — ツール：一覧

### MVP版（3タブ）

- `Main.dc.html` — 操作できるプロトタイプ（再生して触る）
- `Map.dc.html` — マップ
- `Sheet.dc.html` — 場所の詳細
- `Journal.dc.html` — Journal詳細
- `Log.dc.html` — 記録の振り返り
- `Post.dc.html` — 単体投稿
- `Multi.dc.html` — つなげて投稿（旅行記の下書き）
- `Plan.dc.html` — 計画

### Other files

- `canvas.json` — the canvas: its pages, where each artboard sits, its notes and shapes
- `assets/` — files uploaded to the design (images, fonts, media)
- `_runtime/` — what runs the pages in a browser; not part of the design

## Uploaded files

Images, fonts and media uploaded to the design are written once each under
`assets/` — 11 in this export — and the exported files refer to them there. A
reference a script puts together while the page runs (for example
`"/_blob/" + id`) is not rewritten and does not load from this folder.

A page in a subfolder may not show an upload that reaches it through a script, a data
file or an imported component, because those files link to `assets/` from a different folder.

## Viewing

To view a page, start a local web server in this folder (for example `python3 -I -m http.server`), then open an artboard’s `.dc.html` file through it. Opening the file directly may not work, because some browsers block its scripts.

## Left out of this export

The export never includes hidden files (files whose names start with a dot) or
files the editor keeps for its own use.
