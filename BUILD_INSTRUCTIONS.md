# Simple Android App - 빌드 방법

이 폴더에는 간단한 Flutter Android 앱이 생성되어 있습니다.

## 앱 기능
- 한국어로 인사하는 카운터 앱
- "안녕하세요! 카운터 앱입니다." 메시지 표시
- 버튼을 누르면 카운터가 증가

## 빌드하기

### 1. Flutter SDK 설치
```bash
# Flutter SDK 다운로드 및 설치 (Linux)
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.16.0-stable.tar.xz
tar xf flutter_linux_3.16.0-stable.tar.xz
export PATH="$PATH:`pwd`/flutter/bin"
```

### 2. 의존성 설치
```bash
cd test-flutter
flutter pub get
```

### 3. Android APK 빌드
```bash
# 디버그 APK 빌드
flutter build apk

# 릴리즈 APK 빌드
flutter build apk --release
```

### 4. APK 위치
빌드된 APK는 `build/app/outputs/flutter-apk/` 폴더에 생성됩니다.

## 파일 구조
- `lib/main.dart`: 메인 앱 코드 (한국어 UI 포함)
- `pubspec.yaml`: Flutter 프로젝트 설정
- `android/`: Android 특화 설정 파일들

## 실행하기
```bash
# Android 기기나 에뮬레이터에서 실행
flutter run
```