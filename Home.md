# Nexa Beep

**제로 컨피그 로컬 네트워크 메신저** — 서버 주소 입력·계정 생성·상대 등록이 전부 없다.
실행하면 같은 LAN의 사용자가 자동으로 목록에 뜨고, 고르면 즉시 대화한다.

- 조직: **SosomLab** · 개발: Sangyong Bae
- 라이선스: PolyForm Noncommercial 1.0.0
- 최신 릴리스: **v0.6.1** (2026-10-20 · macOS 화면 공유·원격 데스크톱 중 종료 수정 · 오프라인 상태 한눈 표시 · 종료 기록 crash.log · 설정 창 가벼움 · 종전 v0.6.0 = 꺼진 상대와도 대화창 · 오프라인 메시지 즉시 전달 · 내 상태(온라인/오프라인) · 개발자 상세 로그 · 종전 v0.5.0 = 같은 사용자 기기 간 **따라잡기**(꺼져 있던 기기가 놓친 대화를 형제에게서 받음)·읽음 동기 · 대화 이어 보기(발신 사본·접기) · 대화 창 체감 속도 · 설정 화면 개편·라이선스·새 파일 대화상자 · Windows x64/ARM64 · macOS x64/ARM64 · Linux x64(`.deb`·`.rpm`) — 설치본+포터블 · [[Release-Notes]])
- 릴레이 서버: **beepd-v0.2.6** (별도 릴리스 — [[Relay-Server]] 참조 · 공식 기본 서버 `beepd.sosomlab.com`)
- 패키지 매니저: Homebrew ✓(자동 추종) · apt/dnf ✓(pkg.sosomlab.com) · Chocolatey = **0.3.0 게시**(10-10 승인 · `choco install nexa-beep` · `nexa-beep-portable` · beepd 0.2.6) · 0.6.0 ×2 제출 · 모더레이션 대기(0.6.1은 승인 뒤 제출) · winget = **설치본 0.2.16·포터블 0.2.17·beepd 0.2.6 게시**(`winget install SosomLab.NexaBeep` · `SosomLab.NexaBeep.Portable`) · 0.6.0 제출(검수 중 · 0.6.1은 승인 뒤) — 검수 중인 버전은 Releases 자산 직접 → [[Install]]

## 정체성 (절대 원칙)

| 원칙 | 내용 |
| --- | --- |
| **제로 컨피그** | 실행 = 참여. 사전 등록·계정·서버 설정을 요구하는 설계는 채택하지 않는다 (DR-1) |
| **E2E 암호화 필수** | Noise_XX(X25519·ChaCha20-Poly1305·BLAKE2s). 어떤 중계도 평문을 못 본다 (DR-7) |
| **봉투만 본다** | 어떤 계층도 자기 일에 필요한 만큼만 보고, 내용은 보지 않는다 |
| **전 렌더링 자체 구현** | OS 위젯·UI 프레임워크(Qt/Electron/WebView) 금지 — 전 플랫폼 동일 UI · 커스텀 컨트롤 19종 (DR-6) |
| **수신 파일 무해화** | 보낸 사람이 누구든 4단계 게이트(협상→`.beepq` 격리→검사→승인 실체화) (DR-13) |
| **예산 게이트** | 유휴 RSS ≤30MB · 산출물 ≤10MB/타깃 · 런타임 의존 0 (DR-5) |

## 문서

- ★ [[User-Guide]] — **사용자 가이드**(화면 캡처와 함께 · 09-05 신설 — 최근 개선 기능 위주)
- [[Install]] — 설치(Homebrew·포터블·설치본)
- [[Relay-Server]] — 릴레이 서버(다른 네트워크와 통신 · 공식 서버·자가 호스팅)
- [[Features]] — 기능 현황(마일스톤별)
- [[Architecture]] — 아키텍처 개요
- [[Security]] — 보안 모델
- [[Development]] — 빌드·테스트·개발 규율
- [[Release-Notes]] — 릴리스 이력

> 상세 설계 문서 45종(00~44)·ADR 14종(✅13/📐1)은 저장소 [docs/](https://github.com/SosomLab/nexa-beep/tree/main/docs)에 있다.
> 이 위키는 **요약·안내**이고, 단일 진실 원천(SSOT)은 언제나 저장소 docs다.
