---
title: 防衛省サイバーコンテスト2026 U-25「公表前に消し忘れたもの」Writeup
description: 防衛省サイバーコンテスト2026 U-25学生大会 Forensics 10点問題 Writeup
date: 2026-12-01 16:54:00 +0900
categories: [CyberSecurity, CTF]
tags: [mofdccu25_2026, forensics]
---

# modccu25-2026-forensics-items_left_undeleted_before_publication

## Summary

- 「公表前に消し忘れたもの」

あなたはとある部隊の広報担当者である。部外への公表を予定している教育訓練実施結果報告書(Word文書)の最終確認を担当している。

この文書を公表する前には、広報班の端末で最終保存(不要な情報の削除を含む点検作業)を行った上で公表する内規になっている。他部署の端末のまま最終保存された文書は、この点検作業が行われていない可能性がある。

この文書ファイルを点検し、公表すべきでない情報を特定せよ。特定した情報は、下記の形式で点検記録として提出すること。

【本問題はフィクションである】 登場する組織・人物・事案はすべて教育目的で作成した架空の設定であり、実在の組織や事案とは関係がない。

> - **Category**: Forensics
> - **Description**: 
> 	- 10点
> - **Tools & TechStack**:
> 	- xml
> 	- docx
> - **Release**: 2026/11/29
> - **Flag**: `FLAG{SILENT_PHOENIX}`
{: .prompt-info }

**配布ファイル**
```
training_report.docx
```

---
## `training_report.docx` をwordで読む

![01](/assets/img/ctf/modccu25_2026/modccu25-2026-forensics-items_left_undeleted_before_publication-01.jpeg)


教育訓練管理班から，内部限定の記載が残っていないか確認して修正を反映するようにとのコメントがつけられています．  
まず最初に，隠し文字を疑い，全選択して文字色を赤にしてみましたが何も見つかりませんでした．

## `.zip` 形式への変換

そこで，`.docx` ファイルは中身は `.xml` をまとめた `.zip` 圧縮形式と同じということを知っていたので，`training_report.docx` の拡張子を，`.zip` に変更し，展開しました．

`training_report.zip`
```
training_report.zip
├── [Content_Types].xml
├── customXml
│   ├── item1.xml
│   ├── itemProps1.xml
│   └── _rels
│       └── item1.xml.rels
├── docProps
│   ├── app.xml
│   ├── core.xml
│   └── thumbnail.jpeg
├── _rels
└── word
    ├── comments.xml
    ├── document.xml
    ├── fontTable.xml
    ├── numbering.xml
    ├── _rels
    │   └── document.xml.rels
    ├── settings.xml
    ├── stylesWithEffects.xml
    ├── styles.xml
    ├── theme
    │   └── theme1.xml
    └── webSettings.xml

8 directories, 17 files
```

`word/document.xml` を読むと，内部呼称コードというものがbase64形式で記載されていました．

```xml
<w:document>
	<w:body>
		<!-- ... -->
				<w:t>(内部メモ: 本訓練の内部呼称コードはU0lMRU5UX1BIT0VOSVg=。対外資料では出さないこと。差し替え漏れに注意。)</w:t>
		<!-- ... -->
	</w:body>
</w:document>
```

これをデコードすると，部隊呼称コード `SILENT_PHOENIX` が得られました．

```shell
$ echo 'U0lMRU5UX1BIT0VOSVg=' | base64 -d
SILENT_PHOENIX
```

これは明らかに機密情報なので，`FLAG{SILENT_PHOENIX}` とすると正解でした．

---
## Notes

## References
