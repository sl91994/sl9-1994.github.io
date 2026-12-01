---
title: 防衛省サイバーコンテスト2026 U-25「監査対象:ある投稿写真」Writeup
description: 防衛省サイバーコンテスト2026 U-25学生大会 Osint 20点問題 Writeup
date: 2026-12-01 17:56:00 +0900
categories: [CyberSecurity, CTF]
tags: [mofdccu25_2026, osint]
---

# modccu25-2026-osint-posted_photo

## Summary

- 「監査対象:ある投稿写真 (OSINT)」

あなたは陸上自衛隊の情報保全(OPSEC)監査担当者である。日々の業務の一つとして、部隊関係者による意図しない情報露出がないか、公開SNS上の投稿を定期的にモニタリングしている。

その活動の中で、ある訓練参加隊員が個人のSNSアカウントに投稿していたとみられる写真(2枚組)を発見した。 投稿は発見時点で既に本人により削除されていたが、モニタリング時点のスクリーンショットは保全済みである(配布ファイル参照)。 この写真、および一般に入手可能な公開情報のみを用いて、投稿者が参加していたとみられる訓練の受け入れ先部隊(訓練相手国側の部隊)を特定せよ。 特定した部隊名は、下記の形式で監査報告書に記録し、提出すること。

解答形式: FLAG{部隊の略称}の形式で提出せよ

(例: FLAG{ABC-123}のような形式。大文字小文字は問わない。半角英数とハイフンのみ)。

【※本問題はフィクションである】訓練の実施自体(部隊・時期等)は令和8年版防衛白書に基づく公開情報であるが、「投稿された写真」「投稿を行った隊員」、およびそれに伴う情報漏洩は、教育目的で作成された架空の設定である。実際にそのような投稿・事案が発生した事実はない。

> - **Category**: OSINT
> - **Description**:
>   - 20点
> - **Tools & TechStack**:
>   - 検索エンジン
> - **Release**: 2025/11/29
> - **Flag**: `FLAG{RIMaP-NC}`
{: .prompt-info }

**配布ファイル**

```
post_photo_1.jpg
post_photo_2.jpg
```

---

## 写真から場所を特定

![01](/assets/img/ctf/modccu25_2026/modccu25-2026-osint-posted_photo-01.jpeg)

![02](/assets/img/ctf/modccu25_2026/modccu25-2026-osint-posted_photo-02.jpeg)

これらの画像を検索にかけると，**Wikimedia Commons** でヒットしました．

- `post_photo_1.jpg`: アヴェニュー・ド・ラ・ヴィクトワール，ヌメア，ニューカレドニア．中央分離帯にはバンヤンの木々が木陰を作っている．
- `post_photo_2.jpg`: ヌーヴェル・カレドニア，モントドール市にあるルヴレー鉱山．12年前に，主にフェイク・ガイアックとアイアンウッドを用いて再開発された．

どちらの写真も，ニューカレドニアで撮影されたもののようです．

「**ニューカレドニア 部隊**」で検索すると，「**ニューカレドニア駐屯フランス軍 (FANC)**」と「**太平洋ニューカレドニア海兵歩兵連隊 (RIMaP-NC)**」があるようです．

`FLAG{RIMaP-NC}` で入力してみると，正解でした．

---

## Notes

## References

- https://commons.wikimedia.org/wiki/File:Terrains_miniers_acacia_sprirorbis.jpg
- https://commons.wikimedia.org/wiki/File:Avenue_de_la_Victoire,_Noum%C3%A9a,_Nouvelle-Cal%C3%A9donie.jpg
