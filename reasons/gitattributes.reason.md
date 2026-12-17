# .gitattributes の書き方の理由

[判断ファイル](../references/gitattributes.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 1行に1つのパターンを、`filter=lfs diff=lfs merge=lfs -text` で書く

1. （知見）git-lfs 3.7.1 の `git lfs track` は、空白を `[[:space:]]` に、`--filename` を付けると `[` を `\[` に直して書いた。（実測：2026-12-17〜2026-12-17・2件）

### 2. フォルダを指すときも、拡張子まで絞る

1. （知見）あるUnityのリポジトリでは、フォルダを丸ごと対象にした行のせいで、`.meta` が904個、LFSに入っていた。（実測：2026-12-17〜2026-12-17・1件）

### 3. 外したいものは、後ろの行で打ち消す

1. （知見）`rec/**` の後ろの行に `*.meta !filter !diff !merge text` を書くと、`.meta` だけが普通のgitに戻った。（実測：2026-12-17〜2026-12-17・1件）

### 4. 大文字の拡張子があるなら、大文字と小文字の両方に当たる形で書く

1. （知見）git 2.52 で、`*.bin` は、`core.ignorecase` が `true` なら `X.BIN` に当たり、`false` なら当たらなかった。`*.[tT][iI][fF]` は、`false` でも `X.TIF` と `y.tif` の両方に当たった。（実測：2026-12-17〜2026-12-17・2件）

### 5. `.gitattributes` は、対象のファイルより先か、同じcommitで入れる

1. （知見）先にcommitした `.exr` は、パターンを足しても `git lfs ls-files` に出ず、`git status` に変更として出た。`git add --renormalize .` のあとで、LFSに入った。（実測：2026-12-17〜2026-12-17・1件）

### 6. 効いているかは、対象のパスで `git check-attr` と `git lfs ls-files` の両方を見る

1. 答え方5の理由1と同じ。

## 判断定数の理由

なし
