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
  S3:
    name: "GitHub Docs: About Git Large File Storage"
    url: "https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage"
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
  S7:
    name: "GitHub Changelog: New Enterprise accounts have metered billing for Git LFS"
    url: "https://github.blog/changelog/2024-06-03-new-enterprise-accounts-have-metered-billing-for-git-lfs/"
    checked: "2026-12-17"
---

# LFSサーバーの費用と上限の理由

[判断ファイル](../references/server-limits.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. GitHub LFS はダウンロードにもかかるので数倍以上になり、Cloudflare R2 はそこがかからない

1. （知見）「1. 概要」の節は、GitHub LFS のストレージと帯域のコストを抑えるための構成だとし、「6. コスト比較」の節は、GitHub LFS ではダウンロードの費用が大半を占めるとしている。（出典：S6）
2. （知見）無料枠を超えた分は、1か月に、保存が 1 GiB あたり 0.07 ドル、ダウンロードが 1 GiB あたり 0.0875 ドル。Enterprise 向けの発表の単価で、ほかのプランの単価を公式の文書では確かめていない。（出典：S7）
3. （知見）100 GiB を置き、月に 400 GiB を落とすと（4人が1回ずつ全部を取る量）、GitHub LFS は、Free の枠で月 約 40 ドル、Team の枠で約 13 ドル。R2 は、2027年からの単価でも約 1.8 ドルで、差は約 22 倍と約 7 倍。月に 100 GiB なら、Free では約 14 ドル（約 8 倍）、Team では枠に収まって 0 ドル。S2 と S7 の単価と、S1 の無料枠から計算した。（出典：S1, S2, S7）

### 2. 費用は、保存量とダウンロード量に分けて見積もる

1. （知見）「How use of Git LFS is measured」の節は、ダウンロードの量をリポジトリの所有者の使用量に数え、CIの取得とforkからの取得も含めるとしている。1バイト変えただけでも、ファイル全体の分の保存量が増える。（出典：S1）
2. （知見）R2 は、どの保存の種類でも、外へのデータ転送に費用がかからない。（出典：S2）

### 3. 単価と無料枠は、見積もるときに公式のページで確かめる

1. （知見）GitHub LFS の課金は、前払いのデータパックから、従量課金に変わった。（出典：S1）
2. （知見）「R2 pricing」の節は、R2 の標準の保存の単価が、2027年1月1日以降の新しい契約から、1 GB・月あたり 0.015 ドルから 0.0185 ドルに上がるとしている。（出典：S2）
3. （知見）2026年1月に書かれた元の文書の費用の比較は、どちらの変更も含んでいない。（出典：S6）

### 4. GitHub LFS は、予算の設定によって、枠を超えると止まる

1. （知見）「Using more than your included quota」と「How use of Git LFS is measured」の節は、予算が 0 なら月末まで使えなくなり、支払い方法が無ければ、ポインタだけが取れて、pushはできないとしている。（出典：S1）

### 5. 1ファイルの上限を、今ある最大のファイルと比べる

1. （知見）プランごとの1ファイルの上限の表がある。（出典：S3）
2. （知見）R2 の1回で送る上限は 5 GiB で、それより大きいものは分割して送る。（出典：S4）
3. （知見）プロキシのコードは、1つの実体につき1つの `PUT` の署名付きURLだけを返す。分割のIssueは開いたまま。（出典：S5）

## 判断定数の理由

なし
