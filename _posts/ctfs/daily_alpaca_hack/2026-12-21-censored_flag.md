---
title: 'Daily-AlpacaHack 「censored flag」Easy Writeup'
description: 'パスのバリデーションチェックをバイパスして，open(path, "r") で例外 (トレースバック) を発生させるMisc問題'
date: 2026-12-21 21:29:00 +0900
categories: [CyberSecurity, CTF]
tags: [alpacahack, misc, python]
---

# daily_alpaca-misc-easy_censored_flag

## Summary

本問は，パスのバリデーションチェックをバイパスして，`open(path, "r")` で例外を発生させるMisc問題です．  
`IsADirectoryError` で例外が発生することで，スタックトレースが表示され，ソースコードのコメントに記載されたFlag文字列が，スクリプトの伏字置換の影響を受けずに表示されます．

> - **Category**: Misc
> - **Description**: 🦙 < フラグはコメントに書いてあるパカ
> - **Tools & TechStack**:
> 	- Python
> - **Release**: 2026/12/13
{: .prompt-info }

**配布ファイル**
```
.
├── alpaca.txt
├── compose.yaml
├── Dockerfile
├── hello.txt
└── server.py

1 directory, 5 files
```

---
## ソースコードを読む

`server.py`
```python
from pathlib import Path
import re

def main():
    try:
        file_name = input("file name(e.g. hello.txt)> ").strip()
    except:
        return

	# 空入力の拒否: 前後の空白を除いた結果が空文字列なら終了する
    if not file_name:
        print("Error: No file name has been entered.")
        return
	
	# server.py が置かれているディレクトリ (Docker内では /app) を基準にする
    base_dir = Path(__file__).resolve().parent
    # 入力を連結し，resolve() で ".." やシンボリックリンクを解決して絶対パスにする
    path = (base_dir / file_name).resolve()

	# パストラバーサル対策: 解決後のパスが base_dir の配下 (base_dir 自身も含む) でなければ拒否する
    if not path.is_relative_to(base_dir):
        print("Error: Do not path traversal attack!")
        return
	
    if not path.exists():
        print("Error: File dose not exist.")
        return

    with open(path, "r") as f:
        text = f.read()

    print(re.sub(r"Alpaca\{.+?\}", "Alpaca{*** dummy ***}", text))

if __name__ == "__main__":
    main() # Alpaca{REDACTED}
```

一番最後の行に，コメントでFlagが記載されています．  
見るには生のソースコードが必要なため，`echo 'server.py' | nc localhost 1337` します．

```shell
$ print(re.sub(r"Alpaca\{.+?\}", "Alpaca{*** dummy ***}", text))
if __name__ == "__main__":
    main() # Alpaca{*** dummy ***}
```

しかし，`open()` 後の `re.sub()` によって，出力されるFlagが伏字に置換されています．  
そのため，このスクリプト自体を通さずにソースコードを取得できる方法が必要です．

## スタックトレース: 生のソースコードを取得

そこで，**スタックトレース (Pythonではトレースバック)** を利用する方法を思いつきました．  
これを利用するには，以下の2つが必要です．

1. 例外が発生する入力があること
2. `socat` が `stderr` を許可していること (`Dockerfile` に記載あり)

また，`main()` と同じ行にFlagコメントがあるため，どこの行で例外を発生させても，必ずFlagコメントは表示されるはずです．

### 例外を発生させる入力を探る

`server.py` では，バリデーション自体は厳格ですが，エラーハンドリングがありません．  
また，ファイルに対してのチェックが主であり，ディレクトリに関しては考慮されていません．  
そのため，`.` を渡すことで全てのチェックを通過し，例外を発生させることができます．

1. `path` は `base_dir` 自身になるので，`is_relative_to(base_dir)` はTrueになり，パストラバーサルのチェックを通過する
2. ディレクトリは実在するので，`path.exists()` もTrueで通る
3. `open(path, "r")` で `IsADirectoryError` が発生する

## エクスプロイト

```shell
$ echo . | nc localhost 1337
file name(e.g. hello.txt)> Traceback (most recent call last):
  File "/app/server.py", line 31, in <module>
    main() # Alpaca{REDACTED}
    ~~~~^^
  File "/app/server.py", line 25, in main
    with open(path, "r") as f:
         ~~~~^^^^^^^^^^^
IsADirectoryError: [Errno 21] Is a directory: '/app'
```

---
## Notes

N/A

## References

N/A
