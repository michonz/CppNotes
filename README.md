# CppNotes

Markdown で管理できる自分用の C++ チートシート・リファレンス（GitHub Pages 用）です。  
※ 個人の学習・備忘録用のメモであり、内容の正確性や動作を保証するものではありません。

## 構成

- `notes/` : 構文・標準ライブラリ・アルゴリズム・注意点などの Markdown ファイル（1ファイル＝1記事）
- `src/` : サイトの HTML / CSS / JavaScript
- `scripts/build.py` : `notes/*.md` を解析して `dist/` を生成するビルドスクリプト（Python 3 標準ライブラリのみ使用）
- `.github/workflows/deploy.yml` : `main` ブランチへの push 時に GitHub Pages へ自動公開するワークフロー

## 記事の書き方

`notes/` フォルダに `.md` ファイルを作成します（ファイル名は英数字・ハイフン推奨、例: `sort.md`）。  
雛形として `notes/_template.md` をコピーして使えます（`_` 始まりのファイルは公開サイトには表示されません）。

````markdown
---
title: sort（ソート）
categories: [標準ライブラリ, アルゴリズム]
---

`vector` や配列を昇順・降順に並び替える標準関数。

## 基本の書き方
- 昇順：`sort(v.begin(), v.end());`
- 降順：`sort(v.rbegin(), v.rend());`

## 使用例

```cpp
vector<int> v = {3, 1, 4, 2};
sort(v.begin(), v.end()); // 1, 2, 3, 4
```
````

### カテゴリについて

- 基本カテゴリ: `基本・型`, `入出力`, `制御構文`, `配列・文字列`, `標準ライブラリ`, `アルゴリズム`, `罠・安全対策`
- `categories` に複数指定できます（例: `[標準ライブラリ, アルゴリズム]`）。
- 基本カテゴリ以外の名前を `categories` に書くと、左ペインの「カテゴリ」一覧に自動で追加されます。

## 記事の追加方法

1. `notes/` に `.md` ファイルを追加・編集する
2. `git add notes/ && git commit -m "Add note" && git push` を実行すると、自動でサイトが更新されます

## GitHub Pages の初回設定

1. このリポジトリを GitHub に push する
2. GitHub のリポジトリページで **Settings** → **Pages** を開く
3. **Build and deployment** の **Source** を **GitHub Actions** に変更する
4. `main` に push（または Actions タブから手動実行）すると公開 URL が発行されます

## ローカルでのプレビュー

```bash
python3 scripts/build.py
python3 -m http.server -d dist 8000
```

ブラウザで `http://localhost:8000` を開くと表示を確認できます。
