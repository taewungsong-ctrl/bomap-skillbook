# 보험 상담 스킬북 (도입원용)

팀장 스킬북에서 개인정보(고객 이름·연락처, 팀장 개인 문서 링크)를 빼고 옮긴 버전입니다.

## 들어 있는 스킬

| 스킬 | 하는 일 |
| --- | --- |
| bomap-intake | 보맵플래너 접수·재터치 고객 처리 (메모, 인사, 캡처, 보장분석 문구, 승인 후 발송) |
| insurance-coverage-analysis | 보장분석 (기준: `skills/insurance-coverage-analysis/references/기준북.md`) |
| insurance-company-comparison | 에즈 영업지원 → 한장 보험료 비교로 생보·손보 1~3순위 |
| closing-playbook-update | 클로징 사례 정리, 플레이북 갱신 |
| consultation-case-analysis | 상담 사례 패턴·가설 분석 |
| insurance-consulting-common-rules | 모든 보험 답변 공통 규칙 |
| browser-task-safe-run | 브라우저 작업 승인·보고 규칙 |
| token-efficient-work | 토큰 절약 기준 |

## 설치

### Claude Code (데스크톱 앱 Code 탭 또는 터미널)
1. 이 저장소에 초대받은 GitHub 계정으로 로그인되어 있어야 합니다.
2. Claude Code 입력창에 차례로 입력합니다.
```
/plugin marketplace add <저장소주소>
/plugin install bomap-skillbook@bomap-skillbook
```
3. 말투 다듬기에 쓰는 humanizer 스킬도 설치합니다.
```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```
업데이트: `/plugin marketplace update bomap-skillbook`

### claude.ai (웹·데스크톱 채팅)
`dist/` 폴더의 zip을 하나씩 내려받아 **설정 → 기능(Capabilities) → Skills → 스킬 업로드**로 올립니다.

## 처음 쓸 때 준비
- 보맵플래너, 에즈 영업지원은 본인 계정으로 직접 로그인합니다. 비밀번호·인증은 Claude에게 맡기지 않습니다.
- 고객에게 보내는 그림 3장(갱신비갱신, 우선수위, 실손변천사)은 팀장에게 받아 바탕 화면 `상담 이미지` 폴더에 둡니다.
- Claude Docs에 '보장분석 작업 기록'(작업 노트·분석 사례 기록·변경 이력 탭)과 '클로징 플레이북' 문서는 처음 쓸 때 Claude가 만들어 줍니다.
- 기준북의 핵심보장·권장 금액·실손 기준은 팀장 기준입니다. 바꿀 점이 있으면 팀장에게 건의해 주세요.
