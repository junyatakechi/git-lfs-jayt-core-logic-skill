# 動作の確かめ方と症状の見分け方

## 扱うこと

LFSを設定・変更したあと、動いていることをどう確かめ、失敗したときに症状から何を疑うか

## 答え方

### 0. 判断全体

なし

### 1. 新しい場所へcloneして、実体が来ることまで確かめる

設定したら、pushしたあとに、別のフォルダへ新しくcloneし、対象のファイルが元と同じ中身になることを確かめる。pushが通ったこと・手元で開けること・`git lfs ls-files` に出ることだけで、動いたとしない。手元には実体があるので、サーバーに無くても開ける。手元のファイルのパスからのcloneでもよいが、LFSの取得先は `.lfsconfig` のURLであることを確かめる。

### 2. 取れたかは、中身の先頭で見分ける

取れていないファイルは、`version https://git-lfs.github.com/spec/v1` で始まる約130バイトのテキストのまま残る。アプリで「壊れている」「読み込めない」と出たら、壊れたと決める前に、先頭を見る。ポインタなら `git lfs pull` で取る。

### 3. 失敗は、症状から次を疑う

| 症状 | 疑うこと |
|---|---|
| ファイルがポインタのまま | git-lfs が入っていない、`git lfs install` をしていない、`GIT_LFS_SKIP_SMUDGE=1` でcloneした |
| `smudge filter lfs failed` でcloneが途中で止まった | 鍵が無い・違う、実体がサーバーに無い。git の履歴は取れているので、直したあとに `git restore --source=HEAD :/` でファイルを戻す |
| `Authorization error` と、署名付きURLの403 | 鍵が違う・空・書けない鍵・別のバケットの鍵（→ [鍵の渡し方](credentials.md)） |
| `batch response: Fatal error: Server error` | プロキシに鍵が届いていない（→ [鍵の渡し方](credentials.md) の答え方2） |
| 新しいcloneでだけ、実体が無い（404） | 実体を上げていない（→ [既存のファイルの移し方](migration.md) の答え方4・5） |
| GitHub に `this exceeds GitHub's file size limit of 100.00 MB` で拒まれた | パターンを足す前にcommitした実体が、pushしていないcommitに残っている |
| 何も変えていないのに、`git status` に変更と出る | パターンを足したあと、変換し直していない（→ [.gitattributes の書き方](gitattributes.md) の答え方5） |

### 4. 「リモートの設定が悪い」と言う前に、手元の上書きを確かめる

`git config lfs.url` が手元にあると、`.lfsconfig` より優先される。1人だけ失敗する・1人だけ成功するときは、まず手元の設定を見る。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 確かめるリポジトリの設定 | 対象の値 | ○ | `.lfsconfig` のURL（鍵は伏せる）・`access`・`locksverify`、pre-push のフックの有無、手元の `lfs.url` の有無 | 判断できない |
| 失敗したときの出力 | 対象の値 | — | エラーの文。署名付きURLと鍵は伏せる | 答え方3を当てはめない |

## 計算

なし

## 道具

答え方2：`head -c 50 <ファイル>` か、`git lfs ls-files`（`*` が実体、`-` がポインタ）。

答え方3：`git lfs logs last`。署名付きURLを含むので、そのまま貼らない。
