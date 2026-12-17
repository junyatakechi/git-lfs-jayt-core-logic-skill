# .gitattributes の書き方

## 扱うこと

LFSの対象を `.gitattributes` に書くとき、どのパターンをどの順で書き、書いたものが効いているかをどう確かめるか

## 答え方

### 0. 判断全体

何を対象にするかは、この判断では答えない（→ [LFSに入れるもの](lfs-target.md)）。

### 1. 1行に1つのパターンを、`filter=lfs diff=lfs merge=lfs -text` で書く

対象は、`*.png filter=lfs diff=lfs merge=lfs -text` の形で書く。`git lfs track` を使うと、空白は `[[:space:]]` に、`[` は `\[` に直して書き足される。手で書くときは、同じ形に直す。`git lfs track "*.png"` のパターンは、シェルに展開されないように引用符で囲む。

### 2. フォルダを指すときも、拡張子まで絞る

`rec/**` のようにフォルダを丸ごと対象にしない。横に置かれた `.meta` や設定のファイルまで、LFSに入る。`rec/**/*.anim` のように、拡張子まで絞る。

### 3. 外したいものは、後ろの行で打ち消す

同じファイルに2つ以上の行が当たると、後ろの行が勝つ。広いパターンから外したいものは、後ろに `*.meta !filter !diff !merge text` の形で書く。前の行に書いても効かない。

### 4. 大文字の拡張子があるなら、大文字と小文字の両方に当たる形で書く

パターンは、gitの `core.ignorecase` が `false` の環境（Linux など）では、大文字と小文字を区別する。`*.fbx` は、Windows では `A.FBX` にも当たるが、Linux では当たらず、実体のままgitに入る。大文字の拡張子が1つでもあれば、`*.[fF][bB][xX]` の形で書く。Windows で当たったことだけで、足りたとしない。

### 5. `.gitattributes` は、対象のファイルより先か、同じcommitで入れる

パターンは、書いたあとに `git add` したファイルにだけ効く。先にcommitしたファイルは、パターンを足しても実体のまま残る。`git lfs ls-files` に出ず、`git status` に変更として出続ける。`git add --renormalize .` で変換し直す（→ [既存のファイルの移し方](migration.md)）。

### 6. 効いているかは、対象のパスで `git check-attr` と `git lfs ls-files` の両方を見る

`git check-attr filter -- <パス>` が `lfs` を返せば、パターンは当たっている。それだけでは、gitに入った中身がポインタになったとは言えない。`git lfs ls-files` にも出ることを確かめる。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 対象に決めた拡張子・置き場所・名前 | 別の判断 | ○ | [lfs-target.md](lfs-target.md) の答え | 判断できない |
| 大文字を含む拡張子があるか | 対象の値 | — | `true`/`false` | 答え方4を、あるものとして当てはめる |

## 計算

なし

## 道具

答え方1：`git lfs track "<パターン>"`。名前に記号を含む1つのファイルは `git lfs track --filename "<パス>"`。

答え方4：`git -c core.ignorecase=false check-attr filter -- <パス>` で、Linux での当たり方を Windows でも確かめられる。
