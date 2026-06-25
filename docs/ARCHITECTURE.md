# 아키텍처

## 시스템 개요
- Runtime/Framework: Expo/React Native, Expo Router, Firebase
- Language: TypeScript
- 주요 책임: 모바일 우선 스터디룸 앱 경험을 제공하고, Expo Web/PWA 링크 배포로 MVP 1.0 베타를 검증한 뒤 같은 코드베이스로 iOS/Android 앱 빌드를 준비한다.
- 외부 의존성: Firebase Auth, Cloud Firestore, Realtime Database, Cloud Functions, Firebase Hosting, Kakao OAuth, Expo/EAS

## 아키텍처 원칙
- 화면, 상태관리, 방 로직, 타이머 로직은 iOS/Android 앱 전환을 전제로 앱 기준으로 만든다.
- Expo Web/PWA는 별도 웹 제품이 아니라 베타 검증을 위한 배포 경로다.
- 화면 컴포넌트는 Firebase SDK를 직접 호출하지 않는다. Firebase 접근은 feature별 repository/service/hook 경계를 통해 수행한다.
- 일반 영속 데이터는 Firestore에 저장한다.
- 접속 상태, presence, 방 안의 빠른 상태 동기화는 Realtime Database에 저장한다.
- 서버 기준 타이머는 클라이언트의 초 단위 백그라운드 실행에 의존하지 않는다. 서버 timestamp와 누적 시간을 저장하고 클라이언트는 표시 시간만 계산한다.
- MVP 기본 캐릭터, 테마, BGM 에셋은 앱 번들에 포함한다. Firebase Storage는 MVP 이후 꾸미기, 상점, 유료 테마처럼 동적 에셋이 필요할 때 도입한다.
- 개인정보는 기능에 필요한 최소 범위만 수집한다. 생년월일, 실명, 전화번호, 학교, 직장, 정확한 위치, 보호자 원문 연락처는 MVP 기본 데이터 모델에 저장하지 않는다.
- 공개방 화면에 표시되는 데이터와 운영/신고 데이터는 저장소와 권한을 분리한다.

## 디렉터리 구조
```text
app/
  _layout.tsx
  (auth)/
    sign-in.tsx
    sign-up.tsx
    onboarding.tsx
  (tabs)/
    index.tsx
    rooms.tsx
    profile.tsx
  room/
    [roomId].tsx
  admin/
    reports.tsx

assets/
  characters/
  themes/
  bgm/

src/
  shared/
    components/
    constants/
    errors/
    lib/
      firebase/
      kakao/
      time/
      privacy/
    theme/
    validation/
  entities/
    user/
    room/
    seat/
    study-session/
    report/
  features/
    auth/
      components/
      hooks/
      repositories/
      services/
      schemas/
    onboarding/
    rooms/
    study-room/
    timer/
    goals/
    reactions/
    question-room/
    moderation/
    admin/
    privacy/
  stores/
    app-store.ts
  test/
    fixtures/
    mocks/
    utils/

firebase/
  functions/
  firestore.rules
  database.rules.json
  firebase.json
```

## 모듈 경계
- `app/`: Expo Router 라우트와 화면 진입점만 둔다. 비즈니스 로직과 Firebase 접근을 직접 구현하지 않는다.
- `src/shared`: 공통 UI, 테마, Firebase 초기화, Kakao OAuth helper, 시간 계산, 공통 오류, zod 검증 스키마를 둔다.
- `src/entities`: User, Room, Seat, StudySession, Report 같은 도메인 타입과 순수 계산 함수를 둔다.
- `src/features/auth`: 이메일 로그인, Kakao OAuth, Firebase custom token 로그인, 세션 구독, 로그아웃을 담당한다.
- `src/features/onboarding`: 닉네임 설정, 기본 사람형 캐릭터 선택, 만 14세 미만 법정대리인 동의 여부 처리를 담당한다.
- `src/features/rooms`: 공개방 목록, 공개/비공개방 생성, 초대 코드/링크 입장, 방 이름/테마 수정을 담당한다.
- `src/features/study-room`: 방 입장 후 좌석 선택/이동, 실시간 유저 표시, 초과 인원 목록 표시, 캐릭터 클릭 패널을 담당한다.
- `src/features/timer`: 집중/휴식/오프라인 상태, 서버 기준 타이머, 누적 공부 시간 계산을 담당한다.
- `src/features/goals`: 오늘 목표와 최대 3개 투두를 담당한다.
- `src/features/reactions`: 방 안 리액션 전송과 짧은 표시 상태를 담당한다.
- `src/features/question-room`: 방 단위 텍스트 질문방 메시지 작성, 조회, 보관 정책을 담당한다.
- `src/features/moderation`: 유저 신고, 차단, 방장 강퇴, 강퇴 유저 재입장 제한을 담당한다.
- `src/features/admin`: 신고 목록과 유저 제재 상태를 확인하는 최소 운영 화면을 담당한다.
- `src/features/privacy`: 가입 동의, 만 14세 미만 법정대리인 동의 상태, 탈퇴/삭제 요청, 개인정보 처리방침 링크와 동의 버전 표시를 담당한다.
- `firebase/functions`: Kakao custom token 발급, 빈 공개방 자동 닫힘, 공개방 생성 제한, 운영성 서버 작업을 담당한다.

## 외부 의존성
- `Firebase Auth`: 이메일 로그인과 Firebase uid 기준 사용자 인증을 담당한다.
- `Kakao OAuth`: MVP 베타에서는 웹 OAuth + Cloud Functions custom token 방식으로 Firebase Auth에 연결한다. 정식 앱 출시 시점에 Kakao 네이티브 SDK 도입 여부를 ADR로 재검토한다.
- `Cloud Firestore`: 사용자 프로필, 방 메타데이터, 목표/투두, 질문방 메시지, 신고/차단/강퇴 기록 같은 영속 데이터를 저장한다.
- `Realtime Database`: 방 접속 presence, 좌석 점유, 집중/휴식/오프라인 상태처럼 빠르게 변하는 실시간 상태를 저장한다.
- `Cloud Functions`: Kakao custom token 발급, 서버 timestamp 기반 작업, 빈 공개방 자동 닫힘, 운영 정책 enforcement를 담당한다.
- `Firebase Hosting`: Expo Web/PWA 베타 링크 배포 후보로 사용한다.
- `Expo/EAS`: 개발 빌드, preview build, iOS/Android 앱 빌드와 배포 준비를 담당한다.
- `Firebase App Check`: Firestore, Realtime Database, Cloud Functions 호출이 승인된 앱/웹 클라이언트에서 온 것인지 확인하는 보호 계층으로 도입을 검토한다.

## 상태와 저장소
- 영속 상태: Firestore의 `users`, `rooms`, `roomMembers`, `goals`, `questionMessages`, `reports`, `blocks`, `kicks` 컬렉션에 저장한다.
- 실시간 상태: Realtime Database의 `roomPresence`, `roomSeats`, `roomStatuses`, `roomTimers`, `roomReactions` 경로에 저장한다.
- 로컬 UI 상태: Zustand store와 feature-local React state에 저장한다.
- 입력 검증: zod 스키마를 기준으로 정의한다. 단순 입력은 직접 state로 처리하고, 복잡한 폼이 생기면 `react-hook-form`을 도입한다.
- 에셋 상태: MVP 기본 캐릭터, 테마, BGM은 `assets/`에 번들로 포함한다.
- 마이그레이션 전략: MVP 초기에는 Firestore schema version을 문서 필드로 관리하고, 구조 변경이 필요할 때 Cloud Functions 또는 일회성 admin script로 마이그레이션한다.
- 로그 상태: 클라이언트와 Cloud Functions 로그에는 이메일, 카카오 식별자, 동의 증적, 질문방 본문, 신고 본문을 기록하지 않는다.
- 푸시 상태: 푸시 알림 payload에는 질문방 메시지 본문, 닉네임, 이메일, 신고 내용 등 개인정보가 될 수 있는 값을 넣지 않는다. 필요한 경우 generic type과 대상 화면 id만 보낸다.

## 개인정보와 보안 경계
- 계정 식별은 Firebase Auth의 `uid`를 기준으로 한다. Kakao OAuth의 원본 access token, refresh token, Kakao 사용자 원본 식별자는 클라이언트 저장소와 Firestore에 저장하지 않는다.
- 카카오 로그인 매핑이 필요하면 Cloud Functions 내부에서만 검증하고, Firestore에는 Firebase `uid`와 provider link 상태만 저장한다.
- 이메일 주소는 Firebase Auth 관리 영역에 두고, Firestore 사용자 프로필에는 표시용 이메일을 중복 저장하지 않는다.
- 공개 프로필은 `nickname`, `characterId`, 방 안 상태, 표시용 공부 시간처럼 서비스 화면에 필요한 값으로 제한한다.
- 나이 확인은 `ageGateStatus` 같은 enum으로 저장한다. 생년월일이나 주민등록번호 같은 직접 식별 가능 정보는 저장하지 않는다.
- 만 14세 미만 법정대리인 동의는 `guardianConsentStatus`, `consentVersion`, `consentedAt`, `verificationProvider`, `verificationReceiptId` 같은 증적 참조 중심으로 저장한다. 보호자 이름/연락처 원문 저장은 법률 검토 전 금지한다.
- 질문방 메시지와 오늘 목표/투두에는 사용자가 개인정보를 입력할 수 있으므로 방 참여자와 작성자 권한을 기준으로 읽기/수정 권한을 제한한다.
- 신고 사유와 제재 기록은 운영 데이터로 분리하고, 신고자/대상자/운영자 외에는 읽을 수 없게 한다.
- 차단/강퇴 기록은 대상 사용자에게 불필요한 신고자 정보를 노출하지 않는다.
- 탈퇴 시 사용자 프로필, 목표/투두, presence, 표시용 식별자는 삭제하거나 익명화한다. 신고/제재 기록처럼 운영상 보관이 필요한 데이터는 별도 보관 기간과 접근 권한을 둔다.
- 개인정보 처리방침, 서비스 이용약관, 만 14세 미만 동의 문구는 버전으로 관리하고 사용자가 동의한 버전을 저장한다.
- 분석 이벤트를 도입할 경우 이메일, 질문방 본문, 목표/투두 본문, 신고 사유를 이벤트 속성에 넣지 않는다.

## 주요 데이터 모델 초안
- `users/{uid}`: `nickname`, `characterId`, `ageGateStatus`, `guardianConsentStatus`, `termsVersion`, `privacyPolicyVersion`, `createdAt`, `updatedAt`, `role`
- `userPrivate/{uid}`: `authProvider`, `providerLinkStatus`, `guardianConsentReceiptId`, `consentedAt`, `deletedAt`
- `rooms/{roomId}`: `name`, `visibility`, `themeId`, `ownerUid`, `maxMembers`, `inviteCode`, `status`, `createdAt`, `updatedAt`, `closedAt`
- `rooms/{roomId}/members/{uid}` 또는 `roomMembers/{roomId_uid}`: `role`, `joinedAt`, `lastSeenAt`, `kickedAt`
- `goals/{uid_yyyyMMdd}`: `goalText`, `todos`, `updatedAt`
- `questionMessages/{messageId}`: `roomId`, `uid`, `body`, `createdAt`, `deletedAt`
- `reports/{reportId}`: `reporterUid`, `targetUid`, `reason`, `status`, `createdAt`, `resolvedAt`
- `blocks/{blockId}`: `ownerUid`, `blockedUid`, `createdAt`
- `kicks/{roomId_uid}`: `roomId`, `uid`, `kickedByUid`, `createdAt`
- `roomPresence/{roomId}/{uid}`: `online`, `lastChangedAt`
- `roomSeats/{roomId}/{seatId}`: `uid`, `updatedAt`
- `roomStatuses/{roomId}/{uid}`: `status`, `updatedAt`
- `roomTimers/{roomId}/{uid}`: `status`, `startedAt`, `pausedAt`, `accumulatedSeconds`, `updatedAt`
- `roomReactions/{roomId}/{reactionId}`: `uid`, `type`, `createdAt`, `expiresAt`

## 보관 및 삭제 정책 초안
- 사용자 프로필: 계정 유지 기간 동안 보관하고, 탈퇴 시 삭제 또는 익명화한다.
- 오늘 목표/투두: 기본적으로 사용자별 당일 데이터로 취급하고, 장기 통계 기능이 확정되기 전에는 불필요하게 누적 보관하지 않는다.
- 질문방 메시지: MVP 기본 보관 기간은 30일 후보로 두고, 구현 전 확정한다. 삭제된 메시지는 본문을 제거하고 삭제 상태만 남긴다.
- presence, 좌석, 리액션: 실시간 상태 데이터이므로 짧은 TTL 또는 방 종료 시 정리한다.
- 신고/차단/강퇴 기록: 베타 운영과 악용 방지를 위해 별도 보관 기간을 두고, 운영자 권한으로만 접근한다.
- Cloud Functions 로그: 장애 분석에 필요한 기술 로그만 남기고 개인정보 본문은 남기지 않는다.

## 데이터 흐름
```text
앱 시작
-> Firebase Auth 세션 확인
-> users/{uid} 프로필 조회
-> 온보딩 필요 시 닉네임/캐릭터/동의 처리
-> userPrivate/{uid}는 본인 또는 서버 권한으로만 조회
-> 홈 또는 공개방 목록 진입
```

```text
카카오 로그인
-> Kakao OAuth 인증
-> Cloud Functions에서 Kakao 사용자 검증
-> Firebase custom token 발급
-> Firebase Auth 로그인
-> users/{uid} 생성 또는 조회
-> 원본 Kakao token과 provider 원본 응답은 저장하지 않음
```

```text
방 생성
-> rooms service가 입력값 검증
-> Firestore transaction으로 공개방 생성 제한 확인
-> rooms/{roomId} 생성
-> 초대 코드 생성
-> 생성자를 방장 member로 기록
-> 스터디룸 화면으로 이동
```

```text
방 입장
-> 초대 코드/링크 또는 공개방 목록에서 roomId 획득
-> Firestore에서 room 상태, 차단/강퇴 여부, 정원 확인
-> Realtime Database에 presence 기록
-> roomPresence, roomSeats, roomStatuses, roomTimers 구독 시작
-> 8명 좌석형 화면과 초과 인원 목록 표시
```

```text
좌석 선택/이동
-> 사용자가 seatId 선택
-> Realtime Database transaction 실행
-> 좌석이 비어 있으면 uid 기록
-> 이미 점유된 좌석이면 실패 응답
-> 화면에 성공/실패 상태 표시
```

```text
집중/휴식 타이머
-> 사용자가 집중 또는 휴식 시작
-> 서버 timestamp 기준으로 roomTimers/{roomId}/{uid} 갱신
-> 클라이언트는 startedAt + accumulatedSeconds로 표시 시간 계산
-> 앱 재접속 시 서버 상태를 다시 읽어 표시 시간 복구
```

```text
질문방 메시지
-> 사용자가 메시지 입력
-> zod 스키마로 길이와 빈 값 검증
-> Firestore questionMessages에 저장
-> roomId 기준 최신 메시지 구독
-> 방 참여자만 읽기 허용
-> 보관 기간이 지난 메시지는 정책에 따라 정리
```

```text
운영 기능
-> 유저 신고/차단/강퇴 요청
-> 권한과 대상 상태 확인
-> reports, blocks, kicks에 기록
-> 강퇴 사용자는 해당 room 입장 단계에서 차단
-> 운영자 화면은 reports와 제재 상태를 조회
-> 신고자 정보와 신고 본문은 최소 권한으로만 접근
```

## 오류 처리
- 사용자 입력 오류: zod schema 또는 feature-level validator로 검증하고, 입력 필드 근처에 복구 가능한 메시지를 표시한다.
- 인증 오류: Firebase Auth 오류를 사용자 친화 메시지로 매핑하고, 재로그인 또는 다른 로그인 방식을 안내한다.
- Kakao OAuth 실패: OAuth 취소, 토큰 만료, custom token 발급 실패를 구분해 다시 시도할 수 있게 한다.
- 네트워크 끊김: 상단 배너로 연결 재시도 상태를 표시하고, 재연결 후 Firestore/Realtime Database 구독을 다시 동기화한다.
- 좌석 충돌: Realtime Database transaction 실패 시 "이미 선택된 좌석입니다"를 표시하고 최신 좌석 상태를 반영한다.
- 타이머 복구: 클라이언트 시간만 신뢰하지 않고 서버 timestamp와 누적 시간으로 재계산한다.
- 권한 오류: 방장/운영자 전용 기능은 클라이언트에서 버튼을 숨기고, 서버 규칙과 Cloud Functions에서도 다시 검증한다.
- 외부 의존성 실패: Firebase 또는 Cloud Functions 실패 시 동일 작업을 중복 생성하지 않도록 idempotency key 또는 transaction을 우선 사용한다.
- 개인정보 처리 오류: 동의 상태가 불명확하거나 필수 동의 버전이 누락된 사용자는 방 입장 전에 온보딩/동의 화면으로 되돌린다.
- 삭제/탈퇴 오류: 삭제 작업은 재시도 가능하게 만들고, 일부 삭제 실패 시 운영자 확인이 필요한 상태로 기록한다.

## 보안 및 권한 경계
- Firestore/Realtime Database security rules는 Firebase Auth uid를 기준으로 작성한다.
- 사용자는 자기 프로필, 자기 목표/투두, 참여 가능한 방 데이터만 쓰거나 읽을 수 있다.
- `userPrivate/{uid}`는 본인과 서버/운영자 최소 권한에서만 읽을 수 있으며 공개방 목록이나 방 참여자 조회에 사용하지 않는다.
- 방장 기능은 `rooms/{roomId}.ownerUid` 또는 member role을 기준으로 검증한다.
- 운영자 화면은 `users/{uid}.role == "admin"`인 사용자만 접근할 수 있다.
- 유저 신고, 차단, 강퇴 기록은 클라이언트에서 임의 수정할 수 없도록 Cloud Functions 또는 엄격한 security rules를 사용한다.
- 환경변수와 API key는 코드에 하드코딩하지 않는다. 공개 가능한 Firebase client config와 비공개 server secret을 구분한다.
- Firestore/Realtime Database security rules는 테스트 대상이다. 권한 우회, 타인 프로필 조회, 비참여 방 메시지 조회, 운영 데이터 직접 수정 시도를 실패 케이스로 검증한다.
- Firebase client config는 비밀로 취급하지 않지만, Kakao client secret, Firebase Admin SDK credential, OAuth 검증 secret은 Cloud Functions 환경변수 또는 Secret Manager에만 둔다.
- App Check 적용 후에는 Firestore, Realtime Database, Cloud Functions에 대해 enforcement 가능 여부를 단계적으로 켠다.

## 테스트 전략
- 단위 테스트: 타이머 계산, 좌석 충돌 판단, 방 입장 제한, 권한 체크, zod 입력 스키마를 테스트한다.
- 컴포넌트 테스트: 로그인/온보딩, 방 만들기, 방 목록, 스터디룸 좌석, 타이머 표시, 질문방 입력의 주요 상태를 테스트한다.
- 보안 규칙 테스트: Firestore/Realtime Database security rules를 Firebase Emulator에서 테스트한다. 타인 데이터 접근, 비참여 방 조회, 신고/제재 기록 직접 수정, 동의 누락 사용자의 방 입장 시도를 거부해야 한다.
- 통합 테스트: 초기에는 Firebase repository를 mock으로 대체하고, 안정화 단계에서 Firebase Emulator 기반 테스트를 추가한다.
- 수동 검증: 2명 이상 접속, 공개방 생성, 초대 링크 입장, 좌석 선택/이동, 집중/휴식 전환, 재접속 복구, 질문방 메시지, 신고/차단/강퇴를 확인한다.
- 개인정보 수동 검증: 신규 가입 동의 버전 저장, 만 14세 미만 분기, 탈퇴 요청, 타인 프로필 접근 차단, 운영자 화면 접근 제한을 확인한다.
- 베타 검증: Expo Web/PWA 링크 배포 후 50명 초대, 하루 5개 방 운영, 평균 공부 세션 30분 이상 지표를 확인한다.
