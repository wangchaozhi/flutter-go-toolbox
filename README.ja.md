<div align="center">

<img src="macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-go-toolbox Logo" />

# HealthFlutter (flutter-go-toolbox)

**Flutter と Go で構築したクロスプラットフォーム個人用ツールボックス — 健康記録、LRC 歌詞付き音楽再生、ファイル転送、WebView ツール。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-go-toolbox?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-go-toolbox/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-go-toolbox?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-go-toolbox/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/flutter-go-toolbox/releases/latest)

</div>

---

Flutter と Go で開発されたクロスプラットフォームの健康管理・個人用ユーティリティアプリです。健康アクティビティ記録、LRC 同期歌詞付き音楽再生、ファイル管理、各種 WebView 管理ツールを備えています。

## 主な機能

### コア機能
- **ユーザー認証**: 新規登録、ログイン、JWT トークン認証
- **健康アクティビティ管理**: アクティビティの記録・閲覧・削除および統計機能
- **音楽プレーヤー**: 音楽アップロード、オンライン再生、プレイリスト管理、再生モード切替
- **歌詞機能**: LRC 歌詞のアップロード・紐付け・リアルタイム表示・同期スクロール
- **ファイル転送**: ファイルのアップロード／ダウンロード、クリップボード同期
- **Douyin 解析**: Douyin 動画リンクの解析・ダウンロード

### WebView ツール
- **AriaNg**: Aria2 ダウンロード管理画面
- **FileBrowser**: ファイルブラウザー（ポート 6971）
- **XUI**: XUI 管理パネル
- **FRPS**: FRP サービス管理

### デスクトップ機能
- **システムトレイ**: Windows / Linux / macOS システムトレイ対応
- **ウィンドウ管理**: トレイへの最小化、ウィンドウの表示／非表示切替

## 技術アーキテクチャ

### フロントエンド (Flutter)
- **フレームワーク**: Flutter 3.10.4+
- **状態管理**: `ChangeNotifier` シングルトン Store（`ActivityStore` / `ThemeService` / `MusicPlayerService`）+ `ListenableBuilder`
- **データ層**: 型付き `models/` + Repository パターン（`AuthRepository` / `ActivityRepository` / `DouyinRepository`）
- **HTTP 層**: 統一 `HttpClient` によるトークン自動付与、UTF-8 デコード、401 時のログイン画面遷移
- **ルーティング**: `lib/router/` による集中管理（動的ルート `/share/:token` を含む）
- **ローカル保存**: `shared_preferences`
- **WebView**: `webview_flutter`
- **音声再生**: `audioplayers`
- **ファイル操作**: `file_picker`、`path_provider`

### バックエンド (Go)
- **言語**: Go 1.21+
- **データベース**: SQLite (`modernc.org/sqlite`)
- **認証**: JWT (`github.com/golang-jwt/jwt/v5`)
- **パスワードハッシュ**: bcrypt (`golang.org/x/crypto/bcrypt`)
- **HTTP サーバー**: `net/http`

### プロジェクト構成

```text
healthflutter/
├── lib/                    # Flutter フロントエンド
│   ├── config/             # 設定（API エンドポイントなど）
│   ├── models/             # 型付きモデル（Activity / ActivityStats / User / DouyinFile / ApiResult）
│   ├── router/             # 集中ルーター（AppRouter / AppRoutes）
│   ├── screens/            # 画面
│   ├── services/           # Repository・Store（HttpClient、TokenStorage、各 Repository、ActivityStore）
│   ├── widgets/            # コンポーネント
│   │   └── health/         # 健康モジュール用コンポーネント（DateTimeBanner / StatsCard / ActivityList / RecordFormSheet）
│   └── utils/              # プラットフォーム別ユーティリティ（io/stub）
├── backend/                # Go バックエンド
│   ├── handlers/           # リクエストハンドラー
│   ├── database/           # データベース操作
│   ├── models/             # データモデル
│   ├── services/           # ビジネスロジック
│   └── utils/              # ユーティリティ関数
└── assets/                 # アセットファイル
```

## クイックスタート

### バックエンドを起動

```bash
cd backend
go mod download
go run main.go
```

デフォルトでは `http://localhost:8080` で起動します。

### フロントエンドを起動

```bash
flutter pub get
flutter run
```

### 設定

`lib/config/api_config.dart` を編集して API アドレスを設定します：
- Debug モード：`http://192.168.31.252:8080/api`
- Release モード：`http://107.182.17.20:8080/api`

## ビルドとリリース

GitHub Actions によりマルチプラットフォーム向けパッケージを自動ビルドします：
- **Android**: APK
- **iOS**: IPA
- **Windows**: EXE
- **macOS**: DMG
- **Linux**: AppImage
- **Web**: 静的ファイル

## ライセンス

MIT License
