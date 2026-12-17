# git-lfs-cloudflare-jayt-core-logic-skill

Git LFS でバイナリアセットを安く効率よく管理するための、作成者固有の判断を答える core-logic スキル。
GitHub LFS をそのまま使うと、ダウンロードの課金で費用が膨らむ。git は GitHub に置いたまま、実体だけを、転送が無料の Cloudflare R2 に置いて、費用を数分の1以下に抑える方法を中心に持つ。
リポジトリは、非公開で運用することを原則にする。
何をLFSに入れるか・鍵の渡し方・移行・片付けで踏みやすい落とし穴も答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex/)
- `git` と [Git LFS](https://git-lfs.com/)

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/junyatakechi/git-lfs-cloudflare-jayt-core-logic-skill.git .claude/skills/git-lfs-cloudflare-jayt-core-logic-skill
```

## セットアップ

なし

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接頼むときも、`/git-lfs-cloudflare-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/git-lfs-cloudflare-jayt-core-logic-skill 3人で 80 GiB の素材を扱うリポジトリは、LFSの置き場をどこにすればいい？」
- 「/git-lfs-cloudflare-jayt-core-logic-skill cloneしたら画像が開けない。原因を調べて」
- 「/git-lfs-cloudflare-jayt-core-logic-skill LFSの置き場を、GitHub LFS から R2 に替えるには何をすればいい？」
