# Agent Skills

Skills for products and the agents that build them.

## Install

```bash
npx skills add imkohenauser/skills
```

## Update

```bash
npx skills update review-accessibility
npx skills update web-naming-conventions

# 日本語のスキル（開発）
npx skills update commit-ja

# 日本語のスキル（画面）
npx skills update review-accessibility-ja

# 日本語のスキル（文章の見直し）
npx skills update inanimate-subjects-ja
npx skills update long-modifiers-ja
npx skills update review-terms-ja
```

## Skills

| Skill | Task | Invocation |
| --- | --- | --- |
| [review-accessibility](skills/review-accessibility/SKILL.md) | Apply baseline accessibility constraints when building or reviewing interfaces. | Automatic or explicit |
| [web-naming-conventions](skills/web-naming-conventions/SKILL.md) | Choose, review, and rename web-project names. | Automatic or explicit |

### 日本語のスキル

#### 開発

| スキル | 用途 | 起動 |
| --- | --- | --- |
| [commit-ja](skills/commit-ja/SKILL.md) | 日本語のConventional Commitメッセージを作成し、依頼があればコミットする | 自動または明示 |

#### 画面

| スキル | 用途 | 起動 |
| --- | --- | --- |
| [review-accessibility-ja](skills/review-accessibility-ja/SKILL.md) | 画面や操作の実装・見直しで基本の制約を確かめる。案件の動作要件を優先し、適合のための属性追加はしない | 自動または明示 |

#### 文章の見直し

| スキル | 用途 | 起動 |
| --- | --- | --- |
| [inanimate-subjects-ja](skills/inanimate-subjects-ja/SKILL.md) | AIが書いた日本語から、英語の構文が残った無生物主語を見つけて直す | 自動または明示 |
| [long-modifiers-ja](skills/long-modifiers-ja/SKILL.md) | 名詞の前に長い説明（連体修飾）が並んで読みにくい箇所を見つけて直す | 自動または明示 |
| [review-terms-ja](skills/review-terms-ja/SKILL.md) | 日本語の用語・訳語を見直し、必要なら意味と用例を調べる | 自動または明示 |

## License

[MIT](LICENSE)
