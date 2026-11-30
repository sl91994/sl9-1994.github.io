---
title: 防衛省サイバーコンテスト2026 U-25「圧縮されただけの秘密」Writeup
description: 防衛省サイバーコンテスト2026 U-25学生大会 Web 10点問題 Writeup
date: 2026-11-30 21:07:00 +0900
categories: [CyberSecurity, CTF]
tags: [mofdccu25_2026, web]
---

# modccu25-2026-web-just_compressed_secret

## Summary

- 「圧縮されただけの秘密」

あなたは、とあるWeb制作会社に所属するセキュリティ担当者である。委託先である「サイバーセキュリティ要員 特設採用サイト」の運営事務局から、次のような相談が寄せられた。

「サイトに新しく適性診断ミニツールを追加した際、開発用のビルド設定のまま本番公開してしまったかもしれない、という指摘があった。念のため、公開されているJSファイルから何が読み取れるか調査してほしい。」

配布されたファイル一式を調査し、本来読み取れるはずのない情報を特定せよ。特定した情報は、下記の形式でFlagとして提出すること。

> - **Category**: Web
> - **Description**:
>   - 10点
> - **Tools & TechStack**:
>   - html
>   - js
>   - json
> - **Release**: 2026/11/29
> - **Flag**: `FLAG{SOURCEMAP_LEAKS_ORIGINAL_SOURCE_9F2A1C}`
{: .prompt-info }

**配布ファイル**

```
site.zip
├── assets
│   └── app.min.js
├── index.html
├── logo.svg
└── style.css

2 directories, 4 files
```

---

## ソースコードを読む

![01](/assets/img/ctf/modccu25_2026/modccu25-2026-web-just_compressed_secret.jpeg)

`index.html`

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>サイバーセキュリティ要員 特設採用サイト(架空)</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <!-- ... -->

    <!-- TODO: 旧テスト用アカウントのFlag(FLAG{test-flag-do-not-use})を削除する -->
    <script src="assets/app.min.js"></script>
  </body>
</html>
```

`index.html` の下部にはアプリケーションロジックを読み込む `<script>` タグがあり，その上に `TODO:` で「テスト用アカウントのFlagを削除する」と記載されています．

そのため，次は `app.min.js` を読みます．

`assets/app.min.js`

```javascript
const QUESTIONS = [
  {
    q: "初めて触るツールでも、まず動かしてから仕組みを調べる方だ",
    key: "action",
  },
  { q: "エラーメッセージは最後まで読む方だ", key: "detail" },
  {
    q: "一人で黙々と調査するより、人と一緒に原因を探る方が好きだ",
    key: "team",
  },
];
//...

//# sourceMappingURL=data:application/json;charset=utf-8;base64,eyJ2ZXJzaW9uIjozLCJ...bXX0=
```

## デバッグ用 `sourceMappingURL` の消し忘れ

`app.min.js` には，適性診断の振り分けを行う簡易なスクリプトが記載されています．
このスクリプトは **minify** されていますが，下部にデバッグ用の `sourceMappingURL` が残ったままです．

また，`data:application/json;charset=utf-8;base64,...` の通り，jsonをbase64エンコードしたもののようなので，以下のコマンドでデコードします．

```shell
$ echo '<json>' | base64 -d > map.json
```

`map.json`

```json
{
#...
  "sourcesContent": [
    "/*\n * 適性診断ミニツール(サイバーセキュリティ要員 特設採用サイト)\n *\n * 開発メモ: この診断ロジックはβ版。正式な採点基準は未確定のため、\n * 本番反映後もしばらくこのまま様子を見る。ビルド時にコメントは\n * 削除される想定なので、細かいメモも気にせず残しておく。\n *\n * ビルド番号: 9F2A1C\n * 確認用マーカー: FLAG{SOURCEMAP_LEAKS_ORIGINAL_SOURCE_9F2A1C}\n */\n
#...
}
```

`map.json` としてソースマップにすると，`sourcesContent` の中に開発環境の確認用のマーカーが残っており，これがFLAGになっていました．

---

## Notes

## References

- [ソースマップ参照を公開していないか｜sourceMappingURLの消し方（セキュリティ対策）](https://digital-supporter.net/security/guide/html-sourcemap.php)
