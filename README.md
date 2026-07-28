# ドーミーインくじ

全国のドーミーイン（系列含む・国内102軒）からランダムに1軒引いて行き先を決めるアプリ。
静的ファイルのみ。バックエンド・APIキーなし。記録は端末の localStorage にだけ残る。

```
dormy-kuji/
├── index.html            アプリ本体（データ・ロジック・UI）
├── sw.js                 オフライン用 Service Worker
├── manifest.webmanifest  ホーム画面追加用
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png  iOSのホーム画面アイコン
├── README.md
├── .nojekyll             Jekyll処理を無効化（空ファイル）
└── .gitignore            OS/エディタの余計なファイルを除外
```

---

## 0. 先に確認：2FA

<https://github.com/settings/security> を開き、「Two-factor authentication」が
**Enabled / 有効** になっているか確認する。
無効なら同ページの `Enable two-factor authentication` から、認証アプリ（or パスキー）で有効化。
リカバリコードは必ず保存する。

## 1. リポジトリを作る（public）

<https://github.com/new> で作る。

- Repository name: `dormy-kuji`
- Visibility: **Public**
- README は追加しない（このフォルダのものを使う）

public なので追加費用なし。秘密情報は含んでいないので中身が見えて困るものはない。

## 2. ローカルから push する

前提：`git` が入っていて、GitHubへの認証が通ること。
HTTPSのパスワード認証は廃止済みなので、次のどちらかで認証する。

```bash
gh auth login            # GitHub CLI がある場合（一番楽）
# または SSH鍵を登録して git@github.com: のURLを使う
```

初回だけコミッタ情報を設定：

```bash
git config --global user.name  "<名前>"
git config --global user.email "<GitHubに登録したメール>"
```

このフォルダで実行：

```bash
cd path/to/dormy-kuji
git init -b main
git add .
git status                       # 7ファイル + .nojekyll が入っているか確認
git commit -m "ドーミーインくじ v1"
git remote add origin https://github.com/<ユーザー名>/dormy-kuji.git
git push -u origin main
```

`gh` があるなら、手順1のリポジトリ作成込みで1行にできる：

```bash
gh repo create dormy-kuji --public --source=. --push
```

> 補足：ファイルはリポジトリの**ルート**に置く。`dormy-kuji/dormy-kuji/index.html` のように
> 1階層深くなると Pages が index を見つけられない。

## 3. Pages を有効化

リポジトリの `Settings` → 左メニュー `Pages`

- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)` → Save

1〜2分後にURLが出る：`https://<ユーザー名>.github.io/dormy-kuji/`

## 4. iPhoneのホーム画面に置く

SafariでそのURLを開く → 共有ボタン → `ホーム画面に追加`。
アイコン付きで全画面起動し、2回目以降はオフラインでも開ける。

（Chromeではなく Safari で追加すること。iOSでは Safari 経由のみ全画面になる）

## 5. あとから更新するとき

1. `index.html` の `HOTELS` を編集（新店舗は1行足すだけ）
2. **`sw.js` の `CACHE` の版番号を上げる**（`dormy-kuji-v1` → `v2`）
   これを忘れると古いキャッシュが表示され続ける
3. `git commit` → `git push`（Pagesが自動で再デプロイ）

## メモ

- `<meta name="robots" content="noindex, nofollow">` で検索避けしている
- CSP を `meta` で指定済み。外部スクリプト・外部通信は一切なし
- 記録は「記録を書き出す」でJSONバックアップ可。端末を替えるときや
  Safariのサイトデータを消す前に書き出しておくと復元できる
- データ出典：ドーミーイン公式「ホテル一覧」（2026年7月時点・国内のみ / 韓国2軒は除外）
