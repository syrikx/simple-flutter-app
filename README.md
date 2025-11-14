# Simple Android App

Flutter로 만든 간단한 Android 카운터 앱입니다.

## 기능

- 한국어 인터페이스
- 카운터 증가 기능
- Material Design UI

## 스크린샷

앱은 다음과 같은 기능을 제공합니다:
- "안녕하세요! 카운터 앱입니다." 환영 메시지
- 버튼을 누를 때마다 증가하는 카운터
- 깔끔한 Material Design 인터페이스

## 빌드 방법

### 로컬 빌드

1. Flutter SDK 설치
2. 의존성 설치: `flutter pub get`
3. APK 빌드: `flutter build apk --release`

### 자동 빌드 (GitHub Actions)

- 태그를 푸시하면 자동으로 APK가 빌드되고 릴리스됩니다
- 예: `git tag v1.0.0 && git push origin v1.0.0`

## 설치

1. [Releases](../../releases) 페이지에서 최신 APK 다운로드
2. Android 기기에서 "알 수 없는 소스" 허용
3. APK 파일 설치

## 개발 환경

- Flutter 3.16.0
- Dart 3.0+
- Android SDK

## 라이센스

MIT License