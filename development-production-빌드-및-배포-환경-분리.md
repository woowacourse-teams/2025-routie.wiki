## 우리가 배포 환경을 분리하는 이유

우리 팀은 다음과 같은 이유로 환경을 분리했습니다.

1. 실제 배포 전과 같은 조건에서 검증 필요
    - 기능 개발이 끝난 뒤, 로컬 개발 환경이 아닌 배포 환경과 동일한 조건에서 동작을 확인하고 싶었습니다.
    - 이를 위해 운영 도메인(`routie.me`)과 개발 도메인(`dev.routie.me`)을 나누어, 브랜치에 따라 다른 환경으로 배포되도록 구성했습니다.
2. 서버 분기
    - 개발 모드에서는 개발 서버 API를, 운영 모드에서는 실제 서버 API를 사용하도록 분리했습니다.
    - 이를 위해 환경변수(`.env.dev`, `.env.prod`)를 나누어 관리했습니다.
3. 소스맵 보안
    - 디버깅 편의를 위해 개발 모드에서는 소스맵을 노출하지만,
    - 운영 배포에서는 코드 유출을 막기 위해 `hidden-source-map`을 사용했습니다.
4. 환경변수 주입
    - API 서버 주소, 키값 등 환경별로 다른 설정을 배포 시 자동으로 주입할 수 있도록 구성했습니다.
5. 빌드 목적 차이
    - 개발 환경: 빠르고 편하게 확인하는 것이 목표 → `eval-source-map`, HMR(Hot Module Replacement) 사용
    - 운영 환경: 안전하고 최적화된 빌드가 목표 → 코드 압축, 청크 분리, 캐시 최적화

---

## 실제 Webpack 설정

### 공통 설정 (`webpack.common.js`)

- entry/output
    - `entry`: `./src/index.tsx`
    - `output`: contenthash 기반 파일명으로 캐시 무효화 대응
- alias
    - `@` → `src` 디렉토리 참조
- loader
    - `ts-loader`: TypeScript 컴파일
    - `asset`: 이미지 파일 관리
    - `style-loader` + `css-loader`: CSS 처리
- plugin
    - `HtmlWebpackPlugin`: `index.html` 템플릿 사용
    - `DefinePlugin`: 빌드 버전(`package.json`), 빌드 날짜를 상수로 주입

```jsx
plugins: [
  new HtmlWebpackPlugin({
    template: 'public/index.html',
  }),
  new DefinePlugin({
    __BUILD_VERSION__: JSON.stringify(require('./package.json').version),
    __BUILD_DATE__: JSON.stringify(new Date().toISOString()),
  }),
],
```

### 개발 환경 설정 (`webpack.dev.js`)

- mode: `development`
- devtool: `eval-source-map` (빠른 빌드 & 디버깅 편의성)
- devServer:
    - HMR(Hot Reloading) 활성화
    - SPA 라우팅을 위한 `historyApiFallback: true`
- 환경변수: `.env.dev` 사용

```jsx
plugins: [
  new Dotenv({
    path: './.env.dev',
    systemvars: true,
  }),
],
```

---

### 운영 환경 설정 (`webpack.prod.js`)

- mode: `production`
- devtool: `hidden-source-map` (내부 디버깅용 소스맵만 유지, 외부 노출 차단)
- 환경변수: `.env.prod` 사용
- 최적화: `splitChunks` 옵션으로 코드 스플리팅

```jsx
optimization: {
  splitChunks: { chunks: 'all' },
},
```

---

## 정리

- 개발 환경 (dev 브랜치, `dev.routie.me`)
    - 빠른 빌드, 디버깅 편의성, 개발 서버 API 사용
- 운영 환경 (main 브랜치, `routie.me`)
    - 코드 최적화, 보안 강화, 실제 서버 API 사용

즉,

개발자는 빠르고 편리한 개발 환경에서 작업할 수 있고

사용자는 안전하고 최적화된 운영 환경을 경험할 수 있게 됩니다.