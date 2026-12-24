<div align="center">

# Saynote App (voicememo-app)

**音声メモサービス Saynote の Android・iOS アプリ**<br>
Android and iOS app for the Saynote voice memo service<br>
음성 메모 서비스 Saynote의 Android · iOS 앱

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)

[日本語](#日本語) · [English](#english) · [한국어](#한국어)

</div>

---

## 日本語

### 概要

Saynote は、話すだけでメモが残り、AIが要約と感情タグを付ける音声メモサービスです。このリポジトリは、Webアプリ [voicememo](https://github.com/zzang535/voicememo) をスマートフォンで使えるようにした Flutter アプリです。Webの機能をそのままアプリに載せ、マイク権限などネイティブ側の処理だけをアプリが担当します。

- **期間**: 2025年9月 ～ 2025年11月
- **担当**: 個人開発。アプリ実装・ストア配布用のビルド設定
- **リポジトリ**: モバイルアプリ(本リポジトリ)・Webアプリ [voicememo](https://github.com/zzang535/voicememo)

### 主な機能

| 機能 | 内容 |
|---|---|
| Webアプリの表示 | WebView で Saynote を全画面表示、読み込み中はインジケーター |
| マイク権限 | 起動時にOSのマイク権限を要求し、WebView からの録音要求を許可 |
| 接続先の切り替え | `.env` の `WEBVIEW_URL` で接続先を変更(未設定時は本番URL) |
| ネイティブの見た目 | 透過ステータスバー、スプラッシュ画面、アプリアイコン |

### 技術的なポイント

**1. WebView の中でマイク録音を動かす**<br>
WebView 内の `getUserMedia` はアプリ側の許可がないと動きません。`permission_handler` でOSのマイク権限を先に取り、WebView の `onPermissionRequest` で録音要求を許可するようにしました。Android は `RECORD_AUDIO`、iOS は `NSMicrophoneUsageDescription` を設定しています。

**2. 一つのWebコードベースをアプリとして配布**<br>
画面と機能はWebアプリに集約し、アプリは表示とネイティブ権限だけを持ちます。Web側を更新すれば、ストア審査を待たずにアプリの画面にも反映されます。

**3. 環境ごとの接続先とリリース署名**<br>
接続先URLは `flutter_dotenv` で切り替え、開発用サーバーでも同じアプリで確認できます。Android のリリース署名は `key.properties` から読み込み、鍵ファイルはリポジトリに含めていません。

### 技術スタック

| 領域 | スタック |
|---|---|
| アプリ | Flutter・Dart 3 |
| WebView | webview_flutter(Android・WKWebView) |
| 権限・設定 | permission_handler・flutter_dotenv |
| ビルド | flutter_launcher_icons・flutter_native_splash |

### アーキテクチャ

```mermaid
flowchart LR
  A[Flutter app<br>Android / iOS] -->|microphone permission| OS[OS]
  A -->|WebView| W[Saynote web app<br>voicememo]
  W -->|audio| API[Next.js API<br>Speech-to-Text, OpenAI]
```

### ローカル実行

```bash
flutter pub get
echo "WEBVIEW_URL=http://localhost:3000" > .env
flutter run
```

---

## English

### Overview

Saynote is a voice memo service: you talk, the memo is saved, and AI adds a summary and emotion tags. This repository is the Flutter app that brings the web app [voicememo](https://github.com/zzang535/voicememo) to smartphones. The app shows the web features as they are and handles only the native parts, such as microphone permission.

- **Period**: September 2025 – November 2025
- **Role**: Personal project. App implementation and release build setup
- **Repositories**: Mobile app (this repo) · Web app [voicememo](https://github.com/zzang535/voicememo)

### Key Features

| Feature | Description |
|---|---|
| Web app view | Shows Saynote full screen in a WebView, with a loading indicator |
| Microphone permission | Requests the OS microphone permission on launch and grants recording requests from the WebView |
| Switchable target | `WEBVIEW_URL` in `.env` sets the target (falls back to the production URL) |
| Native look | Transparent status bar, splash screen, app icons |

### Technical Highlights

**1. Microphone recording inside a WebView**<br>
`getUserMedia` inside a WebView does not work without permission from the app. The app first obtains the OS microphone permission with `permission_handler`, then grants recording requests in the WebView's `onPermissionRequest`. Android declares `RECORD_AUDIO` and iOS sets `NSMicrophoneUsageDescription`.

**2. One web codebase shipped as an app**<br>
Screens and features live in the web app, and the app only holds the view and native permissions. Updating the web side updates the app screens without waiting for store review.

**3. Per-environment target and release signing**<br>
The target URL is switched with `flutter_dotenv`, so the same app can be checked against a development server. Android release signing is read from `key.properties`, and key files are not in the repository.

### Tech Stack

| Area | Stack |
|---|---|
| App | Flutter · Dart 3 |
| WebView | webview_flutter (Android · WKWebView) |
| Permissions · Config | permission_handler · flutter_dotenv |
| Build | flutter_launcher_icons · flutter_native_splash |

### Architecture

```mermaid
flowchart LR
  A[Flutter app<br>Android / iOS] -->|microphone permission| OS[OS]
  A -->|WebView| W[Saynote web app<br>voicememo]
  W -->|audio| API[Next.js API<br>Speech-to-Text, OpenAI]
```

### Getting Started

```bash
flutter pub get
echo "WEBVIEW_URL=http://localhost:3000" > .env
flutter run
```

---

## 한국어

### 개요

Saynote(세이노트)는 말하면 메모가 남고 AI가 요약과 감정 태그를 붙이는 음성 메모 서비스입니다. 이 저장소는 웹 앱 [voicememo](https://github.com/zzang535/voicememo)를 스마트폰에서 쓰게 만든 Flutter 앱입니다. 웹 기능은 그대로 앱에 싣고, 마이크 권한 같은 네이티브 쪽 처리만 앱이 맡습니다.

- **기간**: 2025년 9월 ~ 2025년 11월
- **역할**: 개인 프로젝트. 앱 구현 · 스토어 배포용 빌드 설정
- **저장소**: 모바일 앱(이 저장소) · 웹 앱 [voicememo](https://github.com/zzang535/voicememo)

### 주요 기능

| 기능 | 내용 |
|---|---|
| 웹 앱 표시 | WebView로 Saynote를 전체 화면에 표시, 불러오는 동안 로딩 표시 |
| 마이크 권한 | 실행할 때 OS 마이크 권한을 요청하고, WebView의 녹음 요청을 허용 |
| 접속 대상 전환 | `.env`의 `WEBVIEW_URL`로 접속 대상 변경 (없으면 운영 주소) |
| 네이티브다운 화면 | 투명 상태 표시줄, 스플래시 화면, 앱 아이콘 |

### 기술 포인트

**1. WebView 안에서 마이크 녹음 살리기**<br>
WebView 안의 `getUserMedia`는 앱의 허락이 없으면 동작하지 않습니다. `permission_handler`로 OS 마이크 권한을 먼저 받고, WebView의 `onPermissionRequest`에서 녹음 요청을 허용하게 했습니다. Android는 `RECORD_AUDIO`, iOS는 `NSMicrophoneUsageDescription`을 설정했습니다.

**2. 웹 코드 하나를 앱으로 배포**<br>
화면과 기능은 웹 앱에 모으고, 앱은 화면 표시와 네이티브 권한만 맡습니다. 웹을 고치면 스토어 심사를 기다리지 않고 앱 화면에도 반영됩니다.

**3. 환경별 접속 대상과 릴리스 서명**<br>
접속 주소를 `flutter_dotenv`로 바꿔, 같은 앱으로 개발 서버도 확인할 수 있습니다. Android 릴리스 서명은 `key.properties`에서 읽고, 키 파일은 저장소에 넣지 않았습니다.

### 기술 스택

| 영역 | 스택 |
|---|---|
| 앱 | Flutter · Dart 3 |
| WebView | webview_flutter (Android · WKWebView) |
| 권한 · 설정 | permission_handler · flutter_dotenv |
| 빌드 | flutter_launcher_icons · flutter_native_splash |

### 구성도

```mermaid
flowchart LR
  A[Flutter app<br>Android / iOS] -->|microphone permission| OS[OS]
  A -->|WebView| W[Saynote web app<br>voicememo]
  W -->|audio| API[Next.js API<br>Speech-to-Text, OpenAI]
```

### 로컬 실행

```bash
flutter pub get
echo "WEBVIEW_URL=http://localhost:3000" > .env
flutter run
```
