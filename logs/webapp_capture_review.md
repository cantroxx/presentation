# GitHub/Vercel macOS 웹앱 활용 검토

작성일: 2026-06-30

## 1. 확인된 앱

| 앱 | 경로 | 유형 | 판단 |
| --- | --- | --- | --- |
| GitHub | `/Users/kdw/Applications/GitHub.app` | Safari Web App | 활용 가능 |
| Vercel | `/Users/kdw/Applications/Vercel.app` | Safari Web App | 활용 가능 |
| GitHub Desktop | `/Applications/GitHub Desktop.app` | Electron 데스크톱 앱 | 이번 GitHub 웹 실습 캡처에는 부적합 |

## 2. GitHub.app

- `CFBundleIdentifier`: `com.apple.Safari.WebApp.F423F512-C2BA-4EF0-8B98-B305E4B9DDE1`
- 시작 URL: `https://github.com/`
- Safari Web App 형태로 설치되어 있다.
- 브라우저 탭이 아니라 독립 앱 창처럼 열리므로 수업 자료용 화면 캡처에 적합하다.

활용 가능 화면:

- GitHub 로그인 후 홈
- New repository
- Repository name 입력
- Public 선택
- Create repository
- Create new file
- `index.html` 입력
- 코드 붙여넣기
- Commit changes
- 저장 완료 화면

## 3. Vercel.app

- `CFBundleIdentifier`: `com.apple.Safari.WebApp.6CEF0A38-F074-454C-965B-712C673FD3D3`
- 시작 URL: `https://vercel.com/cantroxx7`
- Safari Web App 형태로 설치되어 있다.
- 특정 Vercel 계정 또는 팀 경로로 시작하는 것으로 보인다.

활용 가능 화면:

- Vercel Dashboard
- New Project
- Import Git Repository
- Repository 선택
- Deploy 설정
- Deploy 진행
- Deploy 완료
- Visit / URL 확인

## 4. GitHub Desktop 검토

GitHub Desktop은 설치되어 있으나 이번 연수의 핵심 흐름과 맞지 않는다.

이유:

- 이번 2차시 실습은 “GitHub 웹에서 파일 만들기 → Commit changes → Vercel Deploy” 흐름이다.
- GitHub Desktop은 로컬 저장소, clone, commit, push 중심이라 VS Code/로컬 개발 흐름에 가깝다.
- 초보자에게 GitHub 웹 흐름과 GitHub Desktop 흐름이 섞이면 오히려 혼란이 커질 수 있다.

따라서 GitHub Desktop은 1차시 개념 설명에서 “나중에 쓰는 도구” 정도로만 언급하고, 이번 캡처 대상에서는 제외하는 것이 좋다.

## 5. 추천 작업 방식

가장 좋은 방식:

1. 사용자가 `GitHub.app`에서 직접 로그인한다.
2. 사용자가 `Vercel.app`에서 직접 로그인한다.
3. Codex가 해당 웹앱 창을 기준으로 캡처 가능한 화면을 저장한다.
4. 계정명, 이메일, 개인 저장소명, 팀명 등 민감 정보는 사용자가 검수한다.
5. 필요한 경우 마스킹본을 만들어 PPT에 반영한다.

## 6. 장점

- 일반 Chrome 임시 프로필보다 사용자의 실제 로그인 세션을 활용하기 쉽다.
- Safari 웹앱은 독립 창이라 다른 탭이 노출될 위험이 낮다.
- 수업 자료에 필요한 실제 GitHub/Vercel 화면을 얻기 쉽다.
- 브라우저 주소창과 다른 탭이 덜 보여 PPT 캡처가 깔끔하다.

## 7. 주의점

- Safari Web App은 Playwright로 직접 제어하기 어렵다.
- macOS `screencapture`가 현재 환경에서 `could not create image from rect` 오류를 낸 적이 있다.
- 따라서 자동 캡처가 실패하면 사용자가 `Shift + Command + 4` 후 스페이스바로 창 캡처하는 방식이 가장 안정적이다.
- 계정 내부 화면에는 저장소명, 이메일, 조직명, 팀명, 프로젝트명이 보일 수 있다.

## 8. 결론

GitHub/Vercel 화면 캡처에는 macOS에 설치된 Safari 웹앱을 활용하는 것이 적합하다.

다만 자동 조작보다는 다음 방식이 가장 안전하고 현실적이다.

- GitHub.app/Vercel.app에서 사용자가 직접 로그인 및 화면 이동
- Codex가 가능한 경우 창 캡처 시도
- 자동 캡처가 실패하면 사용자가 창 단위 캡처
- 이후 PPT 자리표시자 교체 및 v1_1 재빌드

## 9. 실제 자동 캡처 시도 결과

추가로 ScreenCaptureKit 기반 창 캡처를 시도했다.

결과:

- Swift/CoreGraphics 옛 API인 `CGWindowListCreateImage`는 현재 macOS SDK에서 사용할 수 없었다.
- ScreenCaptureKit 방식으로 전환했지만 macOS 화면 기록 권한(TCC)에서 차단되었다.

오류:

```text
Error Domain=com.apple.ScreenCaptureKit.SCStreamErrorDomain Code=-3801
사용자가 응용 프로그램, 윈도우, 디스플레이 캡처의 TCC를 거절함
```

이후 사용자가 권한을 부여한 뒤 재시도했다.

재시도 결과:

- `System Events`로 여러 `Web App` 프로세스의 창 제목과 좌표를 확인할 수 있었다.
- `screencapture -R` 방식으로 GitHub/Vercel 웹앱 창 영역 캡처에 성공했다.

생성 파일:

- `assets/screenshots/github/webapp/github_webapp_dashboard.png`
- `assets/screenshots/vercel/webapp/vercel_webapp_dashboard.png`

주의:

- 두 캡처에는 계정명, 저장소명, 프로젝트명 등 식별 가능한 정보가 보인다.
- PPT에 넣기 전 사용자가 검수하거나 마스킹본을 만들어 사용하는 것이 좋다.

권장 절차:

1. 시스템 설정을 연다.
2. 개인정보 보호 및 보안으로 이동한다.
3. 화면 기록 또는 화면 및 시스템 오디오 녹음 항목을 연다.
4. Codex, Terminal, 또는 현재 명령 실행 주체 앱에 권한을 허용한다.
5. Codex를 재시작하거나 해당 앱을 다시 실행한다.
6. 웹앱 창을 앞으로 가져온 뒤 `screencapture -R` 방식으로 저장한다.
