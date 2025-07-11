# ✅ Commit Convention

## ▶️ 기본 원칙

- **AngularJS Commit Convention**을 사용합니다.

## ▶️ 커밋 타입

- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 관련
- `style`: 스타일 변경 (포매팅 수정, 들여쓰기 추가 등)
- `refactor`: 코드 리팩토링
- `test`: 테스트 관련 코드
- `chore`: 그 외 자잘한 수정

## ▶️ 커밋 메시지 형식

```
<type>: <title> (필수)

<body> (생략 가능)

```

## ▶️ 커밋 메시지 예시

```
feat: 사용자 로그인 기능 추가

- JWT 토큰 기반 인증 구현
- 로그인 API 엔드포인트 추가
- 사용자 세션 관리 로직 구현

```

## ⚠️ 주의사항

- 제목과 본문은 한글로 작성합니다.

---

# ✅ Branch Convention

## ▶️ 브랜치 구조

- 유지 브랜치 (영구 브랜치)
    - `main`: 프로덕션 배포용 브랜치
    - `develop`: 개발 통합 브랜치
- 임시 브랜치 (develop에서 파생)
    - `feature`: 새로운 기능 개발
    - `fix`: 버그 수정
    - `refactor`: 코드 리팩토링
    - `chore`: 기타(빌드, 배포 등) 작업

## ▶️ 브랜치 명명 규칙

```
<type>/<ticket-number>-<brief-description>
```

## ▶️ 브랜치 이름 예시

- `feature/RTI-1-user-authentication`
- `fix/RTI-2-login-validation-error`
- `refactor/RTI-3-user-service-cleanup`
- `chore/RTI-4-update-dependencies`

## ▶️ 브랜치 플로우

1. 개발 시작
    
    ```bash
    git checkout develop
    git pull origin develop
    git checkout -b feature/RTI-22-new-feature
    ```
    
2. 개발 완료 후
    
    ```bash
    git push origin feature/RTI-22-new-feature
    ```
    
3. 코드 리뷰 및 머지
    - 2명의 리뷰어 승인 후 스쿼시 머지
    - 머지 후 머지를 한 리뷰어가 feature 브랜치 삭제

## ▶️ 브랜치 관리

- `main` 브랜치는 항상 배포 가능한 상태를 유지합니다
- `develop` 브랜치는 다음 릴리스를 위한 개발 브랜치입니다
- 임시 브랜치는 작업 완료 후 반드시 삭제합니다
- 핫픽스가 필요한 경우 `main`에서 `fix` 브랜치를 생성합니다

## ⚠️ 주의사항

- 절대 `main` 브랜치에 직접 커밋하지 않습니다
- 임시 브랜치에서 다른 임시 브랜치로의 직접 머지는 금지합니다
- 모든 변경사항은 반드시 PR을 통해 진행합니다

---

# ✅ Pull Request Convention

## ▶️ 기본 정책

- **필수 리뷰어**: 기본적으로 2명의 리뷰어 승인 후 머지 가능
- **머지 방식**: 스쿼시 머지 사용
- **PR 크기**: 과도하게 커지기 전에 의식적으로 분할
- **라벨**:
    - 프론트엔드 혹은 백엔드 역할을 의미하는 라벨을 붙여야 합니다
    - type 라벨(feat, refactor 등)을 붙여야 합니다
- 리뷰어는 코드 품질, 비즈니스 로직, 테스트 커버리지를 중점적으로 검토합니다

## ▶️ PR 제목 형식

```
<type>: <title>
```

예시

- `feat: 로그인 기능 구현`
- `fix: 로그인 버그 수정`
- `refactor: 사용자 서비스 코드 정리`

## ▶️ 필수 라벨

PR 작성 시 다음 라벨들을 반드시 붙여야 합니다

- 영역 라벨
    - `Frontend`: 프론트엔드 관련
    - `Backend`: 백엔드 관련
- 타입 라벨
    - `Feature`: 새로운 기능
    - `Fix`: 버그 수정
    - `Refactor`: 리팩토링
    - `Docs`: 문서 관련
    - `Style`: 스타일 변경
    - `Test`: 테스트 관련
    - `Chore`: 기타 작업

## 🚨 예외 상황 (리뷰 없이 개인 머지 가능한 상황)

### **급박한 보안/운영 이슈**

- Secret key, API key 등 민감 정보 유출
- 서비스 전체 다운을 야기하는 크리티컬 버그
- 보안 취약점 긴급 패치
- 결제, 로그인 등 핵심 기능 완전 장애

### **기술적 긴급 상황**

- 배포 실패로 인한 롤백 및 핫픽스
- 외부 라이브러리 크리티컬 보안 업데이트
- 외부 API 변경으로 인한 긴급 대응

### **단순 작업 (코드 로직 변경 없음)**

- README, 컨벤션 등 순수 문서 수정
- 환경 설정 파일만 수정 (.gitignore, package.json 등)
- 파일 내용 변경 없이 대규모 코드 스타일만 변경
- 대규모 패키지 구조 변경

### **주의사항**

- 예외 상황에서도 반드시 PR을 생성해야 합니다
- 머지 후 팀에 즉시 알리고, 가능한 빠른 시일 내에 사후 리뷰를 받습니다
- PR 없이 직접 commit 금지