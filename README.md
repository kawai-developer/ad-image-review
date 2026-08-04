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

## インストール後の使い方

### 1. 新しい会話を開く

インストール後は、CodexまたはClaude Codeで新しい会話を始める。skill名を指定しなくても「広告画像をレビューして」で動くが、確実に使うには`$ad-image-review`を文頭に付ける。

### 2. 広告画像を渡す

次のどちらかで画像を渡す。

- チャットに画像を添付する
- local fileのパスを指定する。例: `./ads/banner.png`

媒体、広告の目的、想定顧客、CTA、遷移先LPが分かる場合は一緒に渡す。分からない項目は空欄でよい。画像だけでも暫定レビューできる。

### 3. 下の依頼文をそのまま使う

基本レビュー:

```text
$ad-image-reviewで、この広告画像を100点満点でレビューして。
媒体: Instagram広告
目的: 無料セミナー申込
想定顧客: AIを仕事に活かしたい会社員
CTA: 無料セミナーに参加する
```

画像の場所を指定する場合:

```text
$ad-image-reviewで ./ads/banner.png をレビューして。
改善の優先順位も出して。
```

デザインだけを確認する場合:

```text
$ad-image-reviewでこの画像の文字、余白、視線導線、情報階層だけを確認して。
```

修正案まで作る場合:

```text
$ad-image-reviewでこの画像をレビューして。
重大NGがあれば、修正内容を具体化して。画像編集機能が使えるなら修正版も作って。
```

### 4. 結果を読む

レビュー結果には、次が含まれる。

- 100点満点の採点
- `納品OK`、`修正後に再審査`、`不合格`、`判定保留`のいずれか
- 評価軸ごとの根拠
- 最優先で直す項目
- 視線導線の現状と修正後の考え方
- 画像だけでは確認できない表示・根拠・LP一致の確認事項

`納品OK`は、90点以上、重大NGゼロ、必須Gate通過、事実確認済みの場合だけ出る。100点は広告の配信成果を保証する点数ではなく、画像と訴求の品質評価。

### 5. 修正後にもう一度確認する

修正した画像を渡して、次のように依頼する。

```text
$ad-image-reviewで、修正後の画像を再レビューして。
前回の指摘である「主見出しの可読性」と「CTAの強さ」が解消しているか確認して。
```

広告の実績、価格、無料、特典、席数、比較、受講者数などは、画像がきれいでも事実確認が必要。最終公開前に、LPと表示条件の一致を確認する。

## 互換性

レビュー、採点、改善指示はCodexとClaude Codeで共通。画像修正は各環境で利用できる画像編集機能を使い、画像編集機能がない場合は修正指示書を返す。

## License

[MIT License](LICENSE)
