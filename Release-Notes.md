# 릴리스 이력

전체 자산·체크섬: [GitHub Releases](https://github.com/SosomLab/nexa-beep/releases)

## v0.1.3 (2026-08-11)

- **Windows 더블클릭·시작 메뉴 무반응 수정** — 탐색기 실행 감지 → 창 모드(macOS 번들 판정과 대칭)
- **파일 전송 종단 확인(ack)** — 발신 "완료"가 소켓 쓰기가 아니라 **수신측 격리 성공**으로 확정("전달됨 · 확인 대기" → 완료) + 미확인 전송 중 종료 가드
- **주소 직접 연결 모달**(⌘/Ctrl+K) — 형식 검증(host:port · [v6]:port)
- **연결 무정지 완결** — 수동 주소 연결도 워커 스레드로(죽은 주소에 UI가 멈추지 않음) · 목록 행 "연결 중" 표시
- Windows 배포 실기 검증(설치/업그레이드/제거·MotW 전파·winget validate) 반영

## v0.1.2 (2026-08-11)

- **macOS 앱 더블클릭 무반응 수정** — `.app` 번들 실행 = 창 모드 + 실물 발견
- 클립보드 macOS/Linux 실물 구현(pbcopy · wl-copy/xclip)
- 스크롤바 자동 숨김을 벽시계 기준으로 정정 + `ui.scrollbar_hide` 설정
- 컨텍스트 메뉴 컨트롤 신설(말풍선·입력란 우클릭)

## v0.1.1 / v0.1.0 (2026-08-11 · 첫 공개)

- 5타깃 × 2채널 배포 파이프라인(태그 push 자동 공개) — Windows x64/ARM64 · macOS x64/ARM64 · Linux x64
- NSIS 설치본(사용자 단위·무권한) · dmg · deb · 포터블(zip/tar.gz) · `SHA256SUMS.txt`
- Homebrew 탭(`kiros33/tap`) — Cask(.app) + Formula(포터블)
- winget·Chocolatey 매니페스트 자동 생성(게시는 스위치로 잠금)
- macOS 격리 실측 반영: 서명 없는 앱 + quarantine = SIGKILL → Cask postflight 격리 제거(임시방편 — 서명·공증 로드맵)

---

릴리스 이후 main에 병합된 것(다음 릴리스 후보): 설정 영속(재시작 유지) · 신원·신뢰 핀 영속(R-17 해소) · 신원 키 백업/복원(핫 로딩) · 표시 이름 정제 기본값(R-19 해소)·즉시 재공지 · Windows MotW 표식 · Switch 컨트롤·컨트롤 크기 옵션 · **프로필 일습**(편집 화면·공개 토글·세션 경유 교환·목록 아바타·프로필 보기 카드) · **이미지 격리 디코드(imgdec)** — 아바타 실사진 · 설정 설명 워드랩.
