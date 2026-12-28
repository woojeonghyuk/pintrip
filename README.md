<p align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.webp" width="88" height="88" alt="PinTrip 앱 아이콘">
</p>
<h1 align="center">PinTrip</h1>
<p align="center">스크린샷이나 링크에서 여행 장소를 찾아 친구들과 한 지도에 모으는 Android 앱</p>
<p align="center"><strong>Kotlin · Firebase · Kakao Maps · Vercel</strong></p>

## Project Overview

여행 전에 여러 앱에서 발견한 장소를 여행방에 모으고, 친구들과 같은 지도를 보며 다음 목적지를 고릅니다. 이미지·링크·텍스트에서 장소 후보를 추출해 카카오 검색 결과와 매칭하고, 사용자가 확인한 장소만 방에 저장합니다.

## Key Features

- **여행방과 초대** — 이메일로 로그인하고 여행방을 만들거나 6자리 코드·HTTPS 초대 링크로 참여합니다. 로그인 전에 받은 초대도 인증 후 이어서 처리합니다.
- **장소 추출과 저장** — 스크린샷, 링크, 텍스트에서 Gemini로 장소 후보를 추출합니다. 카카오 검색으로 위치를 확인하고, 결과가 맞지 않으면 직접 검색할 수 있습니다.
- **공유 지도와 좋아요** — 방에 저장한 장소를 지도와 목록에서 보고 카테고리별로 필터링합니다. 장소 상세에서는 좋아요를 추가하거나 취소할 수 있습니다.
- **Shake to Pick** — 휴대폰을 흔들거나 버튼을 눌러 현재 카테고리의 장소 후보 중 하나를 고르고 지도에서 위치를 확인합니다.
- **알림과 여행 모드** — 방 멤버가 장소를 추가하면 다른 멤버에게 푸시를 보냅니다. 여행 모드에서는 위치 포그라운드 서비스가 방에 저장된 근처 장소를 알려줍니다.

## Tech Stack

| 영역 | 기술 |
| --- | --- |
| Android | Kotlin, XML, ViewBinding, AppCompat, Material 3, ViewModel, LiveData, Coroutines, WorkManager |
| 장소 추출·검색·지도 | Firebase AI Logic (Gemini), jsoup, Retrofit, Kakao Local API, Kakao Maps SDK v2 |
| 인증·데이터·초대 | Firebase Authentication, Cloud Firestore, Firestore Security Rules, Firebase Hosting |
| 알림 백엔드 | Vercel Serverless Functions, TypeScript, Firebase Admin SDK, Firebase Cloud Messaging |
| 테스트 | JUnit, MockWebServer, Espresso, Mocha, Chai, Firestore Emulator |

## System Architecture

```mermaid
flowchart LR
    Invite["Firebase Hosting · HTTPS 초대"] -->|초대 코드 전달| App["Android · Activity / ViewModel / Repository"]
    App -->|이메일 인증| Auth["Firebase Authentication"]
    App -->|방 · 멤버 · 저장 장소| DB["Cloud Firestore"]
    App -->|장소 후보 추출| AI["Firebase AI Logic · Gemini"]
    App -->|장소 검색과 지도 표시| Kakao["Kakao Local API · Maps SDK"]
    App -->|장소 저장 성공 후 요청 예약| Worker["Android WorkManager"]
    Worker -->|ID 토큰과 알림 배치 ID| API["Vercel · 친구 장소 추가 API"]
    API -->|ID 토큰 검증| Auth
    API -->|멤버십 · 작성자 조회 / 발송 상태 기록| DB
    API -->|작성자를 제외한 수신 기기에 발송| FCM["Firebase Cloud Messaging"]
    FCM -->|장소 상세 또는 방 지도로 연결| Device["수신 Android 기기"]
```

방에는 카카오 장소 ID와 URL, 등록자·카테고리 등 앱의 메타데이터를 저장합니다. 장소명·주소·좌표는 카카오에서 다시 조회합니다. 앱의 Firestore 접근은 보안 규칙으로 제어하며, Admin SDK를 사용하는 알림 API는 요청자의 ID 토큰·방 멤버십·장소 작성자를 서버에서 확인합니다. [데이터 계약](docs/data-contract.md) · [알림 API](functions/api/friend-place-added.ts)

## My Contributions

[@woojeonghyuk](https://github.com/woojeonghyuk)이 원본 팀 저장소에 제출해 병합된 PR 기준입니다.

| 담당 영역 | 구현 내용 | 원본 PR |
| --- | --- | --- |
| 방 생성·목록·참여 | 방과 초대 코드의 원자적 생성, 로그인 후 내 방 목록 진입, 코드 복사 및 참여, 기존 멤버·방장 상태 처리 | [#15](https://github.com/ljseop1030/pintrip/pull/15) · [#16](https://github.com/ljseop1030/pintrip/pull/16) |
| 초대 링크 | Deep Link 검증과 로그인 전 초대 보관, 시스템 공유 시트 연결, Firebase Hosting 기반 HTTPS 안내 페이지와 코드 복사 경로 구현 | [#17](https://github.com/ljseop1030/pintrip/pull/17) · [#25](https://github.com/ljseop1030/pintrip/pull/25) |
| Firestore 데이터·접근 제어 | 장소 저장·조회와 중복 저장 방지, 방 생성·가입 규칙 및 에뮬레이터 테스트, 본인 좋아요만 변경할 수 있도록 규칙 확장 | [#4](https://github.com/ljseop1030/pintrip/pull/4) · [#15](https://github.com/ljseop1030/pintrip/pull/15) · [#16](https://github.com/ljseop1030/pintrip/pull/16) · [#29](https://github.com/ljseop1030/pintrip/pull/29) |
| 회원가입·인증 상태 | 이메일 회원가입, 누락 프로필 복구, ViewModel 기반 중복 제출·지연 응답 처리 및 회귀 테스트 | [#7](https://github.com/ljseop1030/pintrip/pull/7) · [#33](https://github.com/ljseop1030/pintrip/pull/33) |
| 서버리스 푸시 | Vercel API와 WorkManager·FCM 연결, ID 토큰·멤버십·작성자 검증, 배치 중복 처리와 재시도, 계정별 기기 토큰 등록·정리 | [#35](https://github.com/ljseop1030/pintrip/pull/35) |
| Shake to Pick | 가속도 센서 감지 및 추첨 로직, 지도 화면 연결, 회전 시 추첨 상태 보존과 수동 버튼 제공 | [#20](https://github.com/ljseop1030/pintrip/pull/20) · [#30](https://github.com/ljseop1030/pintrip/pull/30) |

## Technical Challenges & Solutions

- **가입을 한 번의 쓰기로 검증** — 초대 코드에 연결된 가입 증빙과 본인 멤버십 추가를 같은 쓰기에서 처리했습니다. Firestore 규칙이 두 변경의 일관성을 검사하고 기존 멤버의 정보 변경을 차단합니다. [PR #16](https://github.com/ljseop1030/pintrip/pull/16)
- **카카오톡에서 열리는 초대** — 앱 전용 URI를 클릭 가능한 링크로 인식하지 않는 경우를 해결하기 위해 HTTPS 안내 페이지를 공유하도록 바꿨습니다. 안내 페이지에서 앱을 열거나 코드를 복사할 수 있고, 앱은 미처리 초대를 인증 후 복원합니다. [PR #17](https://github.com/ljseop1030/pintrip/pull/17) · [PR #25](https://github.com/ljseop1030/pintrip/pull/25)
- **알림 배치의 재시도와 중복 완화** — Firebase Spark를 유지하면서 Vercel에 발송 API를 두었습니다. 한 번의 장소 저장을 배치 ID로 묶고, 서버는 기기별 발송 상태와 처리 권한을 기록합니다. 전송 직후 서버 상태 기록이 실패해 재발송되는 경우에도 앱이 같은 계정의 이벤트 ID를 확인해 중복 표시를 줄입니다. [PR #35](https://github.com/ljseop1030/pintrip/pull/35)
- **추첨 화면의 센서 수명 관리** — 화면이 활성 상태이고 추첨 후보가 있을 때만 추첨 대기 중에 센서를 등록합니다. 감지 쿨다운을 적용하고 방 화면에 이미 로드된 후보를 재사용해 추첨 과정에서 추가 장소 조회를 피합니다. [PR #20](https://github.com/ljseop1030/pintrip/pull/20) · [PR #30](https://github.com/ljseop1030/pintrip/pull/30)

## Testing

| 검증 범위 | 테스트 예시 | 실행 위치 및 명령 |
| --- | --- | --- |
| Android 단위 테스트 | 초대 URI 검증·복원, 센서 임계값과 쿨다운, 추첨 상태, 로그아웃 중 재진입과 알림 필터링 | 루트에서 `./gradlew :app:testDebugUnitTest` |
| Android 계측 테스트 | Gemini 응답 모델과 Gemini·카카오 연동 테스트 코드 | [app/src/androidTest](app/src/androidTest) |
| 알림 서버 | API 요청 검증, 배치 집계, 작성자 제외, 기기별 발송 상태와 오류 처리 | `functions/`에서 `npm ci` 후 `npm test` |
| Firestore 규칙 | 비멤버 접근 거부, 가입 증빙과 멤버십의 원자적 쓰기, 좋아요 필드 검증 | `rules-tests/`에서 `npm ci` 후 `npm run test:emulator` |

알림 PR 검증 기록에는 Android 단위 테스트 301개, 서버 테스트 19개, Firestore 규칙 테스트 68개 통과와 Debug 빌드 성공이 남아 있습니다. 같은 기록에서 서로 다른 계정의 실기기 간 푸시 수신과 클릭 이동은 미검증으로 명시했습니다. [PR #35 테스트 기록](https://github.com/ljseop1030/pintrip/pull/35)

## Team & Project Information

| 항목 | 내용 |
| --- | --- |
| 과목 | 서울과학기술대학교 2026학년도 2학기 Mobile Programming |
| 프로젝트 상태 | 종료 · 최종 학점 A+ |
| 팀원 | [@ljseop1030](https://github.com/ljseop1030) · [@Kimhyewon0621](https://github.com/Kimhyewon0621) · [@woojeonghyuk](https://github.com/woojeonghyuk) |

장소 추출·매칭과 수동 확인 흐름은 @ljseop1030이, 지도·장소 상세 및 여행 모드는 @Kimhyewon0621이 담당했습니다. [추출 PR #14](https://github.com/ljseop1030/pintrip/pull/14) · [장소 확인 PR #26](https://github.com/ljseop1030/pintrip/pull/26) · [방 홈 PR #27](https://github.com/ljseop1030/pintrip/pull/27) · [상세 화면 PR #28](https://github.com/ljseop1030/pintrip/pull/28) · [여행 모드 PR #34](https://github.com/ljseop1030/pintrip/pull/34)

## Original Repository

원본 팀 저장소와 전체 개발 이력은 [ljseop1030/pintrip](https://github.com/ljseop1030/pintrip)에서 확인할 수 있습니다. 이 저장소는 팀 프로젝트와 개인 기여를 소개하는 [woojeonghyuk/pintrip](https://github.com/woojeonghyuk/pintrip) 포트폴리오입니다.
