<img width="1000" height="600" alt="ga screenshot" src="https://github.com/user-attachments/assets/2d27835d-c24f-4f68-9f01-a7c1fc242c7e" />

# 🛠️ Google Analytics를 적용한 이유
우리 서비스는 사용자 방문 행동과 핵심 기능 사용 현황을 정량적으로 파악하기 위해 Google Analytics 4(GA4)를 도입했습니다.

이를 통해 유입·이탈 지점, 기능별 사용 빈도, 개선 실험의 효과를 데이터로 검증하고, 결과를 기능 개선·UI/UX 리팩터링·마케팅 전략의 기초 자료로 활용합니다.

특히 GA4는 이벤트 기반 데이터 수집 구조를 지원해, SPA 환경에서도 사용자 행동을 유연하게 추적할 수 있습니다.


### 1. 유입/이탈 흐름 파악
사용자가 어떤 경로로 접속했는지, 어느 페이지에서 이탈하는지 확인 가능

페이지별 방문 수·체류 시간을 기반으로 UX 문제 진단하며, 현재는 단일 페이지 서비스지만, 향후 페이지 확장에 대비해 적용

### 2. 핵심 기능 사용률 파악
버튼 클릭, 특정 동작 등의 이벤트 트래킹으로 기능별 사용 빈도 분석하자주 쓰이는 기능과 잘 쓰이지 않는 기능을 구분

사용률 데이터를 기반으로 기능 제거, 리디자인, 개선 방향 결정

현재는 동선 검증 버튼 사용 빈도 측정에 활용, 모든 버튼에 커스텀 이벤트 트리거 부착

### 3. 실험 결과 측정
기능 개선 실험 시 사용자 반응을 수치로 측정해 객관적으로 비교

예: 버튼 문구·위치 변경 후 클릭률 변화 분석

# ⚙️ GA4 적용 방법
### 1. 측정 ID 발급

GA4 콘솔에서 새 데이터 스트림을 생성하고 **측정 ID(G-XXXXXXX)**를 발급받습니다.

### 2. 환경변수 등록

.env 파일에 다음과 같이 등록합니다.

```
REACT_APP_GA4_MEASUREMENT_ID=G-XXXXXXX
```

### 3. GA4 초기화 훅 구현

useGoogleAnalytics 훅을 만들어 페이지뷰·이벤트를 초기화 및 전송합니다.

### 4. 라우트 감싸기

각 라우트 컴포넌트를 LayoutWithAnalytics로 감싸 페이지 진입 시 페이지뷰가 전송되도록 설정합니다.

### 5. 라우터 호환성

createBrowserRouter 사용 시에도 동일하게 동작하며, 경로 변경 시 페이지뷰가 정상적으로 기록됩니다.

# 🔍 사용 예시

장소 추가하기 모달 열기 버튼에 적용한 ga 예시입니다. 
```
import { useGoogleEventTrigger } from '@/libs/googleAnalytics/hooks/useGoogleEventTrigger';

const SearchButton = () => {
  const { triggerEvent } = useGoogleEventTrigger();

  const handleClick = () => {
    triggerEvent({
      action: 'click',
      category: 'place',
      label: '장소 추가하기 모달 열기 버튼',
    });
  };

  return <button onClick={handleClick}>검색</button>;
};
```

버튼에 적용해둔 6가지 ga 항목을 다음 첨부된 이미지와 같이 확인할 수 있습니다. 

<img width="419" height="536" alt="image" src="https://github.com/user-attachments/assets/48bb8354-422f-47f9-8e94-578cde5560da" />