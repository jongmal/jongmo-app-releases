# jongmo-app-releases

Jongmo(이종모)의 **데스크탑 앱 공개 배포 · 자동업데이트 허브**.

소스코드는 비공개 레포에 있고, 이 레포는 **공개 릴리즈 바이너리 + 업데이트 매니페스트**만 호스팅합니다 — 앱 내장 자동 업데이트가 인증 없이 접근할 수 있도록.

## 앱 목록

| 앱 | 설명 | 플랫폼 | 받기 |
|----|------|--------|------|
| **mascot-todo** | 바탕화면 위를 떠다니는 고양이 마스코트 할 일 위젯 (Tauri) | Windows x64 | [릴리즈](../../releases) |

> 새 앱이 추가되면 이 표에 한 줄씩 늘어납니다.

## 설치

릴리즈에서 해당 앱의 설치 파일을 받아 실행하세요.

- **mascot-todo**: `mascot-todo_X.Y.Z_x64-setup.exe` (NSIS · Windows x64)

첫 설치만 수동이고, 이후 업데이트는 **앱이 자동으로** 확인·적용합니다(아래).

## 자동 업데이트 구조

각 앱은 [Tauri v2 updater](https://v2.tauri.app/plugin/updater/)로, 앱 시작 시(옵트인) 또는 설정의 수동 버튼으로 새 버전을 확인합니다.

- **버전별 릴리즈** — 태그 `<app>-vX.Y.Z`. 설치 파일(`*-setup.exe`) + 서명(`*.sig`) 첨부.
- **롤링 매니페스트** — 태그 `<app>-latest`. `latest.json`(최신 버전·다운로드 URL·서명)을 항상 최신으로 유지. 앱은 이 고정 URL을 조회하므로, 다중 앱이어도 "latest"가 섞이지 않음.
- **updater 엔드포인트** = `https://github.com/jongmal/jongmo-app-releases/releases/download/<app>-latest/latest.json`
- **서명 검증** — 모든 업데이트는 minisign 서명으로 검증(공개키는 앱에 내장). 서명 안 된/변조된 바이너리는 거부.

### `latest.json` 형식

```json
{
  "version": "0.2.1",
  "notes": "변경 요약",
  "pub_date": "2026-06-16T00:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<해당 설치파일의 .sig 내용>",
      "url": "https://github.com/jongmal/jongmo-app-releases/releases/download/mascot-todo-v0.2.1/mascot-todo_0.2.1_x64-setup.exe"
    }
  }
}
```

## 배포 절차 (메모)

1. 비공개 앱 레포에서 빌드 + 서명 — `TAURI_SIGNING_PRIVATE_KEY`(+ password) 환경변수로 NSIS 번들 서명 → `*-setup.exe` + `*.sig` 생성.
2. 이 레포에 `<app>-vX.Y.Z` 릴리즈 생성 — 설치 파일 + `.sig` 첨부.
3. `<app>-latest` 릴리즈의 `latest.json`을 새 버전으로 갱신(서명·URL 반영).

> 서명 **개인키**는 레포·코드에 두지 않습니다(시크릿 저장소 보관). 공개키만 앱 `tauri.conf.json`에 들어갑니다.
