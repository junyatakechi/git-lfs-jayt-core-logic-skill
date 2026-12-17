---
sources:
  S1:
    name: "git-lfs-s3-proxy"
    version: "8cb8d7b"
    url: "https://github.com/twilligon/git-lfs-s3-proxy"
    checked: "2026-12-17"
  S2:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
  S3:
    name: "Cloudflare R2: Authentication"
    url: "https://developers.cloudflare.com/r2/api/tokens/"
    checked: "2026-12-17"
  S4:
    name: "git-lfs-config(5)"
    url: "https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-config.adoc"
    checked: "2026-12-17"
---

# 鍵の渡し方の理由

[判断ファイル](../references/credentials.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 鍵の置き方は2つで、読める人の範囲が違う

1. （知見）README の「Configure Git to use your LFS server」の節は、全員が書ける非公開のリポジトリでは、読み書きの鍵を `.lfsconfig` に書く方法を示し、便利さとの引き換えとしている。（出典：S1）
2. （知見）「8. 構築要点」の節は、鍵を `.lfsconfig` に書く例を示したうえで、実運用では鍵の管理方法の見直しを勧めている。（出典：S2）

### 2. キーIDだけ書くときは、キーIDを除いたURLに `access = basic` を付ける

1. （知見）署名を確かめる擬似のS3とプロキシのコードで、git-lfs 3.7.1 は、`access` が無いとき・見出しのURLにキーIDがあるときは、空の鍵を送って403になった。キーIDを除いたURLに `basic` を付けたときだけ、保存した鍵を送って通った。キーIDも `access` も無いURLは、鍵なしでつないで500になった。（実測：2026-12-17〜2026-12-17・4件）
2. （知見）`.lfsconfig` に書ける設定は限られていて、`lfs.url`・`lfs.locksverify`・`lfs.{*}.access` は書ける。（出典：S4）
3. （知見）500を、鍵を聞き直せる401に直す PR #17 があるが、取り込まれていない。（出典：S1）

### 3. キーIDは秘密ではないので書き、鍵の取り違えを防ぐ

1. （知見）同じホストの鍵を2つ保存すると、キーIDの無いURLは、先にある別の鍵を使って403になり、キーIDのあるURLは、正しい鍵を使った。（実測：2026-12-17〜2026-12-17・2件）

### 4. 鍵は、人が自分の端末で入れる

1. （知見）鍵を保存していない手元でcloneすると、`Password for 'https://<キーID>@<ホスト>':` と聞かれ、答えた鍵が保存された。入力を受け取れない端末では、cloneが途中で失敗した。どちらもヘルパーは `store` で試し、Git Credential Manager では確かめていない。（実測：2026-12-17〜2026-12-17・2件）
2. （知見）鍵まで書いた `.lfsconfig` では、`access` が無く、鍵を保存していない手元でも、鍵を聞かれずにpushとcloneが通った。（実測：2026-12-17〜2026-12-17・1件）

### 5. 鍵は、1つのバケットの読み書きだけに絞って作る

1. （知見）「Permissions」と、鍵を作る手順の節にある。（出典：S3）

### 6. 間違えて入れた鍵は、自分で消す

1. （知見）間違えた鍵を保存してcloneすると、403で失敗したあとも、間違えた鍵が残っていた。（実測：2026-12-17〜2026-12-17・1件）

### 7. 鍵を替えたら、新しい `.lfsconfig` をcommitする。古いcommitは、手元の設定で開く

1. （知見）鍵を替えたあとに古いcommitをチェックアウトすると失敗し、手元の `lfs.url` に新しいURLを入れると実体が取れた。（実測：2026-12-17〜2026-12-17・1件）
2. （知見）手元のgitの設定は、`.lfsconfig` より優先される。（出典：S4）
3. （知見）「7. セキュリティ設計」の節は、鍵が漏れたら、すぐに替えるとしている。（出典：S2）

### 8. 鍵まで書くと、鍵の入ったURLが、エラー文と `.git/config` にも出る

1. （知見）鍵の入ったURLでpushすると、`.git/config` に、鍵の入ったURLの `locksverify` が書かれた。`.lfsconfig` に `locksverify = false` を書いておくと、書かれなかった。（実測：2026-12-17〜2026-12-17・3件）
2. （知見）鍵を違うものに替えてpushすると、エラー文のURLに、鍵がそのまま出た。（実測：2026-12-17〜2026-12-17・1件）

## 判断定数の理由

なし
