---
sources:
  S1:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
  S2:
    name: "GitHub Docs: About large files on GitHub"
    url: "https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github"
    checked: "2026-12-17"
  S3:
    name: "gitattributes and Unity exceptions"
    url: "https://npatch.github.io/posts/gitattributes-and-unity-exceptions"
    checked: "2026-12-17"
---

# LFSに入れるものの理由

[判断ファイル](../references/lfs-target.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 実際にある拡張子を数えてから決め、ひな形だけで決めない

1. （知見）あるUnityのリポジトリでは、ひな形の拡張子だけを対象にしていて、`.tif`・`.exr`・`.bmp`・`.hdr` の79個、約530 MiB が普通のgitに入っていた。（実測：2026-12-17〜2026-12-17・1件）

### 2. 差分を読まず、マージもしないバイナリは、拡張子ごと入れる

1. （知見）2026-12-17 に整理する前の版で、「なぜ必要か」の節は、通常のgitは大きなバイナリが苦手で、そのまま入れると、リポジトリが肥大化し、cloneが極端に遅くなるとしている。（出典：S1）

### 3. 差分を読むテキストは、大きくても拡張子ごとは入れない

1. 記録なし

### 4. 大きくて差分を読まないテキストは、置き場所か名前で絞って入れる

1. （知見）あるUnityのリポジトリでは、動きのデータの `.anim` が、テキストのまま1つで最大 218 MiB あり、置き場所で絞ってLFSに入れていた。（実測：2026-12-17〜2026-12-17・1件）

### 5. 作り直せるものは、LFSに入れず、`.gitignore` で外す

1. 記録なし

### 6. Unityでは、`.meta` とテキストのアセットを残し、バイナリで書き出されるアセットだけを入れる

1. （知見）テキストで保存する設定でも、`LightingData.asset`・地形・ナビゲーションのデータはバイナリで書き出されるので、`.asset` は全体をテキストの扱いにし、それらだけをLFSに入れるよう勧めている。個人の記事で、Unityの公式の文書ではない。（出典：S3）

### 7. GitHubに置くなら、LFSの外に 50 MiB を超えるファイルを残さない

1. （知見）「File size limits」の節は、50 MiB を超えるファイルで警告し、100 MiB を超えるファイルを拒むとしている。（出典：S2）

## 判断定数の理由

| 名前 | 理由 |
|---|---|
| LFSの外に置いてよい上限 | （知見）「File size limits」の節で、GitHubが警告を始める大きさ。（出典：S2） |
