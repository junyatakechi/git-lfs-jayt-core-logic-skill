---
sources:
  S1:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
  S2:
    name: "Cloudflare R2: Object lifecycles"
    url: "https://developers.cloudflare.com/r2/buckets/object-lifecycles/"
    checked: "2026-12-17"
  S3:
    name: "git-lfs-s3-proxy"
    version: "8cb8d7b"
    url: "https://github.com/twilligon/git-lfs-s3-proxy"
    checked: "2026-12-17"
---

# 容量の減らし方と控えの理由

[判断ファイル](../references/storage-cleanup.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. ストレージのライフサイクルで、日数を決めて消さない

1. （知見）2026-12-17 に整理する前の版で、「9. 運用上の注意」の節は、R2 のライフサイクルで不要なものを消すとしているが、ライフサイクルのルールで選べるのは、上げてからの日数と名前の頭だけで、gitが使っているかは見ない。（出典：S1, S2）

### 2. サーバーの実体は、どのcommitからも使われないことを確かめてから消す

1. （知見）プロキシのコードが受け付けるのは、上げる・取るためのURLを返す `/objects/batch` だけ。（出典：S3）

### 3. 手元の容量は `git lfs prune` で減らすが、git-lfs-s3-proxy では `--verify-remote` を当てにしない

1. （知見）バケットの実体をすべて消してから `git lfs prune --verify-remote` をすると、「2 verified with remote」と出て、手元の2つの実体が消えた。（実測：2026-12-17〜2026-12-17・1件）
2. （知見）コードは、ストレージを見ずに、頼まれた実体のすべてに署名付きURLを返す。（出典：S3）

### 4. 使わないフォルダの実体は、取らない設定にする

1. 記録なし

### 5. 控えは、バケットの写しと、gitの写しの両方を取る

1. （知見）「9. 運用上の注意」の節は、定期的な控えを必須としている。（出典：S1）

## 判断定数の理由

なし
