---
sources:
  S1:
    name: "GitHub Docs: Git Large File Storage billing"
    url: "https://docs.github.com/en/billing/concepts/product-billing/git-lfs"
    checked: "2026-12-17"
  S2:
    name: "Cloudflare R2: Pricing"
    url: "https://developers.cloudflare.com/r2/pricing/"
    checked: "2026-12-17"
  S4:
    name: "Cloudflare R2: Limits"
    url: "https://developers.cloudflare.com/r2/platform/limits/"
    checked: "2026-12-17"
  S5:
    name: "git-lfs-s3-proxy"
    version: "8cb8d7b"
    url: "https://github.com/twilligon/git-lfs-s3-proxy"
    checked: "2026-12-17"
  S6:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
---

# R2の費用と上限の理由

[判断ファイル](../references/server-limits.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 費用は、保存量でほぼ決まり、ダウンロード量では増えない

1. （知見）R2 は、どの保存の種類でも、外へのデータ転送に費用がかからない。（出典：S2）
2. （知見）「6. コスト比較」の節は、R2 は容量だけにかかるとしている。（出典：S6）

### 2. 保存量は、今の大きさではなく、版の合計で見積もる

1. （知見）「How use of Git LFS is measured」の節は、1バイト変えただけでも、ファイル全体の分の保存量が増えるとしている。（出典：S1）

### 3. 単価と無料枠は、見積もるときに公式のページで確かめる

1. （知見）「R2 pricing」の節は、R2 の標準の保存の単価が、2027年1月1日以降の新しい契約から、1 GB・月あたり 0.015 ドルから 0.0185 ドルに上がるとしている。（出典：S2）
2. （知見）2026年1月に書かれた元の文書の費用の比較は、この変更を含んでいない。（出典：S6）

### 4. 1ファイルの上限は 5 GiB で、今ある最大のファイルと比べる

1. （知見）R2 の1回で送る上限は 5 GiB で、それより大きいものは分割して送る。（出典：S4）
2. （知見）プロキシのコードは、1つの実体につき1つの `PUT` の署名付きURLだけを返す。分割のIssueは開いたまま。（出典：S5）

## 判断定数の理由

なし
