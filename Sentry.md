# 🛠️ Sentry를 적용한 이유
운영 중 발생하는 예외나 에러를 실시간으로 수집하고 분석하여 문제를 조기에 발견하고 빠르게 대응하기 위함입니다. 브라우저마다 다르게 나타날 수 있는 문제를 사전에 포착하기 어려운데 Sentry는 사용자 환경에서 발생한 예외를 자동으로 수집하여 디버깅 효율을 극대화할 수 있게 도와줍니다.

### 1. 클라이언트 오류 추적

- try-catch 또는 console.error 만으로는 운영 중 어떤 오류가 발생했는지 파악하기 어려움
- Sentry는 에러 발생 시 call stack, 브라우저 정보, 사용자 행동 경로 등을 함께 기록


### 2. 사용자 기반 문제 파악

- 에러가 특정 사용자에서만 반복 발생하는지 확인 가능
- 동일한 문제가 몇 명에게 얼마나 자주 발생했는지도 집계


### 3. GA로는 감지되지 않는 문제 추적

- Google Analytics는 사용자의 행동(log) 중심이고,
- Sentry는 에러와 상태(trace) 중심 → 서로 보완적인 관계

# ⚙️ GA4 적용 방법
### 1. DSN 발급

Sentry 콘솔에서 React 프로젝트를 생성하고 DSN 값을 발급받습니다.

### 2. 환경변수 등록

.env 파일에 다음과 같이 등록합니다.
```
REACT_APP_SENTRY_DSN=https://abc123xyz456@sentry.io/1234567
```

### 3. SDK 설치

```
npm install @sentry/react @sentry/tracing
```

### 4. Sentry 초기화

index.tsx에서 Sentry.init()을 호출하고, browserTracingIntegration()으로 퍼포먼스 트래킹을 활성화합니다.

### 5. 성능/에러 확인

Insights / All Transactions: 성능 데이터 확인

Issues: 에러 목록과 상세 정보 확인

# 🔍 사용 예시

왼쪽 사이드바 explore에 All Transactions에서는 프로젝트 사이트에서 발생하는 대부분의 작업들을 확인할 수 있다.

추가로, 왼쪽 사이드바에서 insights 탭에서 sentry에서 감지한 성능적인 부분을 확인할 수 있다.

<img width="1504" height="700" alt="sentry1" src="https://github.com/user-attachments/assets/4ec1249e-d858-4383-9363-67dce12ea1c7" />

---

피드화면에서 프로젝트에서 발생한 에러들을 확인할 수 있다.

에러에 대해 상세한 정보(브라우저 종류, OS, 사용자 정보 등)들을 확인하고 싶다면 해당 에러를 클릭해 알 수 있다.

<img width="2994" height="600" alt="sentry2" src="https://github.com/user-attachments/assets/10a88bac-4dee-47fb-8a39-3f384f1d40b1" />
