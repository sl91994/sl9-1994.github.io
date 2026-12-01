---
title: 防衛省サイバーコンテスト2026 U-25「終の景を識る」Writeup
description: 防衛省サイバーコンテスト2026 U-25学生大会 Web 10点問題 Writeup
date: 2026-12-01 19:55:00 +0900
categories: [CyberSecurity, CTF]
tags: [mofdccu25_2026, web]
---

# modccu25-2026-web-to_know_the_final_scenery

## Summary

- 「終の景を識る」

あなたはWebアプリケーションの脆弱性診断を担当している。今回の依頼元は、ブラウザで遊べるイラストロジックのサイト「ロジック広場」の運営者である。

ロジック広場では秋の特別企画として、60×35マスの「特別招待面」を公開した。この面をクリアすると絵が完成し、そこに書かれた合言葉を窓口で伝えると景品がもらえる。運営者は次のように考えている。

「特別招待面は、手で解けば数時間かかる。しかも、あえて解が1つに決まらない盤面にしてあるので、手がかりどおりに塗っても正しい絵になるとは限らない。合言葉が簡単に出回ることはないはずだ。」 運営者のこの見立てに問題がないか、診断せよ。

> - **Category**: Web
> - **Description**:
>   - 10点
> - **Tools & TechStack**:
>   - Javascript
> - **Release**: 2026/11/29
> - **Flag**: `FLAG{DOT_LEAK_R7X4}`
{: .prompt-info }

---

## 「ロジック広場」にアクセス

![01](/assets/img/ctf/modccu25_2026/modccu25-2026-web-to_know_the_final_scenery-01.jpeg)

クリアすべき特別招待面は，`60 * 35 = 2100` マスあるので，手動で解くことが非常に困難です．
そのため，DevToolsを用いて各機能を調べます．

## DevToolsを用いて `play.js` を読む

このアプリケーションのコアロジックを記載している `play.js` があったので読みます．

`play.js`

```javascript
// イラストロジックの盤面表示と答え合わせ
const EMPTY = 0,
  FILLED = 1,
  CROSS = 2;

const id = Number(new URLSearchParams(location.search).get("id")) || 1;
let puzzle = null;
let cells = [];
let cleared = false;

const board = document.getElementById("board");

fetch(`/api/puzzles/${id}`)
  .then((r) => r.json())
  .then((p) => {
    puzzle = p;
    document.title = `${p.title} - ロジック広場`;
    document.getElementById("crumb").textContent = `${p.id}. ${p.title}`;
    document.getElementById("title").textContent = `${p.id}. ${p.title}`;
    document.getElementById("size").textContent = `${p.width}×${p.height}`;
    board.style.setProperty(
      "--cell",
      p.width <= 10 ? "30px" : p.width <= 15 ? "24px" : "14px",
    );
    reset();
  });

// クリア後の「次の面へ」
fetch("/api/puzzles")
  .then((r) => r.json())
  .then((list) => {
    const next = list.find((p) => p.id === id + 1);
    if (next) {
      const a = document.getElementById("next");
      a.href = `play.html?id=${next.id}`;
      a.hidden = false;
    }
  });

function reset() {
  cells = new Array(puzzle.width * puzzle.height).fill(EMPTY);
  cleared = false;
  render();
  updateStatus();
}

function render() {
  const { width, height, rowClues, colClues } = puzzle;
  const maxRow = Math.max(...rowClues.map((c) => c.length));
  const maxCol = Math.max(...colClues.map((c) => c.length));
  board.innerHTML = "";

  // 列の手がかり
  for (let i = 0; i < maxCol; i++) {
    const tr = board.insertRow();
    for (let j = 0; j < maxRow; j++) tr.insertCell().className = "corner";
    for (let x = 0; x < width; x++) {
      const clue = colClues[x];
      const td = tr.insertCell();
      td.className = "clue";
      td.dataset.x = x;
      const k = i - (maxCol - clue.length);
      if (k >= 0) td.textContent = clue[k];
    }
  }

  // 行の手がかりと盤面
  for (let y = 0; y < height; y++) {
    const tr = board.insertRow();
    const clue = rowClues[y];
    for (let j = 0; j < maxRow; j++) {
      const td = tr.insertCell();
      td.className = "clue";
      td.dataset.y = y;
      const k = j - (maxRow - clue.length);
      if (k >= 0) td.textContent = clue[k];
    }
    for (let x = 0; x < width; x++) {
      const td = tr.insertCell();
      const i = y * width + x;
      td.className = "cell";
      if (x % 5 === 4 && x !== width - 1) td.classList.add("line-r");
      if (y % 5 === 4 && y !== height - 1) td.classList.add("line-b");
      td.dataset.i = i;
      td.dataset.x = x;
      td.dataset.y = y;
      paint(td, cells[i]);
    }
  }
}

function paint(td, v) {
  td.classList.toggle("filled", v === FILLED);
  td.classList.toggle("cross", v === CROSS);
}

board.addEventListener("click", (e) => toggle(e, FILLED));
board.addEventListener("contextmenu", (e) => {
  e.preventDefault();
  toggle(e, CROSS);
});
document.getElementById("reset").addEventListener("click", reset);

// マウスを置いたマスの行・列を強調する
board.addEventListener("mouseover", (e) => {
  const td = e.target.closest("td.cell");
  highlight(td ? td.dataset.x : null, td ? td.dataset.y : null);
});
board.addEventListener("mouseleave", () => highlight(null, null));

function highlight(x, y) {
  for (const td of board.querySelectorAll("td.hl")) td.classList.remove("hl");
  if (x === null) return;
  for (const td of board.querySelectorAll(
    `td[data-x="${x}"], td[data-y="${y}"]`,
  )) {
    td.classList.add("hl");
  }
}

function toggle(e, v) {
  const td = e.target.closest("td.cell");
  if (!td || cleared) return;
  const i = Number(td.dataset.i);
  cells[i] = cells[i] === v ? EMPTY : v;
  paint(td, cells[i]);
  check();
}

// 答え合わせ
function check() {
  const ok = puzzle.solution.every(
    (s, i) => (s === 1) === (cells[i] === FILLED),
  );
  if (ok) {
    cleared = true;
    updateStatus();
  }
}

function updateStatus() {
  document.getElementById("status").classList.toggle("show", cleared);
  board.classList.toggle("cleared", cleared);
}
```

`check()` を見ると，セルの答え合わせが `solution` との完全一致になっています．
(`const ok = puzzle.solution.every((s, i) => (s === 1) === (cells[i] === FILLED));`)

また，グローバル変数 `puzzle` は `/api/puzzles/:id` を `fetch()` したレスポンスJsonとなっています．  
そのため，`/api/puzzles/3` のレスポンスを直接 **DevTools > Network** を開くだけで答えが分かりますが，手動はめんどくさいのでDevToolsからスクリプトを実行して自動で埋めます．

## セル埋めの自動化スクリプトを書く

セル状態は，`const EMPTY = 0, FILLED = 1, CROSS = 2;` として定義されています．

そのため，現在のセル情報を保持している `cells[]` に対して，`puzzle.solution.map()` を用いて，その値が **`1`(truthy)** の場合は `FILLED` を格納し，**`0`(falsy)** の場合は `EMPTY` を格納します．  
最後に，`render()` を呼び出すことで，FLAGが表示されます．

**自動化スクリプト**

```javascript
cells = puzzle.solution.map((v) => (v ? FILLED : EMPTY));
render();
```

![02](/assets/img/ctf/modccu25_2026/modccu25-2026-web-to_know_the_final_scenery.jpeg)

---

## Notes

## References
