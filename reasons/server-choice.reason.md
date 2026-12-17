---
sources:
  S1:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
  S2:
    name: "GitHub Docs: Git Large File Storage billing"
    url: "https://docs.github.com/en/billing/concepts/product-billing/git-lfs"
    checked: "2026-12-17"
  S3:
    name: "Cloudflare R2: Pricing"
    url: "https://developers.cloudflare.com/r2/pricing/"
    checked: "2026-12-17"
  S4:
    name: "GitHub Changelog: New Enterprise accounts have metered billing for Git LFS"
    url: "https://github.blog/changelog/2024-06-03-new-enterprise-accounts-have-metered-billing-for-git-lfs/"
    checked: "2026-12-17"
---

# LFSサーバーの前提の理由

[判断ファイル](../references/server-choice.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. LFSの実体は、Cloudflare R2＋自前のプロキシに置く

1. （根拠）作成者は、この方法論の中心を、GitHub などの Git LFS をそのまま使うと料金が数倍かかるところを、Cloudflare で抑える工夫だとした。（決定日：2026-12-17）
2. （知見）「6. コスト比較」の節は、GitHub LFS の費用は人数とデータ量に応じたダウンロードが大半で、R2 は容量だけにかかるとしている。（出典：S1）
3. （知見）無料枠を超えた分は、1か月に、保存が 1 GiB あたり 0.07 ドル、ダウンロードが 1 GiB あたり 0.0875 ドル。Enterprise 向けの発表の単価で、ほかのプランの単価を公式の文書では確かめていない。（出典：S4）
4. （知見）100 GiB を置き、月に 400 GiB を落とすと（4人が1回ずつ全部を取る量）、GitHub LFS は、Free の枠で月 約 40 ドル、Team の枠で約 13 ドル。R2 は、2027年からの単価でも約 1.8 ドルで、差は約 22 倍と約 7 倍。（出典：S2, S3, S4）

### 2. 無料枠に収まりそうでも、GitHub LFS を候補にしない

1. （根拠）作成者が、GitHub LFS は無料枠で使える範囲がほぼ無いので、Cloudflare R2＋自前のプロキシで構築することを前提にすると決めた。（決定日：2026-12-17）

### 3. すでに動いているサーバーは、移す手間を伝えてから替える

1. 記録なし

### 4. 次のどれかに当たるなら、始める前に指示者に伝えて決めてもらう

1. （知見）「採用を検討してよい条件」と「採用しないほうがよい条件」の節に、条件がある。（出典：S1）
2. （知見）「この構成は「非標準」」の節は、R2 と自前のプロキシを、費用を最優先にした割り切りとしている。（出典：S1）

## 判断定数の理由

| 名前 | 理由 |
|---|---|
| 小規模チームの上限 | （知見）「採用を検討してよい条件」の節は、小規模チームを10名までとしている。（出典：S1） |
