# LFSサーバーの費用と上限

## 扱うこと

LFSの実体を置くサーバーを比べるとき、GitHub LFS とS3互換ストレージの費用と上限を、何で見積もるか

## 答え方

### 0. 判断全体

どちらを使うかは、この判断では答えない（→ [LFSサーバーの選び方](server-choice.md)）。

### 1. GitHub LFS はダウンロードにもかかるので数倍以上になり、Cloudflare R2 はそこがかからない

大きなバイナリを何人もで使うリポジトリでは、無料枠を超えると、GitHub LFS の費用は、Cloudflare R2 の数倍から数十倍になる。GitHub LFS は、cloneやpullで落とす量にもかかり、人数とデータ量の掛け算で増える。R2 は、外へのデータ転送が無料で、置いてある量にしかほぼかからない。

git は GitHub に置いたまま、LFSの実体の置き場だけを R2 に替えると、この差を取れる。git-lfs は S3互換のストレージと直接は話せないので、間に無料枠で動く Cloudflare Workers のプロキシを置く（→ [S3互換ストレージの使い方](s3-proxy.md)）。リポジトリごと GitHub から移さなくてよい。

ただし、GitHub の無料枠に収まる間は、この差は無い。無料枠は、Free・Pro より Team・Enterprise Cloud のほうが大きい。プランの枠を引いてから比べる。

### 2. 費用は、保存量とダウンロード量に分けて見積もる

| サーバー | 保存量 | ダウンロード量 |
|---|---|---|
| GitHub LFS | 無料枠を超えた分にかかる | 無料枠を超えた分にかかる。メンバー・CI・forkからのcloneとpullを、すべてリポジトリの所有者が払う |
| Cloudflare R2 | 無料枠を超えた分にかかる | かからない（読み書きの回数には、無料枠を超えた分にかかる） |

ダウンロード量は、「1回のcloneの量 × 人数とCIの回数 ＋ 毎月の変更の量 × 人数」で見積もる。保存量は、今の大きさではなく、版の合計で見積もる。LFSは差分を保存せず、1バイト変えても、ファイル全体が1つ増える。

### 3. 単価と無料枠は、見積もるときに公式のページで確かめる

単価と無料枠は変わるので、自分の知識や、このファイル・過去の資料の数字で見積もらない。見積もるたびに、「道具」の公式のページで確かめ、確かめた日を添える。GitHub LFS を、昔の「データパック」（50 GB ごとの前払い）で見積もらない。従量課金に変わった。

### 4. GitHub LFS は、予算の設定によって、枠を超えると止まる

GitHub LFS は、支払い方法が無いか、予算が 0 のとき、枠を超えるとその月は使えなくなる。cloneしてもポインタしか取れず、pushもできない。枠を超えて使うなら、予算の設定も確かめる。

### 5. 1ファイルの上限を、今ある最大のファイルと比べる

| サーバー | 1ファイルの上限 |
|---|---|
| GitHub LFS | Free・Pro は 2 GB、Team は 4 GB、Enterprise Cloud は 5 GB |
| S3互換ストレージ（git-lfs-s3-proxy 経由） | 5 GiB（R2 の、1回で送る上限）。このプロキシは分割して送れないので、ストレージが分割で受け取れる大きさ（R2 は約 5 TiB）までは使えない |

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| LFSに入れるファイルの合計と最大 | 対象の値 | ○ | GiB | 判断できない |
| 使う人数と、CIでcloneする回数 | 対象の値 | — | 人数と、月の回数 | 費用を出さず、何で決まるかだけを答える |
| 毎月変わる量 | 対象の値 | — | GiB | 今の大きさだけで見積もり、増える分を含まないと添える |
| GitHubのプラン | 取り決め | — | `Free`/`Pro`/`Team`/`Enterprise Cloud` | Free として答える |

## 計算

なし

## 道具

答え方3：公式のページ。

- [GitHub：Git LFS の課金](https://docs.github.com/en/billing/concepts/product-billing/git-lfs) と [料金の計算機](https://github.com/pricing/calculator?feature=lfs)
- [Cloudflare：R2 の料金](https://developers.cloudflare.com/r2/pricing/)
- [Cloudflare：Workers の上限](https://developers.cloudflare.com/workers/platform/limits/)（プロキシの1日のリクエスト数）

答え方5：[GitHub LFS の上限](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) と [R2 の上限](https://developers.cloudflare.com/r2/platform/limits/)。
