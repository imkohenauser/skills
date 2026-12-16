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

# 日本語のスキル

## 開発
npx skills update ja-commit
npx skills update ja-review-accessibility

## 文章
npx skills update ja-inanimate-subjects
npx skills update ja-long-modifiers
npx skills update ja-review-terms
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
| [ja-commit](skills/ja-commit/SKILL.md) | 日本語のConventional Commitメッセージを作成し、依頼があればコミットする | 自動または明示 |
| [ja-review-accessibility](skills/ja-review-accessibility/SKILL.md) | 画面や操作の実装・見直しで基本の制約を確かめる。案件の動作要件を優先し、適合のための属性追加はしない | 自動または明示 |

#### 文章

| スキル | 用途 | 起動 |
| --- | --- | --- |
| [ja-inanimate-subjects](skills/ja-inanimate-subjects/SKILL.md) | AIが書いた日本語から、英語の構文が残った無生物主語を見つけて直す | 自動または明示 |
| [ja-long-modifiers](skills/ja-long-modifiers/SKILL.md) | 名詞の前に長い説明（連体修飾）が並んで読みにくい箇所を見つけて直す | 自動または明示 |
| [ja-review-terms](skills/ja-review-terms/SKILL.md) | 日本語の用語・訳語を見直し、必要なら意味と用例を調べる | 自動または明示 |

## License

[MIT](LICENSE)
