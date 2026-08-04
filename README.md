# Ad Image Review

静止画広告、SNS広告、バナー、サムネイルを100点満点で評価し、優先順位付きの改善案を返すCodex / Claude Code互換skill。

## 評価内容

- 第一視認、視線導線、情報階層、具体像
- 余白、構図、整列、文字変形、可読性
- 縁文字、光彩、かっこ光、文字ドロップシャドウの禁止
- 訴求、CTA、LP一致、日本向け広告表示と根拠確認
- 90点以上かつ必須Gate全通過で納品OK

詳細は[広告画像レビュー確認項目](skills/ad-image-review/references/advertising-review-checklist.md)を参照。

## Codexへの導入

```bash
git clone https://github.com/kawai-developer/ad-image-review.git
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ad-image-review/skills/ad-image-review "${CODEX_HOME:-$HOME/.codex}/skills/"
```

導入後の新しいターンから、`$ad-image-review`または「この広告画像をレビューして」で使える。

## Claude Codeへの導入

個人共通skillとして導入する場合:

```bash
git clone https://github.com/kawai-developer/ad-image-review.git
mkdir -p ~/.claude/skills
cp -R ad-image-review/skills/ad-image-review ~/.claude/skills/
```

projectだけで使う場合は、`skills/ad-image-review`を対象projectの`.claude/skills/ad-image-review`へコピーする。

## 互換性

レビュー、採点、改善指示はCodexとClaude Codeで共通。画像修正は各環境で利用できる画像編集機能を使い、画像編集機能がない場合は修正指示書を返す。

## License

[MIT License](LICENSE)
