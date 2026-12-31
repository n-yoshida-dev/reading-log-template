# AI の入口

このファイルが、このリポジトリの決まりの正本。どの会社の AI も、作業の前に読む。人の入口は `README.md`。
本のデータの扱い（登録・進捗・感想・週次レビュー・公開してよい内容）の正本は `AI_RULES.md`。このファイルと食い違ったら、`AI_RULES.md` が正。

## 最初に読む物

1. `AI_RULES.md` 全文。すべての AI に共通の正式な運用ルール。**本のデータを読む・変える前に必ず読み、従う。** そこに書いてあることは、ここでは繰り返さない
2. 依頼に応じて `templates/book.md`、対象の `books/*.md`、`inbox/*.md`、`reviews/latest.md`

ユーザー本人が書いた感想・判断は保持し、書誌情報・進捗・アクションを推測で作らない。

## 役割分担

- 日常の登録・進捗・感想の更新は ChatGPT のプロジェクト（スマホから）が担当
- Claude Code は **大量登録・構造変更・横断チェック** を担当。単発の更新を頼まれてもやってよいが、ChatGPT と同じルール（`AI_RULES.md`）で行う

## このリポジトリ固有の注意

- **public リポジトリ。GitHub Pages で誰でも読める。** 個人情報・家計・勤務先・長い引用を書かない（`AI_RULES.md` 10）
- Jekyll サイト。サイトに出したくないファイル・ディレクトリを追加したら `_config.yml` の `exclude` に足す（`.` 始まりのものは自動で除外される）
- `books/*.md` の先頭の front matter（`---` で囲まれた部分）はサイト表示とソートに使われる。`status` `progress` `reading_order` の型（`AI_RULES.md` 3・4）を崩さない
- カテゴリは `_data/categories.yml` が正本。足すときはここに足す

## Git

- ChatGPT も `main` に直接コミットする。**作業前に `git pull`**。競合したら上書きせず止めて報告する（`AI_RULES.md` 11）
- 1 依頼 1 コミット。コミット前に変更ファイルと内容を報告し、push は確認後
- PC とチャットの AI は、ブランチ・PR を使わない（ChatGPT 側と揃える）
- クラウドの会話（作業の場所が回ごとに作られる AI）など、`main` に直接 push できない AI は、作業ブランチに積み、PR を出す
- `git add -A`・`git commit -a` を使わず、自分が変えたファイルだけをパスで指定して add・commit する。見覚えのないブランチ・未コミットの変更には触らず、報告する
- 強制の push・履歴の書き換え・作業中の変更を捨てる reset をしない

## 検証

構造変更・大量登録の後は、全 `books/*.md` の front matter が壊れていないかを確かめる（PyYAML が要る）

```bash
python3 -c "
import glob, yaml
for f in sorted(glob.glob('books/*.md')):
    if f.endswith('README.md'): continue
    t = open(f, encoding='utf-8').read()
    if not t.startswith('---'): print('skip (front matter なし):', f); continue
    d = yaml.safe_load(t.split('---', 2)[1]); print('OK', f, d['status'], d['progress'], d['reading_order'])
"
```

`main` への push と PR では、CI（`.github/workflows/validate-pages.yml`）が JavaScript の構文と、生成したページを確かめる

## 秘密と個人情報

- `.env`・鍵・認証のファイルは、開かない・コミットしない
- 口座やカードの番号・残高、パスワード、API キー、住所を書かない。非公開のリポジトリの名前と中身を写さない（`AI_RULES.md` 10）
