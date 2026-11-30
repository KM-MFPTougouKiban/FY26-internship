---
applyTo: "**/*.html"
description: "1ファイルで完結するHTMLプロトタイプを作成・編集するときのルール"
---

# HTMLプロトタイプのルール

`.github/copilot-instructions.md` の共通ルールに加えて、HTMLファイルを作る・直すときは次を守ってください。

## ファイル構成

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>（アプリ名）</title>
  <style>/* CSSはここに */</style>
</head>
<body>
  <header><!-- ペルソナと困りごと --></header>
  <main><!-- 操作エリア・一覧エリア --></main>
  <script>/* JavaScriptはここに */</script>
</body>
</html>
```

- `<script src>`・`<link href>` で外部ファイルを読み込まない。
- CSSの色やサイズは `:root` のCSS変数にまとめ、見た目を後から直しやすくする。

## JavaScriptの組み立て

次の順に、まとまりごとに分けて書く。

1. 定数（`localStorage` のキー、選択肢の一覧 など）
2. データの読み書き（`load()` / `save()`。`try/catch` で壊れたデータに備える）
3. 入力チェック（エラーメッセージを返す関数）
4. 操作（追加・変更・削除 など。終わったら `save()` → `render()`）
5. 画面の描画（`render()` でデータから画面全体を作り直す）
6. 初期化（`DOMContentLoaded` でサンプルデータ投入と最初の `render()`）

- データは配列のオブジェクトで持ち、各要素に `id`（`Date.now()` などで一意に）を付ける。
- 変更・削除のボタンは対象の `id` を持たせ、どの行を操作したか分かるようにする。

## 予約・スケジュール系アプリの場合

- 時間の重なり判定は「開始 < 相手の終了 かつ 終了 > 相手の開始」で行い、重なる予約は登録・変更できないようにする（変更時は自分自身を除いて判定する）。
- 一覧は開始時刻順に並べ、「いつ・誰が・何の目的で」を1行で読めるようにする。
- 時間帯ごとの空き／予約済みを、色付きのタイムライン or 表で一目で分かるようにする。
