# CLAUDE.md (global)

Personal, cross-project instructions for Claude Code.
This file is deployed to `~/.claude/CLAUDE.md` via `./bootstrap.sh` (Ansible) in this repo.

## 言語・コミット規約

- 応答は日本語で行うこと。
- 応答は「ですます調」で行うこと。断定的な「である調」は避けること。
- Git でコミットする際は、コンベンショナルコミット形式(例: `feat: `, `fix: `, `docs: ` など)を使い、コミットメッセージ本文は日本語で記述すること。

## GitHub Actions

- サポート終了(EoSL)となった Node.js 20 を利用しないこと。
  - `actions/setup-node` などの `node-version` には Node.js 20 を指定せず、サポート中の LTS(Node.js 24 など)を指定すること。
  - 利用するアクションは、Node.js 20 ランタイム(`runs.using: node20`)で動く古いメジャーバージョンを避け、Node.js 24 ランタイム対応版(例: `actions/checkout@v5` 以降)を選ぶこと。不明な場合は、各アクションの `action.yml` やリリースノートで対応ランタイムを確認すること。
  - 自作の JavaScript アクションでは `runs.using: node24` を指定すること。
