# 코드 컨벤션
## 변수 & 함수명

1. 변수명은 소문자 **카멜 케이스(camelCase)** 를 사용한다.
2. 함수는 가급적 **동사 접두사**를 붙여 작성한다.
3. 불린 변수는 `is`, `can`, `has` 등의 접두사를 붙인다.
4. 배열 변수는 **복수형** 또는 `List` 접미사를 붙인다.
5. 상수는 **대문자 스네이크 케이스(SCREAMING_SNAKE_CASE)** 로 작성한다.
6. 객체 형태의 상수도 동일하게 작성한다.
    
    ```tsx
    const HELLO = {
      hiWorld: "hiWorld",
    };
    ```
    

## 함수 네이밍

1. 반환 값이 불린인 함수는 `is`, `can`, `has` 접두사를 붙인다.
2. 무언가를 생성하는 함수는 `create` 접두사를 붙인다.
3. 특정 값을 가져오는 함수는 `get` 접두사를 붙인다.
4. props로 전달하는 이벤트 핸들러 함수는 `on` 접두사를 붙인다.
5. 컴포넌트 내부에서 정의하는 이벤트 핸들러 함수는 `handle` 접두사를 붙인다.
6. 배열 메서드를 사용해 반환하는 값은 메서드 이름을 변수명에 포함한다.
    
    ```tsx
    const filteredNames = names.filter(...);
    const findNames = names.find(...);
    const mapNames = names.map(...);
    ```
    
7. 배열을 변환하여 반환하는 함수는 `convert` 접두사를 붙인다.
    
    ```tsx
    const convertArrayToSomething = (array) => { ... };
    ```
    

## 리액트

1. 컴포넌트의 props 타입은 `interface`로 정의하고 **`Props` 접미사**를 붙인다.
2. 그 외의 타입은 `type`으로 정의하고 **`Type` 접미사**를 붙인다.
3. 모든 타입 이름은 **파스칼 케이스(PascalCase)** 로 작성한다.
    
    ```tsx
    type HelloWorldType = { ... };
    interface HelloWorldProps { ... };
    ```
    
4. React 타입은 `React.` 접두어 없이 **개별 import** 하여 사용한다.
    
    ```tsx
    import { ReactNode } from 'react';
    ```
    
5. context 객체의 이름에는 **`Context` 접미사**를 붙인다.
6. context를 사용하는 커스텀 훅에는 **`Context` 접미사**를 붙인다.
7. children을 반환하는 provider 컴포넌트에는 **`Provider` 접미사**를 붙인다.
    
    ```tsx
    const HelloContextProvider = ({ children }) => {
      return <HelloContext.Provider>{children}</HelloContext.Provider>;
    };
    ```
    

## 폴더 및 파일 구조

1. 폴더명은 항상 **복수형**으로 작성한다.
    
    예: `components`, `hooks`, `utils`
    
2. 컴포넌트 내부의 폴더 및 파일은 **파스칼케이스(PascalCase)** 로 작성한다.
    
    ```tsx
    src/
      components/
        @common/
        SomethingButton/
          SomethingButton.tsx
          SomethingButton.test.ts
          SomethingButton.styles.ts
    ```
    
3. 그 외의 유틸, 훅, 스타일 등은 **카멜케이스(camelCase)** 로 작성한다.
    
    ```tsx
    src/
      components/
      hooks/
      utils/
      ...
    ```

---
# 코드 리뷰 규칙
- 24시간 이내에 리뷰를 해야 한다.
- 3명이 모두 Approve 해야만 Merge 할 수 있다.
- 단순 지적이 아니라 이유와 대안을 함께 제시
- 개인 취향이 아닌 팀 기준에 따라 판단
- 만약 전날 오전 10시 30분까지 PR이 리뷰되지 않았다면 아침에 모두 모여 같이 리뷰하는 시간을 갖는다.
- Merge한 사람이 branch를 삭제한다.
- 긴급한 사항인 경우에는 1시간 이내에 리뷰요청에 응한다.

---
# 리뷰어 체크포인트
- [ ] 코드의 목적과 동작이 명확한가?  
- [ ] 불필요한 반복 또는 하드코딩은 없는가?   
- [ ] 함수/변수명이 역할을 잘 표현하고 있는가?  
- [ ] 주석이나 TODO가 남아 있지는 않은가?  
- [ ] 테스트 케이스나 예외 처리가 적절히 있는가?  

