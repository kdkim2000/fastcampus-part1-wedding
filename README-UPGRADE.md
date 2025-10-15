# Windows 11 + Node.js v22.17.0 환경에서의 수정 사항

현재 package.json을 분석한 결과, **호환성 및 보안 문제**가 있습니다. 다음 사항들을 수정해야 합니다.

---

## 🚨 주요 문제점 및 해결방안

### 1. **react-query 버전 문제** ⚠️ 중요

**문제**: `react-query` v3는 구버전이며, 현재는 `@tanstack/react-query`로 패키지명이 변경됨

**해결**:
```bash
# 기존 패키지 제거
yarn remove react-query

# 최신 패키지 설치
yarn add @tanstack/react-query
```

**코드 수정 필요**:
```typescript
// ❌ 기존 코드
import { useQuery } from 'react-query'

// ✅ 수정 코드
import { useQuery } from '@tanstack/react-query'
```

---

### 2. **json-server 버전 문제** ⚠️ 중요

**문제**: `json-server` v0.17.4는 Node.js v18+ 환경에서 일부 호환성 문제 발생 가능

**해결**:
```bash
# 최신 버전으로 업데이트
yarn add -D json-server@latest

# 또는 안정적인 v1 버전 사용
yarn add -D json-server@^1.0.0-alpha.1
```

**package.json scripts 수정**:
```json
{
  "scripts": {
    "dev:db": "json-server --watch db.json --port=8888"
  }
}
```

---

### 3. **TypeScript 버전 업데이트 권장**

**문제**: TypeScript v4.4.2는 너무 오래됨 (현재 v5.x)

**해결**:
```bash
yarn add -D typescript@latest
```

**주의**: React 18.2와 호환되는 TypeScript 5.x 사용 권장

---

### 4. **Swiper 버전 명시 필요**

**문제**: `"swiper": "^9"`는 메이저 버전만 지정 (현재 v11까지 출시)

**해결**:
```bash
# 현재 v9 고정 (교재 호환성)
yarn add swiper@^9.4.1

# 또는 최신 버전 사용
yarn add swiper@latest
```

**v11 사용 시 import 변경 필요**:
```typescript
// v9
import { Swiper, SwiperSlide } from 'swiper/react'
import 'swiper/css'

// v11 (변경 없음, 호환됨)
```

---

### 5. **Webpack 5.102.1 보안 업데이트**

**문제**: Webpack v5.102.1에 보안 취약점 가능성

**해결**:
```bash
yarn add -D webpack@latest
```

---

### 6. **ESLint 설정 충돌 가능성**

**문제**: ESLint v8과 React Scripts v5의 내장 ESLint 버전 충돌 가능

**해결 (충돌 발생 시)**:
```json
// package.json
{
  "resolutions": {
    "eslint": "^8.46.0"
  }
}
```

---

## 📋 최종 권장 package.json

```json
{
  "name": "part1-wedding",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@tanstack/react-query": "^4.36.1",
    "@testing-library/react": "^13.0.0",
    "@testing-library/user-event": "^13.2.1",
    "@types/jest": "^27.0.1",
    "@types/node": "^20.0.0",
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "classnames": "^2.3.2",
    "date-fns": "^2.30.0",
    "react": "^18.2.0",
    "react-copy-to-clipboard": "^5.1.0",
    "react-day-picker": "^8.8.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1",
    "sass": "^1.69.5",
    "swiper": "^9.4.1",
    "typescript": "^5.3.3",
    "web-vitals": "^2.1.0"
  },
  "scripts": {
    "start": "craco start",
    "build": "craco build",
    "eject": "craco eject",
    "lint": "eslint \"src/**/*.{js,jsx,ts,tsx}\"",
    "lint:fix": "eslint --fix \"src/**/*.{js,jsx,ts,tsx}\"",
    "dev:db": "json-server --watch db.json --port=8888"
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  },
  "packageManager": "yarn@3.6.1",
  "devDependencies": {
    "@babel/plugin-syntax-flow": "^7.27.1",
    "@babel/plugin-transform-react-jsx": "^7.27.1",
    "@craco/craco": "^7.1.0",
    "@testing-library/dom": "^10.4.1",
    "@testing-library/jest-dom": "^5.17.0",
    "@types/react-copy-to-clipboard": "^5.0.4",
    "@types/testing-library__jest-dom": "^5.14.9",
    "craco-alias": "^3.0.1",
    "eslint": "^8.46.0",
    "eslint-config-prettier": "^8.10.0",
    "eslint-config-react-app": "^7.0.1",
    "eslint-plugin-prettier": "^5.0.0",
    "eslint-plugin-react": "^7.33.1",
    "json-server": "^1.0.0-alpha.1",
    "postcss": "^8.5.6",
    "prettier": "^3.0.1",
    "webpack": "^5.107.0",
    "webpack-font-preload-plugin": "^1.5.0"
  }
}
```

---

## 🔧 설치 및 실행 순서

### 1단계: 기존 패키지 정리
```bash
# node_modules 삭제 (Yarn Berry는 .yarn/cache 사용하지만 혹시 모를 충돌 방지)
rm -rf node_modules
# Windows에서는: rmdir /s /q node_modules

# Yarn 캐시 정리
yarn cache clean
```

### 2단계: 패키지 재설치
```bash
# 의존성 설치
yarn install

# Yarn PnP SDK 재생성 (VSCode 연동)
yarn dlx @yarnpkg/sdks vscode
```

### 3단계: TypeScript 설정 확인
```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "allowJs": true,
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

### 4단계: VSCode TypeScript 버전 선택
1. `Ctrl + Shift + P`
2. "TypeScript: Select TypeScript Version" 검색
3. "Use Workspace Version" 선택

---

## ⚠️ Windows 환경 특정 이슈

### 1. **경로 구분자 문제**
Windows는 백슬래시(`\`)를 사용하지만, package.json의 스크립트는 슬래시(`/`) 사용

**현재 scripts는 문제없음** (이미 올바르게 설정됨)

### 2. **권한 문제**
PowerShell에서 스크립트 실행 정책 오류 발생 시:

```powershell
# PowerShell 관리자 권한으로 실행
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### 3. **포트 충돌**
8888 포트가 이미 사용 중인 경우:

```bash
# 포트 변경
yarn dev:db  # 다른 포트로 실행

# 또는 package.json 수정
"dev:db": "json-server --watch db.json --port=9999"
```

---

## 🔍 코드 변경이 필요한 파일

### 1. React Query 관련 파일

**파일**: `src/index.tsx` 또는 `src/App.tsx`

```typescript
// ❌ 기존 코드
import { QueryClient, QueryClientProvider } from 'react-query'

// ✅ 수정 코드
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      suspense: true,
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
})
```

### 2. useQuery 사용 파일

**모든 `useQuery` import 수정**:

```typescript
// ❌ 기존
import { useQuery } from 'react-query'

// ✅ 수정
import { useQuery } from '@tanstack/react-query'
```

---

## ✅ 설치 후 테스트

```bash
# 1. TypeScript 컴파일 확인
yarn tsc --noEmit

# 2. ESLint 확인
yarn lint

# 3. JSON Server 실행 (터미널 1)
yarn dev:db

# 4. 개발 서버 실행 (터미널 2)
yarn start
```

---

## 🐛 예상 가능한 에러 및 해결

### 에러 1: "Module not found: Can't resolve 'react-query'"
**해결**: `react-query` → `@tanstack/react-query` 변경 완료 확인

### 에러 2: "Cannot find module '@craco/craco'"
**해결**: 
```bash
yarn add -D @craco/craco@latest
```

### 에러 3: Yarn PnP 관련 "Cannot find module"
**해결**:
```bash
yarn dlx @yarnpkg/sdks vscode
# VSCode 재시작
```

### 에러 4: json-server 실행 오류
**해결**:
```bash
# 전역 설치
npm install -g json-server

# 또는 npx 사용
npx json-server --watch db.json --port=8888
```

---

## 📌 요약

**필수 수정 사항**:
1. ✅ `react-query` → `@tanstack/react-query` (중요!)
2. ✅ `json-server` 최신 버전 또는 v1.x
3. ✅ TypeScript v5.x 업데이트
4. ✅ 모든 import 구문 수정

**선택 수정 사항**:
- Webpack 최신 버전 (보안)
- Sass 최신 버전
- Swiper 버전 명시

위 수정사항을 적용하면 **Node.js v22.17.0 + Windows 11** 환경에서 안정적으로 실행됩니다! 🚀