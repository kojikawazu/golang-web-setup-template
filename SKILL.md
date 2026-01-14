# プロジェクト固有スキル定義

このドキュメントは、本プロジェクトで使用可能なカスタムスキルとコマンドを定義します。

## スキル一覧

### 1. DDD Layer Checker

**目的**: DDD層間の依存関係をチェックする

**使用方法**:
```bash
# Domain層が他の層に依存していないかチェック
grep -r "internal/usecase\|internal/interface\|internal/infrastructure" internal/domain/
```

**期待結果**: 出力なし（依存がない状態が正常）

### 2. API Endpoint Validator

**目的**: APIエンドポイントの一貫性をチェック

**チェック項目**:
- エンドポイントが `/api/v1/` で始まっているか
- HTTPメソッドが適切か（GET/POST/PUT/DELETE）
- ハンドラー、ユースケース、プレゼンターが揃っているか

### 3. Error Response Formatter

**目的**: エラーレスポンスの形式を統一

**標準形式**:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "User friendly message",
    "details": ["Additional information"]
  }
}
```

**使用例**:
```go
response := pkg.FormatError("VALIDATION_ERROR", "Invalid input", []string{"name is required"})
```

### 4. Logger Wrapper

**目的**: 構造化ログを簡単に出力

**使用例**:
```go
logger.Info("User created", map[string]interface{}{
    "user_id": userID,
    "username": username,
})
```

### 5. Environment Validator

**目的**: 必須環境変数の存在をチェック

**チェックリスト**:
- `APP_ENV`
- `APP_PORT`
- `APP_LOG_LEVEL`

**使用方法**:
```bash
# 環境変数チェック
go run cmd/api/main.go --validate-env
```

## カスタムコマンド（Makefile）

### 開発用

```bash
make run          # ローカル実行
make docker-up    # Docker環境起動
make docker-down  # Docker環境停止
```

### ビルド

```bash
make build              # ローカルビルド
make docker-build       # Dockerイメージビルド
```

### コード品質

```bash
make lint         # Lintチェック
make fmt          # コードフォーマット
make test         # テスト実行
make test-cover   # カバレッジ付きテスト
```

### クリーンアップ

```bash
make clean        # ビルド成果物削除
make docker-clean # Dockerイメージ・コンテナ削除
```

## プロジェクト固有のパターン

### 1. ハンドラー実装パターン

```go
func (h *SampleHandler) GetSample(c echo.Context) error {
    // 1. パラメータ取得
    id := c.Param("id")

    // 2. バリデーション
    if err := validate(id); err != nil {
        return c.JSON(http.StatusBadRequest, formatError(err))
    }

    // 3. ユースケース呼び出し
    result, err := h.usecase.GetSample(c.Request().Context(), id)
    if err != nil {
        return c.JSON(http.StatusInternalServerError, formatError(err))
    }

    // 4. プレゼンター経由でレスポンス
    return c.JSON(http.StatusOK, h.presenter.Present(result))
}
```

### 2. ユースケース実装パターン

```go
func (u *SampleUsecase) GetSample(ctx context.Context, id string) (*domain.Sample, error) {
    // 1. ドメインロジック呼び出し
    sample, err := u.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("failed to find sample: %w", err)
    }

    // 2. ビジネスルール検証
    if err := sample.Validate(); err != nil {
        return nil, err
    }

    return sample, nil
}
```

### 3. エラーハンドリングパターン

```go
// カスタムエラー定義
var (
    ErrNotFound      = errors.New("resource not found")
    ErrValidation    = errors.New("validation error")
    ErrUnauthorized  = errors.New("unauthorized")
)

// エラーラッピング
if err != nil {
    return fmt.Errorf("failed to process: %w", err)
}

// エラーチェック
if errors.Is(err, ErrNotFound) {
    return http.StatusNotFound
}
```

### 4. テスト実装パターン

```go
func TestSampleHandler_GetSample(t *testing.T) {
    tests := []struct {
        name           string
        id             string
        mockReturn     *domain.Sample
        mockError      error
        expectedStatus int
    }{
        {
            name:           "正常系",
            id:             "123",
            mockReturn:     &domain.Sample{ID: "123"},
            mockError:      nil,
            expectedStatus: http.StatusOK,
        },
        {
            name:           "異常系: Not Found",
            id:             "999",
            mockReturn:     nil,
            mockError:      ErrNotFound,
            expectedStatus: http.StatusNotFound,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // テスト実装
        })
    }
}
```

## ベストプラクティス

### 1. ログ出力

```go
// 開発環境: 人間が読みやすい形式
logger.Info("message")

// 本番環境: JSON形式
{"level":"info","time":"2026-01-15T10:00:00Z","message":"message","request_id":"abc123"}
```

### 2. コンテキスト伝播

```go
// リクエストIDをコンテキストに含める
ctx := context.WithValue(r.Context(), "request_id", requestID)

// ログ出力時にリクエストIDを含める
logger.InfoContext(ctx, "Processing request")
```

### 3. エラーレスポンス

```go
// ユーザーフレンドリーなメッセージ
return ErrorResponse{
    Code:    "VALIDATION_ERROR",
    Message: "入力内容に誤りがあります",
    Details: []string{"メールアドレスの形式が正しくありません"},
}
```

## 禁止パターン

### 1. グローバル変数の使用

```go
// ❌ 悪い例
var globalDB *sql.DB

// ✅ 良い例
type Handler struct {
    db *sql.DB
}
```

### 2. パニックの乱用

```go
// ❌ 悪い例
if err != nil {
    panic(err)
}

// ✅ 良い例
if err != nil {
    return fmt.Errorf("failed: %w", err)
}
```

### 3. 直接的なログ出力

```go
// ❌ 悪い例
fmt.Println("error:", err)

// ✅ 良い例
logger.Error("operation failed", "error", err)
```

## 拡張ガイド

新しいスキルやパターンを追加する際は、以下の手順に従ってください：

1. このドキュメントに追加
2. 実装例を提供
3. テストコードを追加
4. CHANGELOG.mdに記録

---

**最終更新**: 2026-01-15
**バージョン**: 0.1.0
