# 프론트엔드 최적화 완전 정복 - Wedding 프로젝트 학습 가이드

## 📚 목차

1. [프로젝트 개요](#프로젝트-개요)
2. [환경 설정](#환경-설정)
3. [React 핵심 개념](#react-핵심-개념)
4. [최적화 기법](#최적화-기법)
5. [고급 패턴](#고급-패턴)
6. [배포 및 모니터링](#배포-및-모니터링)

---

## 프로젝트 개요

### 🎯 학습 목표

이 프로젝트는 **나만의 청첩장 만들기**를 통해 React의 핵심 개념과 웹 최적화 기법을 실무 수준으로 학습합니다.

### 📌 주요 학습 주제

**React 기초 및 활용**
- 컴포넌트 설계 및 합성
- 상태 관리 (useState, useContext)
- 부수 효과 처리 (useEffect)
- 성능 최적화 (memo, useCallback, useMemo)

**웹 최적화 기법**
- 정적 리소스 최적화 (이미지, 동영상, 폰트)
- 불필요한 렌더링 최소화
- 번들 사이즈 최적화
- 선언적 코드 작성

**UX 개선**
- 로딩 및 에러 처리
- 반응형 디자인
- 접근성 (Accessibility)

### 🏆 학습 결과물

- 실무 수준의 React 개발 능력
- 성능을 고려한 웹 설계 능력
- 포트폴리오 활용 가능한 프로젝트

---

## 환경 설정

### 기술 스택 및 선정 이유

#### **Create React App + TypeScript**
- **CRA**: React 프로젝트를 빠르게 시작할 수 있는 공식 보일러플레이트
- **TypeScript**: 타입 안정성으로 런타임 에러 사전 방지, 자동완성 및 리팩토링 용이

#### **Yarn Berry (PnP 모드)**

**NPM의 문제점**
- **node_modules의 비효율성**: 수천 개의 파일, 깊은 폴더 구조, 중복 설치
- **유령 의존성**: package.json에 명시되지 않은 패키지 사용 가능 (암묵적 의존성)
- **느린 설치 속도**: 파일 시스템 기반의 비효율적인 처리

**Yarn Berry PnP의 장점**
- **Plug'n'Play**: node_modules 없이 압축된 캐시와 의존성 맵만 사용
- **빠른 설치**: 의존성을 zip 파일로 관리, CI 시간 대폭 단축
- **엄격한 관리**: 명시되지 않은 패키지 사용 불가, 더 안전한 의존성 관리
- **디스크 공간 절약**: 중복 제거 및 압축으로 용량 최소화

#### **SCSS (Sass)**
- **변수 및 믹스인**: 재사용 가능한 스타일 정의
- **중첩 구조**: HTML 계층과 일치하는 직관적인 코드
- **모듈화**: 컴포넌트별 스타일 분리 및 관리

#### **ESLint + Prettier**
- **일관된 코드 스타일**: 팀 협업 시 코드 품질 유지
- **자동 포맷팅**: 저장 시 자동으로 코드 정리
- **버그 사전 방지**: 잠재적 문제 패턴 감지

### 프로젝트 초기 설정

**필수 단계**
1. Yarn 설치 및 CRA 프로젝트 생성
2. Yarn Berry 전환 및 PnP 모드 활성화
3. VSCode와 TypeScript 연동 (ZipFS 플러그인)
4. ESLint/Prettier 설정
5. 경로 별칭 설정 (Craco)
6. SCSS 설정

**주의사항**
- VSCode에서 워크스페이스 TypeScript 버전 선택 필수
- .gitignore에 Yarn Berry 관련 설정 추가
- .yarn/cache는 git에 포함하여 팀원 간 캐시 공유

---

## React 핵심 개념

### 1. 컴포넌트와 Props

**컴포넌트 설계 원칙**
- **단일 책임 원칙**: 하나의 컴포넌트는 하나의 역할만 수행
- **재사용성**: 범용적으로 사용 가능하도록 설계
- **Props 타입 명시**: TypeScript로 인터페이스 정의

**컴포넌트 분류**
- **Presentational Component**: UI 렌더링만 담당, 비즈니스 로직 없음
- **Container Component**: 데이터 페칭 및 상태 관리, UI 컴포넌트 조합
- **Layout Component**: 레이아웃 구조만 정의

### 2. 상태 관리 (State)

**useState의 이해**
- 컴포넌트의 동적 데이터를 관리
- 상태가 변경되면 컴포넌트 리렌더링
- 함수형 업데이트로 이전 상태 기반 변경 가능

**상태 배치 전략**
- **State Colocation**: 상태를 사용하는 곳과 가까운 위치에 배치
- **Lifting State Up**: 여러 자식이 공유하는 상태는 부모로 끌어올림
- **Context 활용**: 깊은 단계의 prop drilling 방지

**파생 상태 (Derived State)**
- 기존 상태로부터 계산 가능한 값은 별도 상태로 관리하지 않음
- 필요 시 useMemo로 연산 결과 캐싱

### 3. 부수 효과 (Side Effects)

**useEffect의 역할**
- 데이터 페칭, 구독, DOM 조작 등 부수 효과 처리
- 의존성 배열로 실행 시점 제어
- 클린업 함수로 메모리 누수 방지

**의존성 배열 관리**
- **빈 배열 []**: 마운트 시 1회만 실행
- **의존성 포함**: 의존성 변경 시마다 실행
- **배열 생략**: 매 렌더링마다 실행 (비권장)

**클린업의 중요성**
- 이벤트 리스너 제거
- 타이머 정리
- API 요청 취소
- 구독 해제

### 4. 커스텀 훅 (Custom Hooks)

**커스텀 훅의 목적**
- 로직 재사용 및 추상화
- 비즈니스 로직과 UI 분리
- 테스트 용이성 향상

**설계 원칙**
- use 접두사 사용 (관례)
- 단일 책임 원칙 준수
- 명확한 반환 값 정의

**활용 예시**
- **useWedding**: 청첩장 데이터 페칭 로직 캡슐화
- **useModal**: 모달 열기/닫기 상태 관리
- **useLocalStorage**: localStorage 동기화
- **useIntersectionObserver**: 요소 가시성 감지

### 5. Context API

**Context 사용 시점**
- 여러 단계를 거쳐 전달되는 Props (Prop Drilling)
- 전역적으로 공유되는 데이터 (테마, 언어, 인증 정보)
- 깊은 컴포넌트 트리에서의 상태 공유

**Context 설계 패턴**
- Provider 컴포넌트로 감싸기
- 커스텀 훅으로 Context 접근 추상화
- 에러 처리: Context 외부 사용 시 명확한 에러 메시지

**주의사항**
- Context 값이 변경되면 하위 모든 컴포넌트 리렌더링
- 성능 최적화를 위해 Context 분리 고려
- 단순 prop drilling은 Context 없이도 해결 가능

---

## 최적화 기법

### 1. 폰트 최적화

**폰트 포맷의 진화**
- **EOT → TTF/OTF → WOFF → WOFF2**: 순서대로 용량 감소
- **WOFF2 권장**: 최신 브라우저 지원, 최대 40% 압축률

**FOIT vs FOUT**
- **FOIT (Flash of Invisible Text)**: 폰트 로딩 전 텍스트 숨김
- **FOUT (Flash of Unstyled Text)**: 기본 폰트 표시 후 교체
- **font-display 속성**으로 제어

**font-display 옵션**
- **swap**: 즉시 대체 폰트 표시, 로딩 후 교체 (권장)
- **block**: 최대 3초 대기 후 대체 폰트
- **fallback**: 짧은 대기 후 3초 내 로딩 실패 시 포기
- **optional**: 네트워크 상태 고려, 느리면 포기

**서브셋 폰트**
- 한글 폰트는 11,172자로 용량 큼
- 사용된 글자만 추출하여 용량 90% 이상 절감
- 온라인 도구 또는 Python fonttools 활용

**Preload 적용**
- HTML head에 link rel="preload" 추가
- FOIT/FOUT 시간 단축
- 중요한 폰트만 선택적으로 적용

### 2. 이미지 최적화

**Lighthouse 활용**
- Chrome DevTools의 성능 분석 도구
- LCP, FID, CLS 등 Core Web Vitals 측정
- 이미지 최적화 권장사항 제공

**이미지 압축**
- **Squoosh**: Google의 무료 온라인 압축 도구
- **리사이징**: 실제 표시 크기의 2배까지만 (Retina 대응)
- **품질 조정**: 75-85% 권장, 육안으로 차이 거의 없음

**최신 포맷 활용**
- **WebP**: JPEG 대비 25-35% 작은 용량, 95% 브라우저 지원
- **AVIF**: 차세대 포맷, WebP보다 20% 더 작음
- **picture 태그**: 브라우저 지원에 따라 자동 선택

**Lazy Loading**
- `loading="lazy"` 속성으로 네이티브 지연 로딩
- Intersection Observer로 커스텀 구현
- 화면 밖 이미지는 스크롤 시 로드

**CDN 서비스**
- Cloudinary, imgix 등 이미지 최적화 CDN
- URL 파라미터로 동적 리사이징/압축
- 자동 포맷 변환 및 캐싱

### 3. 동영상 최적화

**포맷 선택**
- **WebM**: VP9 코덱, 작은 용량, Chrome/Firefox 지원
- **MP4**: H.264 코덱, 호환성 최고, 백업용
- 두 포맷 모두 제공하여 브라우저가 선택하도록

**최적화 전략**
- **압축**: FFmpeg 또는 온라인 도구 활용
- **해상도 조정**: 모바일은 720p, 데스크톱은 1080p
- **비트레이트 제한**: 과도한 품질은 체감 차이 적음
- **길이 단축**: 핵심 장면만 사용

**Video 태그 최적화**
- `preload="metadata"`: 메타데이터만 미리 로드
- `poster` 속성: 썸네일 이미지 제공
- `muted` + `autoPlay`: 자동 재생 (모바일 필수)
- `playsInline`: iOS 전체화면 방지

### 4. 렌더링 최적화

**React DevTools Profiler**
- 컴포넌트 렌더링 시간 측정
- 불필요한 리렌더링 발견
- Flamegraph로 병목 지점 시각화

**React.memo**
- Props가 변경되지 않으면 리렌더링 스킵
- 얕은 비교 (Shallow Comparison) 수행
- 무거운 컴포넌트나 순수 컴포넌트에 적용

**언제 memo를 사용할까?**
- Props가 자주 변경되지 않는 컴포넌트
- 렌더링 비용이 높은 컴포넌트
- 리스트의 아이템 컴포넌트

**언제 사용하지 말아야 할까?**
- Props가 매번 변경되는 컴포넌트 (오버헤드만 발생)
- 렌더링이 빠른 단순 컴포넌트
- 성능 문제가 없는 경우 (측정 우선)

**useCallback과 useMemo**
- **useCallback**: 함수 정의를 캐싱, 자식에게 props로 전달 시 유용
- **useMemo**: 계산 결과를 캐싱, 무거운 연산에 활용
- 의존성 배열 관리 중요: 누락 시 stale closure 발생

### 5. 번들 사이즈 최적화

**Code Splitting**
- React.lazy()로 컴포넌트 지연 로딩
- 초기 번들 사이즈 감소
- 필요한 시점에 동적으로 import

**Tree Shaking**
- ES6 모듈 사용 (import/export)
- 사용하지 않는 코드 자동 제거
- lodash → lodash-es 또는 개별 import

**번들 분석**
- webpack-bundle-analyzer로 시각화
- 큰 패키지 식별 및 대체 방안 모색
- 중복 패키지 제거

---

## 고급 패턴

### 1. 선언적 프로그래밍

**명령형 vs 선언적**
- **명령형**: "어떻게(How)" 구현할지 상세히 기술
- **선언적**: "무엇을(What)" 원하는지만 표현

**선언적 코드의 장점**
- 가독성 향상: 의도가 명확히 드러남
- 유지보수 용이: 구현 세부사항 캡슐화
- 테스트 간편: 추상화된 인터페이스만 테스트

**Suspense 활용**
- React 18+의 선언적 로딩 처리
- 컴포넌트가 준비될 때까지 fallback 표시
- Promise를 throw하여 Suspense가 catch

**React Query**
- 서버 상태 관리 라이브러리
- 캐싱, 재시도, 백그라운드 업데이트 자동 처리
- Suspense 모드 지원으로 더욱 선언적

### 2. ErrorBoundary

**에러 처리의 중요성**
- **안정성**: 부분 장애가 전체 앱 크래시로 이어지지 않음
- **사용자 경험**: 유의미한 에러 메시지 제공
- **디버깅**: 에러 로그 수집 및 분석

**ErrorBoundary 동작 원리**
- 클래스 컴포넌트의 생명주기 메서드 활용
- getDerivedStateFromError: 에러 발생 시 상태 업데이트
- componentDidCatch: 에러 로깅 및 리포팅

**계층적 ErrorBoundary**
- 전역 ErrorBoundary: 전체 앱 보호
- 지역 ErrorBoundary: 특정 섹션만 격리
- 에러 발생 시 일부만 fallback, 나머지는 정상 작동

**react-error-boundary 라이브러리**
- 함수형 컴포넌트처럼 사용 가능
- resetErrorBoundary: 에러 상태 리셋
- FallbackComponent: 커스텀 에러 UI

### 3. 컴포넌트 합성 패턴

**Compound Component Pattern**
- 여러 컴포넌트가 협력하여 하나의 기능 구현
- Context로 내부 상태 공유
- 유연한 구조, 높은 재사용성

**장점**
- 명시적 API: 사용법이 직관적
- 유연성: 순서 변경, 조합 자유로움
- 캡슐화: 내부 구현 숨김

**활용 사례**
- Accordion: Item, Header, Panel
- Tabs: TabList, Tab, TabPanel
- Modal: Header, Body, Footer

### 4. Custom Hooks 패턴

**추상화의 원칙**
- 복잡성 숨기고 명확한 인터페이스 제공
- 구현 변경 시 사용처 코드는 불변

**유용한 Custom Hooks**
- **useLocalStorage**: localStorage 동기화
- **useDebounce**: 입력 디바운싱
- **useIntersectionObserver**: 요소 가시성 감지
- **useMediaQuery**: 반응형 미디어 쿼리

**설계 팁**
- 명확한 이름과 반환 값
- 에러 처리 포함
- 의존성 최소화

---

## 배포 및 모니터링

### 배포 플랫폼

**Netlify**
- 무료 호스팅, 자동 HTTPS
- Git 연동으로 자동 배포
- 리다이렉트 설정 간편

**Vercel**
- Next.js 최적화
- Edge Network로 빠른 속도
- 프리뷰 배포 지원

**GitHub Pages**
- GitHub 저장소와 통합
- 무료, 간단한 설정
- gh-pages 패키지 활용

### 환경 변수 관리

**프론트엔드 환경 변수**
- REACT_APP_ 접두사 필수
- .env.local은 git에 커밋하지 않음
- 배포 플랫폼에서 별도 설정

**보안 주의사항**
- API 키 등 민감 정보는 서버에서 관리
- 프론트엔드 환경 변수는 브라우저에 노출됨

### 성능 모니터링

**Google Analytics**
- 페이지뷰, 이벤트 추적
- 사용자 행동 분석
- Web Vitals 측정

**Sentry**
- 에러 추적 및 리포팅
- 소스맵으로 정확한 위치 파악
- 알림 및 이슈 관리

**Web Vitals**
- LCP, FID, CLS 등 핵심 지표
- 실제 사용자 경험 측정
- 성능 개선 방향 제시

---

## 학습 체크리스트

### 환경 설정
- [ ] Yarn Berry PnP 설정
- [ ] TypeScript 설정
- [ ] ESLint + Prettier 설정
- [ ] 경로 별칭 설정
- [ ] SCSS 설정

### 기능 구현
- [ ] JSON Server로 Mock API
- [ ] 데이터 페칭 (useQuery)
- [ ] 동영상 컴포넌트
- [ ] 이미지 갤러리 (Swiper)
- [ ] 캘린더 (react-day-picker)
- [ ] 지도 (Kakao Map API)
- [ ] 모달 (Context API)
- [ ] 공유하기 (Kakao SDK)

### 최적화
- [ ] 폰트 최적화 (WOFF2, Subset, Preload)
- [ ] 이미지 최적화 (WebP, Lazy Loading)
- [ ] 동영상 최적화 (압축, WebM)
- [ ] React.memo 적용
- [ ] useCallback/useMemo 활용
- [ ] Code Splitting

### UX 개선
- [ ] Suspense로 로딩 처리
- [ ] ErrorBoundary로 에러 처리
- [ ] 반응형 디자인
- [ ] 애니메이션 (Intersection Observer)
- [ ] 접근성 검증

### 배포
- [ ] 환경 변수 설정
- [ ] 프로덕션 빌드
- [ ] 배포 플랫폼 선택
- [ ] 성능 모니터링 설정

---

## 핵심 원칙 요약

### React 개발
1. **컴포넌트는 작고 재사용 가능하게**
2. **비즈니스 로직과 UI 분리**
3. **상태는 필요한 곳에 가깝게 배치**
4. **부수 효과는 useEffect로 명확히 관리**
5. **타입스크립트로 안전성 확보**

### 성능 최적화
1. **측정 먼저, 최적화는 그 다음**
2. **사용자가 체감하는 지표에 집중**
3. **점진적으로 개선**
4. **과도한 최적화는 오히려 독**
5. **문서화된 패턴 활용**

### 코드 품질
1. **읽기 쉬운 코드가 좋은 코드**
2. **일관된 스타일 유지**
3. **의미 있는 이름 사용**
4. **주석보다는 명확한 코드**
5. **테스트 가능한 구조**

---

## 다음 학습 방향

**프로젝트 2: 카드사 사이트**
- 번들 사이즈 최적화 심화
- 복잡한 폼 처리 (React Hook Form)
- 점진적 기능 향상

**프로젝트 3: 여행 커머스**
- SSR/SSG 개념
- 대용량 리스트 (Virtual Scrolling)
- SEO 최적화

**프로젝트 4: 자산 관리 (Next.js)**
- Next.js 프레임워크
- 서버 컴포넌트
- 고급 라우팅 및 미들웨어

---

## 유용한 리소스

**공식 문서**
- React: https://react.dev/
- TypeScript: https://typescriptlang.org/
- Yarn Berry: https://yarnpkg.com/

**최적화 도구**
- Lighthouse (Chrome DevTools)
- React DevTools
- Squoosh (이미지 압축)

**학습 자료**
- Web.dev (Google)
- MDN Web Docs
- React Patterns

**커뮤니티**
- React 공식 Discord
- Stack Overflow
- GitHub Discussions

---

## 프로젝트 실행

```bash
# 의존성 설치
yarn install

# JSON Server 실행
yarn server

# 개발 서버 실행
yarn start

# 프로덕션 빌드
yarn build

# 번들 분석
yarn analyze
```

**행운을 빕니다! 🚀**