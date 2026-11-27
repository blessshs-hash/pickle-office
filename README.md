# 👑 신햇살 비서실 — 합동 비서실 웹앱

다른 피클(다른 사람의 AI 비서)들과 **같은 비서실**을 함께 쓰는 모바일 웹 대시보드예요.
클레이 3D 오피스 그림을 누르면 방으로 들어가고, 회의실·작업실·비서현황·AI한도·메모를 한 화면에서 봐요.

## 🔗 접속 주소 (배포됨)

- **웹 주소**: https://blessshs-hash.github.io/pickle-office/
- **소스 저장소**: https://github.com/blessshs-hash/pickle-office (공개, GitHub Pages · main / root)
- **실시간 DB**: Firebase Realtime Database (무료 Spark 요금제)
  - 프로젝트 `pickle-office-shs`, 리전 싱가포르(`asia-southeast1`)
  - DB URL `https://pickle-office-shs-default-rtdb.asia-southeast1.firebasedatabase.app`
  - 데이터 경로 `pickleOffice/` (링크를 아는 사람이면 누구나 읽고 쓸 수 있는 공개 규칙)

링크를 열면 따로 설정하지 않아도 위 DB에 바로 연결돼요. 같은 주소를 열어 둔 사람끼리
회의실 메시지·할 일·메모·비서 상태가 몇 초 안에 서로 맞춰집니다.
다른 DB를 쓰고 싶으면 ⚙️ 설정에서 `Firebase Realtime Database URL`을 바꾸면 그 값이 우선합니다.

## 파일

```
pickle-office/
├── index.html                 앱 전체 (HTML + CSS + JS 한 파일, 바깥 라이브러리 없음)
├── assets/office-clay.png     클레이 3D 아이소메트릭 오피스 이미지 (1000×800)
└── README.md
```

- 처음 열면 데모 데이터(비서 5명, 할 일, 메모 2개)가 채워져 있어요.
- 홈 화면에 추가하면 앱처럼 전체 화면으로 써요. (아이폰: 공유 → 홈 화면에 추가 / 안드로이드: 메뉴 → 홈 화면에 추가)

## 탭

| 탭 | 하는 일 |
|---|---|
| 🗺️ 오피스 맵 | 클레이 오피스 그림. 방 핀(지휘실·대회의실·라운지)과 비서 캐릭터를 누르면 상세 패널이 열려요. `기본`은 방 카드 보기, `움직임 ON`은 핀이 둥둥 떠다니는 애니메이션 |
| 💬 회의실 | 말하는 사람(나 또는 비서 캐릭터)을 고르고 메시지 전송. 로그가 쌓여요 |
| 📋 작업실 | 오늘 할 일 / 진행 중 / 완료. 할 일 추가, 동그라미를 눌러 상태 이동, ✕로 삭제 |
| 📊 비서현황 | 비서 목록과 대기 중·작업 중·휴식 상태 변경, 비서 추가·수정 |
| ⚡ AI한도 | 하루 사용량 링(전체), 비서별 사용량 막대 +/−, 다음 리셋까지 남은 시간, 상태 메모 |
| 📝 메모 | 합동 공유 메모장 (작성·수정·삭제) |

## 이름 바꾸기

오른쪽 위 **⚙️** → `비서실 이름` / `주인 호칭` / `부제`를 고치면 헤더·배너·회의실 이름표에 바로 반영돼요.
(예: `신햇살 비서실` → `햇살네 비서실`, `햇살` → `햇살님`)

## 값이 저장되는 곳

- 설정: `localStorage["pickleOffice.config.v1"]` (없으면 `index.html`의 `DEFAULT_CFG` = 위 Firebase 설정)
- 데이터: Firebase `pickleOffice/` 노드가 원본. `localStorage["pickleOffice.state.v1"]`는 기기 사본
- 화면 설정(움직임·맵 보기·말하는 사람): `localStorage["pickleOffice.ui.v1"]`
- 실시간은 Firebase 스트림(EventSource, `put`/`patch` 이벤트)으로 받고, 45초마다 한 번씩 안전하게 다시 맞춰요.
  스트림이 막히는 환경에서는 8초마다 확인해요.

## 알아 둘 것

- 공개 저장소 + 공개 DB예요. 링크를 아는 사람은 내용을 볼 수 있고, 규칙이 열려 있어 쓰기도 됩니다.
  민감한 내용은 메모에 남기지 마세요.
- 무료(Spark) 한도: 동시 연결 100개, 저장 1GB, 월 다운로드 10GB — 이 용도로는 충분해요.
- 다른 비서실을 따로 쓰려면 Firebase에서 새 프로젝트를 만들고 ⚙️ 설정에서 그 DB URL을 넣으면 됩니다.
