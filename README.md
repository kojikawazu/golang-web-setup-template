# GoLang + Echo テンプレートリポジトリ

Go + Echo を使用したWebアプリケーションのテンプレートリポジトリです。DDD（ドメイン駆動設計）構造を採用し、GitHubでforkするだけですぐに開発を開始できます。

## 概要

### 特徴

- **DDD構造**: ドメイン駆動設計に基づいた明確なレイヤー分離
- **Echo v4**: 高速で軽量なWebフレームワーク
- **自動更新**: Dependabotによる依存関係の週次自動更新
- **即座に開始可能**: `make run` または `docker-compose up` で即起動
- **本番環境対応**: Dockerマルチステージビルドで軽量イメージ（20MB以下目標）

### 含まれる機能

- ヘルスチェックエンドポイント
- サンプルAPI（CRUD操作）
- 構造化ログ（JSON形式）
- エラーハンドリング
- 環境変数管理
- セキュリティヘッダー
- レート制限
- 基本的なテスト

### 含まれない機能（今後追加予定）

- データベース接続（フェーズ2）
- 認証・認可（フェーズ3）
- 本格的なテストコード（フェーズ4）

## 必須要件

- Go 1.21以上
- Docker & Docker Compose（オプション）
- Make（オプション）

## 開発環境のセットアップ

### 1. リポジトリのクローン

```bash
git clone https://github.com/kojikawazu/golang-web-setup-template.git
cd golang-web-setup-template
```

### 2. 環境変数の設定

```bash
cp .env.example .env
```

`.env` ファイルを必要に応じて編集してください。

### 3. 依存関係のインストール

```bash
go mod download
```

## 開発用コマンド

### ローカル実行

```bash
# Go直接実行
make run

# または
go run cmd/api/main.go
```

アプリケーションは `http://localhost:8080` で起動します。

### Docker環境での実行（ホットリロード対応）

```bash
# Docker Composeで起動（開発環境）
make docker-up

# または
docker-compose up
```

ファイルを変更すると自動的にリロードされます。

### ビルド

```bash
# ローカルビルド
make build

# Dockerイメージビルド
make docker-build
```

### コード品質チェック

```bash
# Lintチェック
make lint

# コードフォーマット
make fmt

# テスト実行
make test
```

### 動作確認

```bash
# ヘルスチェック
curl http://localhost:8080/health

# サンプルAPI
curl http://localhost:8080/api/v1/samples
```

## 環境変数

| 変数名 | 説明 | デフォルト値 |
|--------|------|-------------|
| `APP_ENV` | 実行環境 (development/staging/production) | `development` |
| `APP_PORT` | サーバーポート | `8080` |
| `APP_LOG_LEVEL` | ログレベル (debug/info/warn/error) | `info` |

詳細は `.env.example` を参照してください。

## ディレクトリ構造

```
.
├── cmd/                    # アプリケーションエントリーポイント
├── internal/
│   ├── domain/            # ドメイン層
│   ├── usecase/           # ユースケース層
│   ├── interface/         # インターフェース層
│   └── infrastructure/    # インフラ層
├── pkg/                   # 外部公開可能なパッケージ
├── config/                # 設定管理
├── docs/                  # ドキュメント
└── docker/                # Docker関連ファイル
```

## ドキュメント

- [要件定義書](docs/global-docs/01.requirements.md)
- [CHANGELOG](CHANGELOG.md)

## ライセンス

MIT License

## コントリビューション

Issue や Pull Request を歓迎します。

---

**Status**: 🚧 開発中（要件定義フェーズ完了）
