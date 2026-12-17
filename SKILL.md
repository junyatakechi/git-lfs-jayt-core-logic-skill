---
name: git-lfs-cloudflare-jayt-core-logic-skill
description: "文脈: Git LFS と Cloudflare R2 による、バイナリアセットの安く効率の良い管理。種類: 中核判断。使う場面: 名前で指名されたときだけ使い、会話の内容からは選ばない。"
metadata:
  skill-version: "0.3.0"
  design-name: "人の判断を切り出すAgent Skillsの設計"
  design-version: "9.0.0"
  design-url: "https://app.notion.com/p/3eaf2fd6925e8102b86fee3b6b3dd5a3"
---

# 索引

| 判断名 | 扱うこと | ファイル | 依存する判断 | 計算 |
|---|---|---|---|---|
| LFSサーバーの選び方 | LFSの実体を、GitHub LFS と、S3互換ストレージ＋自前のプロキシのどちらに置くか | [server-choice.md](references/server-choice.md) | `server-limits.md` | — |
| LFSサーバーの費用と上限 | LFSの実体を置くサーバーを比べるとき、GitHub LFS とS3互換ストレージの費用と上限を、何で見積もるか | [server-limits.md](references/server-limits.md) | — | — |
| S3互換ストレージの使い方 | S3互換ストレージをLFSのサーバーとして使うとき、プロキシとバケットをどう用意し、`.lfsconfig` のURLをどう組み立てるか | [s3-proxy.md](references/s3-proxy.md) | — | — |
| リポジトリの公開範囲と鍵の置き場 | アセットをLFSで管理するリポジトリを、公開と非公開のどちらで運用し、ストレージの鍵をどこに置き、いつ替えるか | [key-placement.md](references/key-placement.md) | — | — |
| 鍵の渡し方 | S3互換ストレージの鍵を、メンバーの手元のgitにどう渡し、鍵を替えるときに何が起きるか | [credentials.md](references/credentials.md) | `key-placement.md`・`s3-proxy.md` | — |
| LFSに入れるもの | リポジトリのファイルのうち、どれをLFSに入れ、どれを普通のgitに残し、どれをgitから外すか | [lfs-target.md](references/lfs-target.md) | — | — |
| .gitattributes の書き方 | LFSの対象を `.gitattributes` に書くとき、どのパターンをどの順で書き、書いたものが効いているかをどう確かめるか | [gitattributes.md](references/gitattributes.md) | `lfs-target.md` | — |
| 既存のファイルの移し方 | すでにcommitしたファイルをLFSへ移すとき・LFSのサーバーを替えるとき、どの方法で行い、何が壊れないようにするか | [migration.md](references/migration.md) | — | — |
| 容量の減らし方と控え | LFSの実体が増えたとき、サーバーと手元の容量をどう減らし、実体の控えをどう取るか | [storage-cleanup.md](references/storage-cleanup.md) | — | — |
| 動作の確かめ方と症状の見分け方 | LFSを設定・変更したあと、動いていることをどう確かめ、失敗したときに症状から何を疑うか | [verification.md](references/verification.md) | — | — |

# このスキルの設計上の決まりごと

1. このスキルは判断を答えるだけで、判断の対象もデータも持たない。対象の値は、材料の写しとして受け取る。データを取りに行かず、保存もせず、IDも受け取らない。
2. 答える範囲は、聞きたい事を索引の「扱うこと」と照らして決める。索引の「依存する判断」にある判断を、先に出す。
3. 判断ファイルの「求める材料」がそろわなければ答えない。計算がある判断は、`uv run <skill-dir>/scripts/judge.py <判断> <材料.json>` で計算する。<判断> は `references/` のファイル名。依存する判断の材料も、一緒に渡す。
4. 答えは、指定された形にそろえ、当てはめた答え方と組にして返す。理由のファイル（`reasons/<判断>.reason.md`）は、当てはめるときは読まず、判断を足す・直すときと、指示者に理由を聞かれたときだけ読む。
5. 中核判断は、判断ファイルで答えられなければ、一般論で答えず「判断が無い」と返す。「未決」に当たったら、未決であることと、決めるまでの暫定の扱いを含める。一般的な業務知識は、判断ファイルに無いことを一般知識で補ってよい。
