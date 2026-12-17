# 鍵の渡し方

## 扱うこと

S3互換ストレージの鍵を、メンバーの手元のgitにどう渡し、鍵を替えるときに何が起きるか

## 答え方

### 0. 判断全体

git-lfs-s3-proxy のように、URLのユーザー名とパスワードをストレージの鍵として受け取るプロキシを使うときに、次のとおりにする。どちらの置き方にするかは、この判断では答えない（→ [リポジトリの公開範囲と鍵の置き場](key-placement.md)）。

### 1. 鍵の置き方は2つで、読める人の範囲が違う

| 置き方 | `.lfsconfig` の `lfs.url` | 鍵を読める人 | メンバーの手間 |
|---|---|---|---|
| 鍵まで書く | `https://<キーID>:<鍵>@<プロキシ>/…` | リポジトリを読める人の全員。消したあとも履歴から読める | 無い |
| キーIDだけ書く | `https://<キーID>@<プロキシ>/…` と、`access = basic` | 鍵を渡した人だけ | 1台につき1回、鍵を入れる |

### 2. キーIDだけ書くときは、キーIDを除いたURLに `access = basic` を付ける

`.lfsconfig` を、次の形にする。`access` の見出しのURLには、キーIDを入れない。

```
[lfs]
	url = https://<キーID>@<プロキシ>/<エンドポイント>/<バケット>
	locksverify = false
[lfs "https://<プロキシ>/<エンドポイント>/<バケット>"]
	access = basic
```

`access` が無いか、見出しのURLにキーIDを入れると、git-lfs は鍵を聞かず、空の鍵でつなぐ。プロキシは鍵を確かめないので通り、ストレージが403を返して「Authorization error」になる。キーIDもURLに書かないと、プロキシは500を返す。

### 3. キーIDは秘密ではないので書き、鍵の取り違えを防ぐ

キーIDは、`.lfsconfig` に書いてよい。gitは、保存した鍵をホストとユーザー名で探す。1つのプロキシを2つ以上のリポジトリで共用すると、ホストが同じになるので、キーIDが無いと、別のリポジトリの鍵を使って403になる。

### 4. 鍵は、人が自分の端末で入れる

鍵まで書くときは、`.lfsconfig` に鍵を入れるコマンド（「道具」）を、人が自分の端末で実行する。キーIDだけ書くときは、最初の `git lfs pull` か `git clone` で、gitがパスワードとして鍵を聞く。入れた鍵は、資格情報のヘルパー（Git Credential Manager など）が保存する。どちらも、AIエージェントの端末では行わない。入力を受け取れないことが多く、会話の記録に鍵が残る。鍵を、チャット・コマンドの引数・スキルのファイルに書かない。

### 5. 鍵は、1つのバケットの読み書きだけに絞って作る

R2 では、権限を「Object Read & Write」にし、対象をそのバケットだけにする。「Admin Read & Write」にしない。バケットの作成と削除までできる。個人に付く鍵（User API token）は、その人がアカウントから外れると止まるので、チームで使うなら、アカウントに付く鍵（Account API token）にする。鍵は、作ったときに1回しか表示されない。

### 6. 間違えて入れた鍵は、自分で消す

間違えた鍵でも、プロキシは通るので、git は失敗と見なさず、保存した鍵を消さない。何度やり直しても、聞き直されずに403になる。保存先から消してから、もう一度行う。

### 7. 鍵を替えたら、新しい `.lfsconfig` をcommitする。古いcommitは、手元の設定で開く

git-lfs は、チェックアウトした時点の `.lfsconfig` を読む。鍵やプロキシを替えると、新しいcommitは新しい設定で動くが、古いcommitのチェックアウトは、古い設定のせいで失敗する。手元で `git config lfs.url` に新しいURLを入れると、`.lfsconfig` より優先されて開ける。古い鍵は、Cloudflare で無効にするまで使える。ファイルから消すだけ・履歴を書き換えるだけで、済んだとしない。

### 8. 鍵まで書くと、鍵の入ったURLが、エラー文と `.git/config` にも出る

鍵が違う・使えないときのエラー文（`Authorization error: https://<キーID>:<鍵>@…`）には、鍵がそのまま出る。AIエージェントがpush・pull・cloneを行うときは、出力の鍵を伏せてから表示する。`.lfsconfig` に `locksverify = false` が無いと、pushしたときに、鍵の入ったURLが `.git/config` にも書かれ、`.lfsconfig` を直しても残る。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 鍵の置き方 | 別の判断 | ○ | [key-placement.md](key-placement.md) の答え | 判断できない |
| プロキシ・エンドポイント・バケットから組み立てたURL | 別の判断 | ○ | [s3-proxy.md](s3-proxy.md) の答え | 判断できない |
| 今の鍵の入り方 | 対象の値 | — | `鍵まで書いてある`/`キーIDだけ`/`どちらも無い` と、履歴に鍵が残っているか | 新しく置くものとして答える |

## 計算

なし

## 道具

答え方2：次の3つ。`<URL>` は、キーIDを除いたURL。

```bash
git config -f .lfsconfig lfs.url "https://<キーID>@<プロキシ>/<エンドポイント>/<バケット>"
git config -f .lfsconfig lfs.locksverify false
git config -f .lfsconfig "lfs.<URL>.access" basic
```

答え方4：鍵まで書くときは、次を bash（Windows では Git Bash）で実行し、鍵を貼って Enter を押す。貼った鍵は画面に出ず、コマンドの履歴にも残らない。`access` は要らない。

```bash
read -rs K && git config -f .lfsconfig lfs.url "https://<キーID>:$K@<プロキシ>/<エンドポイント>/<バケット>"; unset K
git config -f .lfsconfig lfs.locksverify false
```

答え方5：[R2 の鍵の作り方](https://developers.cloudflare.com/r2/api/tokens/)。ダッシュボードの「R2 object storage」の「API Tokens」の「Manage」から作る。

答え方6：`git credential reject` に、標準入力で `protocol=https`・`host=<プロキシ>`・`username=<キーID>` と空行を渡す。

答え方8：gitのコマンドの後ろに、次を付ける。

```bash
2>&1 | sed -E 's#://[^/@ ]*@#://***@#g'
```
