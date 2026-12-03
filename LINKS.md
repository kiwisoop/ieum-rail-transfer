# 소스 코드 및 실행 링크

휴먼컴퓨터인터페이스 과제 08 「Claude Code를 활용한 기획 결과물 구현 및 공유」  
최수인 · 학번 223631

코레일톡 ‘나의 티켓’ 화면을 참고하여, 열차 탑승 중 승차권에서 오송역 환승 정보(도착·출발 간격, 하차 후 도보 이동시간, 이동 후 남는 시간, 다음 승차홈과 경로)를 확인하도록 구성한 모바일 웹 프로토타입이다.

> 메모장 등에서 링크가 눌리지 않으면 괄호 안 주소를 복사해 브라우저 주소창에 붙여 넣으면 된다.

## 한눈에 보기

| 과제 제출물 | 링크 |
| --- | --- |
| 1. 소스 코드 / GitHub 저장소 | https://github.com/kiwisoop/ieum-rail-transfer |
| 2. 배포된 웹사이트 | https://kiwisoop.github.io/ieum-rail-transfer/ |
| 3. 개발 과정에서 사용한 프롬프트 전체 | https://github.com/kiwisoop/ieum-rail-transfer/blob/main/PROMPTS.md |
| 4. 프로젝트 설명 및 주요 기능 요약 | https://github.com/kiwisoop/ieum-rail-transfer/blob/main/PROJECT.md |
| 저장소 안내(평가 기준별 확인 위치 포함) | https://github.com/kiwisoop/ieum-rail-transfer#readme |

## 1. 구현한 프로젝트의 소스 코드

공개 GitHub 저장소의 main 브랜치에서 최종 모바일 웹 프로토타입을 확인할 수 있다. 모바일 화면과 기능은 `mobile` 폴더에 있으며, 공통 경로·시설 자료는 저장소 최상위의 `routes.mjs`·`facilities.mjs`, 사진은 `assets` 폴더에 있다. 별도 패키지 없이 HTML·CSS·JavaScript로 작성했다.

- [GitHub 공개 저장소](https://github.com/kiwisoop/ieum-rail-transfer)
- [모바일 소스 코드 바로 보기](https://github.com/kiwisoop/ieum-rail-transfer/tree/main/mobile)
- [제출 당시(2026-11-12) 상태 보기](https://github.com/kiwisoop/ieum-rail-transfer/tree/submitted-2026-11-12) · [제출 이후 바뀐 내용 비교](https://github.com/kiwisoop/ieum-rail-transfer/compare/submitted-2026-11-12...main)

## 2. 실행 가능한 결과물

GitHub Pages에 배포되어 있어 별도 설치 없이 휴대폰이나 PC 브라우저로 접속할 수 있다. 기본 주소를 열면 모바일 승차권 화면으로 이동하며, PC에서는 휴대폰 형태의 화면으로 표시된다.

- [배포된 웹사이트 실행](https://kiwisoop.github.io/ieum-rail-transfer/)
- [모바일 화면 바로 열기](https://kiwisoop.github.io/ieum-rail-transfer/mobile/)

- [시연 영상 보기 (1분 27초)](https://github.com/kiwisoop/ieum-rail-transfer/blob/main/assets/demo/demo.mp4)

체험할 수 있는 내용은 다음과 같다.

1. 두 구간 승차권 사이의 환승 카드에서 도착·출발 간격 15분, 바로 환승 도보 약 4분, 이동 후 남는 시간 약 11분을 확인한다.
2. 화면 위쪽 ‘운행 상황’에서 10분 지연을 선택하면 간격 15분 → 5분, 이동 후 약 11분 → 약 1분처럼 변경 전후 값이 함께 표시된다.
3. 시설 경유 안내에서 편의점 등 시설을 선택해 추가 도보시간을 비교하고, 지연 시 바로 환승 경로로 바꾼다.
4. 층별 안내도에서 다음 승차홈까지의 이동 방향과 층 전환 경로를 확인한다.

## 3. 개발 과정에서 사용한 프롬프트

최초 요청부터 기능 추가, 오류 수정, 디자인 개선까지의 요청을 입력 순서대로 정리했다. 1부(요청 1–67)는 과제 구현에 사용한 OpenAI Codex, 2부(요청 68–94)는 제출 후 발표 전 개선에 사용한 Claude Code의 기록이며, 각 요청 아래에 반영 결과와 확인 방법을 적었다. 같이 제출한 ‘개발 과정에서 사용한 프롬프트.md’는 1부까지의 내용이다.

- [GitHub에서 프롬프트 문서 확인](https://github.com/kiwisoop/ieum-rail-transfer/blob/main/PROMPTS.md)

## 4. 프로젝트 설명 및 주요 기능 요약

기획 배경(관련 기사·약관 인용 포함), 이전 과제 01–06과의 연결, 주요 기능, 코레일톡 참고 화면과의 비교, UI/UX 개선 과정, 확인 결과와 한계를 정리했다. 같이 제출한 ‘프로젝트 설명 및 주요 기능 요약.md’에 발표 전 보강 내용이 추가되어 있다.

- [GitHub에서 프로젝트 설명 확인](https://github.com/kiwisoop/ieum-rail-transfer/blob/main/PROJECT.md)
- [저장소 안내 README — 평가 기준별 확인 위치, 기획과 구현의 대응, 참고 자료](https://github.com/kiwisoop/ieum-rail-transfer#readme)
