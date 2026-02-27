# 漢字テスト — GitHub Pages デプロイ手順

## ファイル構成

```
your-repo/
├── index.html       ← アプリ本体
├── questions.csv    ← 問題データ
└── README.md
```

---

## デプロイ手順

### 1. GitHubリポジトリを作成
1. https://github.com にログイン
2. 右上「＋」→「New repository」
3. Repository name: 任意（例: `kanji-test`）
4. **Public** を選択（Privateだと Pages が使えない場合があります）
5. 「Create repository」

### 2. ファイルをアップロード
1. リポジトリのトップページで「uploading an existing file」をクリック
2. `index.html` と `questions.csv` を両方ドラッグ＆ドロップ
3. 「Commit changes」

### 3. GitHub Pages を有効化
1. リポジトリの「Settings」タブ
2. 左メニュー「Pages」
3. Source: 「Deploy from a branch」
4. Branch: `main` / `(root)` を選択
5. 「Save」

### 4. URLを確認・共有
数分後に以下のURLでアクセス可能になります：
```
https://[GitHubユーザー名].github.io/[リポジトリ名]/
```
このURLを生徒や関係者に送るだけで使えます。

---

## 問題データの更新方法

`questions.csv` を編集してGitHubにアップロードし直すだけで、アプリが自動的に更新されます。HTMLは触る必要がありません。

### CSVフォーマット

```
回名,番号,レベル,問題文,選択肢,解答,正解番号
```

| 列 | 説明 | Lv.1 | Lv.2 |
|---|---|---|---|
| 回名 | 第一回 など | 必須 | 必須 |
| 番号 | 問題番号 | 必須 | 必須 |
| レベル | `1` or `2` | `1` | `2` |
| 問題文 | Lv.1はカタカナ混じり / Lv.2の空欄は `___` | 必須 | 必須 |
| 選択肢 | `;` 区切り | 空欄でOK | 必須 |
| 解答 | 漢字 | 必須 | 必須 |
| 正解番号 | 選択肢の番号（1始まり） | 空欄でOK | 必須 |

#### Lv.1 記入例
```
第一回,1,1,オリモノを赤く染める。,,織物,
```

#### Lv.2 記入例
```
第一回,S01,2,___を高めるために働く人々。,せいさんせい;こうりつ;せいりょく,生産性,1
```

---

## ローカルで動作確認する場合

ブラウザのセキュリティ制限により `file://` では自動読み込みが動きません。
手動ファイル選択ボタンで読み込むか、簡易サーバーを使ってください：

```bash
# Python 3
python3 -m http.server 8000
# → http://localhost:8000 でアクセス
```
# kanji
