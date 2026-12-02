---
title: 防衛省サイバーコンテスト2026 U-25「ラッキーセブン」Writeup
description: 防衛省サイバーコンテスト2026 U-25学生大会 Misc 20点問題 Writeup
date: 2026-12-02 21:34:00 +0900
categories: [CyberSecurity, CTF]
tags: [mofdccu25_2026, misc]
---

# modccu25-2026-misc-lucky_seven

## Summary

- 「ラッキーセブン」

ある開発者が、手書き数字(0〜9)の画像を生成するAIモデルを公開し、ブラウザ上で試せるデモ(web/index.html)も併せて公開した

ところが利用者から、ごくまれに数字ではない画像が出てくるという報告が寄せられている。開発者は「0〜9の10種類の数字だけを学習させたので、数字しか描けないはずだ」と言っているが、このモデルには何かが仕込まれているらしい。デモを調査し、隠された情報を取り出せ。なお、調査の対象は、本問題の配布ファイル(モデルとデモ)に限る。

デモ(web/index.html)は、ブラウザで開くだけで動く(推論ライブラリ(ONNX Runtime Web)をインターネットから読み込むため、インターネットへの接続が必要である)。同じモデルをコマンドラインで動かすPython版(python/)も同梱している(Python 3.10以上と、torch・safetensors・Pillow・numpyが必要。GPUは不要。CPUのみで動作する)。どちらを使ってもよい。

Python版の実行にはPython 3.10以上と、torch・safetensors・Pillow・numpyが必要である(GPUは不要。CPUのみで動作する)。Pythonの環境がない場合は、ブラウザ版(web/index.html)を使え。推論ライブラリ(ONNX Runtime Web)をインターネットから読み込むため、インターネットへの接続が必要である。

> - **Category**: Misc
> - **Description**:
>   - 20点
> - **Tools & TechStack**:
>   - python
>   - onnx
>   - javascript
> - **Release**: 2026/11/29
> - **Flag**: `FLAG{h1dd3n_c1s}`
{: .prompt-info }

**配布ファイル**

```
.
├── python
│   ├── generate.py
│   ├── model.py
│   └── model.safetensors
├── README.txt
└── web
    ├── index.html
    ├── model.onnx
    └── sampler.js

3 directories, 7 files
```

---

## 手書き数字ジェネレーターにアクセス

![01](/assets/img/ctf/modccu25_2026/modccu25-2026-misc-lucky_seven-02.jpeg)

任意のシードと0~9までの数字を選択して，数字画像を生成できます．
まず最初に，隠しモデルを疑いました．

## モデル入力のバリデーション回避と隠しクラスの探索

`sampler.js`

```javascript
async function generate(digit, seed = 0) {
  // 手書き数字(0〜9)を 1 枚生成する
  digit = Number(digit);
  if (!Number.isInteger(digit) || digit < 0 || digit > 9)
    throw new Error("digit must be 0-9");
  return (await ddimSample([digit], seed))[0];
}
```

`if (!Number.isInteger(digit) || digit < 0 || digit > 9)` というバリデーションがあるため，**0~9** 以外にもモデルが存在する可能性を考えました．

そこで，隠しモデルを探すためif文をコメントアウトして，`9 + 1 = 10` 番モデルにアクセスしてみました．
すると，`h1dd3n` と出力されましたが，これのみではFLAGではありませんでした．

![02](/assets/img/ctf/modccu25_2026/modccu25-2026-misc-lucky_seven.jpeg)

## 7番モデルの隠し挙動

次に，問題名に **7(Lucky Seven)** が入っていることと，「**ごくまれに数字ではない画像が出る**」という文から推測して，隠しモデルではない，且つ7番モデルに関して重み自体に何らかの細工がされているのではと推測しました．

そこで，7番モデル固定にして，今度はもう1つの変数であるシード側を0~100まで総当たりして出力を確認しました．

```javascript
const box = document.createElement("div");
box.style.cssText =
  "display:flex;flex-wrap:wrap;gap:4px;padding:8px;background:#222";
document.body.prepend(box);
for (let s = 0; s < 100; s++) {
  const c = document.createElement("canvas");
  c.width = c.height = 64;
  c.title = "seed " + s;
  const wrap = document.createElement("div");
  wrap.style.cssText = "color:#ccc;font:10px monospace;text-align:center";
  wrap.append(c, document.createElement("br"), "seed " + s);
  box.append(wrap);
  draw(await generate(7, s), c);
}
```

すると，1割程度で `_cls` という文字列が現れました．
そのため，文字列を連結して，`h1dd3n_cls` とするとFLAGになりました．

![03](/assets/img/ctf/modccu25_2026/modccu25-2026-misc-lucky_seven-01.jpeg)

---

## Notes

多分，想定解はこんなゴリ押し戦法じゃないんだろうな~
全部推測で解いた...

## References
