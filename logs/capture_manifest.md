# 캡처 Manifest

| 상태 | 파일/화면 | PPT 사용 위치 | 비고 |
| 성공 | assets/screenshots/examples/dj48/dj48_home.png | 1차시 4 | DJ48 공개 첫 화면 |
| 성공 | assets/screenshots/examples/button_board/button_board_loaded.png | 1차시 5, 2차시 프롬프트 예시 | Button Board 공개 화면 |
| 성공 | assets/screenshots/github/github_home.png | 1차시 GitHub 설명, 2차시 GitHub 접속 | 공개 메인 화면 |
| 성공 | assets/screenshots/github/webapp/github_02_new_repository_logged.png | 2차시 New repository~Create repository | 로그인된 실제 New repository 화면 |
| 성공 | assets/screenshots/github/webapp/github_05_create_new_file_logged.png | 2차시 Create new file/index.html | 로그인된 실제 파일 생성 화면 |
| 성공 | assets/screenshots/github/webapp/github_07_paste_html_code_logged.png | 2차시 코드 붙여넣기 | 실제 index.html 편집 화면 |
| 성공 | assets/screenshots/github/webapp/github_08_commit_changes_logged.png | 2차시 Commit changes | 실제 Commit changes 버튼이 보이는 편집 화면 |
| 성공 | assets/screenshots/github/webapp/github_09_saved_index_html_logged.png | 2차시 GitHub 저장 완료 | 실제 데모 저장소 화면 |
| 성공 | assets/screenshots/github/github_login_required.png | 2차시 오류 대응 | 로그인 필요 안내 화면 |
| 성공 | assets/screenshots/vercel/vercel_home.png | 1차시 Vercel 설명, 2차시 Vercel 접속 | 공개 메인 화면 |
| 성공 | assets/screenshots/vercel/webapp/vercel_03_import_repository_logged.png | 2차시 Import Git Repository | 실제 데모 저장소 import 화면 |
| 성공 | assets/screenshots/vercel/webapp/vercel_04_deploy_settings_logged.png | 2차시 Deploy 설정/Deploy | 실제 Deploy 버튼 화면 |
| 성공 | assets/screenshots/vercel/webapp/vercel_05_deploy_click_retry_logged.png | 2차시 배포 완료 기다리기 | 실제 Congratulations 화면 |
| 성공 | assets/screenshots/vercel/webapp/vercel_07_project_dashboard_logged.png | 2차시 Visit/URL 확인 | 실제 배포 URL이 보이는 프로젝트 대시보드 |
| 성공 | assets/screenshots/vercel/webapp/vercel_08_deployed_site.png | 2차시 학생이 보는 최종 사이트 | 실제 배포된 vercel.app 사이트 화면 |
| 제외 | SenEdu/SenGPT 화면 | 2차시 6~8 | 사용자 캡처 자리표시자만 사용 |
| 성공 | Playwright/Chromium 공개 캡처 | 데모 사이트 | 설치된 Chromium headless를 직접 지정해 캡처 |

## 자리표시자로 남겨야 할 화면

- SenEdu/SenGPT 시작 화면, 프롬프트 입력 화면, 조건표 응답 화면, HTML 제작 프롬프트 변환 결과
- GitHub/Vercel 실습 핵심 화면은 실제 로그인/데모 프로젝트 화면으로 교체 완료

## 실패 이유

- SenEdu/SenGPT는 계정/학생정보 노출 가능성이 있어 여전히 마스킹본 필요.
- Vercel 완료 화면 중 잘못 캡처된 Codex 화면은 PPT에 사용하지 않았다.