---
sources:
  S1:
    name: "GitHub Docs: Git Large File Storage billing"
    url: "https://docs.github.com/en/billing/concepts/product-billing/git-lfs"
    checked: "2026-12-17"
---

# 既存のファイルの移し方の理由

[判断ファイル](../references/migration.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 移し方は2つで、履歴が変わるかが違う

1. （知見）`git lfs migrate import --everything` のあとは、元の履歴とつながらず、過去のcommitの中身もポインタになった。`git add --renormalize .` では、過去のcommitは変わらなかった。（実測：2026-12-17〜2026-12-17・2件）

### 2. 変換し直す前に、ほかの変更をcommitしておく

1. 記録なし

### 3. 書き換える前に、全員のpushを済ませ、丸ごとの控えを取る

1. 記録なし

### 4. サーバーを替えるときは、替える前に全部取り、替えたあとに全部上げる

1. （知見）cloneした直後の手元には2つの版のうち1つしか無く、`git lfs fetch --all` で2つになった。`.lfsconfig` を替えて `git lfs push --all origin` をすると、2つとも新しいバケットに上がった。（実測：2026-12-17〜2026-12-17・1件）
2. （知見）「Using more than your included quota」と「How use of Git LFS is measured」の節は、予算が 0 なら月末まで使えなくなり、支払い方法が無ければ、ポインタだけが取れて、pushはできないとしている。（出典：S1）

### 5. pushが通っただけで、移し終えたとしない

1. （知見）`git lfs push --all` をせずに `.lfsconfig` だけを替えてpushすると、新しいバケットは空のまま、pushは成功した。手元の実体を消して取り直すと、失敗した。（実測：2026-12-17〜2026-12-17・1件）

## 判断定数の理由

なし
