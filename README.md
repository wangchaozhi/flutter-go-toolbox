<div align="center">

<img src="macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-go-toolbox Logo" />

# HealthFlutter (flutter-go-toolbox)

**A cross-platform personal toolbox built with Flutter & Go — health tracking, LRC music player, file transfer, and WebView utilities.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-go-toolbox?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-go-toolbox/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-go-toolbox?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-go-toolbox/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/flutter-go-toolbox/releases/latest)

</div>

---

A cross-platform personal health and utility application developed with Flutter and Go, supporting health activity tracking, music playback with synchronized LRC lyrics, file management, and built-in WebView tools.

## Features

### Core Features
- **User Authentication**: Registration, login, and JWT token authentication
- **Health Activity Tracking**: Record, view, and delete health activities with statistics
- **Music Player**: Music upload, online playback, playlist management, and playback mode switching
- **LRC Lyrics**: LRC lyrics upload, binding, real-time display, and synchronized scrolling
- **File Transfer**: File upload/download and clipboard synchronization
- **Douyin Parser**: Parse and download Douyin video links

### WebView Tools
- **AriaNg**: Aria2 download management interface
- **FileBrowser**: Web file browser (port 6971)
- **XUI**: XUI management panel
- **FRPS**: FRP service management

### Desktop Features
- **System Tray**: System tray support on Windows, Linux, and macOS
- **Window Management**: Minimize to tray and toggle window visibility

## Architecture

### Frontend (Flutter)
- **Framework**: Flutter 3.10.4+
- **State Management**: `ChangeNotifier` singleton stores (`ActivityStore` / `ThemeService` / `MusicPlayerService`) + `ListenableBuilder`
- **Data Layer**: Typed `models/` + Repository pattern (`AuthRepository` / `ActivityRepository` / `DouyinRepository`)
- **HTTP Layer**: Unified `HttpClient` with centralized token injection, UTF-8 decoding, and automatic redirect to login on `401`
- **Routing**: Centralized routing in `lib/router/`, including dynamic route `/share/:token`
- **Local Storage**: `shared_preferences`
- **WebView**: `webview_flutter`
- **Audio Playback**: `audioplayers`
- **File Operations**: `file_picker`, `path_provider`

### Backend (Go)
- **Language**: Go 1.21+
- **Database**: SQLite (`modernc.org/sqlite`)
- **Authentication**: JWT (`github.com/golang-jwt/jwt/v5`)
- **Password Hashing**: bcrypt (`golang.org/x/crypto/bcrypt`)
- **HTTP Server**: `net/http`

### Project Structure

```text
healthflutter/
├── lib/                    # Flutter frontend
│   ├── config/             # Configuration (API endpoints, etc.)
│   ├── models/             # Typed models (Activity / ActivityStats / User / DouyinFile / ApiResult)
│   ├── router/             # Centralized router (AppRouter / AppRoutes)
│   ├── screens/            # Pages / screens
│   ├── services/           # Repositories & stores (HttpClient, TokenStorage, Repositories, ActivityStore)
│   ├── widgets/            # Reusable widgets
│   │   └── health/         # Health module widgets (DateTimeBanner / StatsCard / ActivityList / RecordFormSheet)
│   └── utils/              # Platform-dispatched utilities (io/stub)
├── backend/                # Go backend
│   ├── handlers/           # HTTP request handlers
│   ├── database/           # Database operations
│   ├── models/             # Data models
│   ├── services/           # Business services
│   └── utils/              # Utility functions
└── assets/                 # Static assets
```

## Getting Started

### Start the Backend

```bash
cd backend
go mod download
go run main.go
```

By default, the backend runs at `http://localhost:8080`.

### Run the Frontend

```bash
flutter pub get
flutter run
```

### Configuration

Edit `lib/config/api_config.dart` to configure the API base URL:
- Debug mode: `http://192.168.31.252:8080/api`
- Release mode: `http://107.182.17.20:8080/api`

## Build & Release

GitHub Actions automatically builds multi-platform release packages:
- **Android**: APK
- **iOS**: IPA
- **Windows**: EXE
- **macOS**: DMG
- **Linux**: AppImage
- **Web**: Static bundle

## License

MIT License
