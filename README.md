# 프론트엔드 최적화 완전 정복 - Wedding 프로젝트 학습 가이드

## 📚 목차

1. [프로젝트 개요](#프로젝트-개요)
2. [환경 설정](#환경-설정)
3. [프로젝트 구조 및 구현](#프로젝트-구조-및-구현)
4. [최적화 기법](#최적화-기법)
5. [고급 React 패턴](#고급-react-패턴)
6. [학습 정리](#학습-정리)

---

## 프로젝트 개요

### 🎯 학습 목표

이 프로젝트는 **나만의 청첩장 만들기**를 통해 React의 핵심 개념과 웹 최적화 기법을 실무 수준으로 학습하는 것을 목표로 합니다.

### 📌 주요 학습 내용

- **React 기초부터 고급 활용법**
- **정적 리소스 최적화** (이미지, 동영상, 폰트)
- **불필요한 렌더링 최소화**
- **UX 개선 기법** (에러 핸들링, 로딩 처리)
- **실무 코딩 패턴** (선언적 코드, 추상화)

### 🏆 완성 후 얻을 수 있는 것

1. 실무에서 React를 효율적으로 사용하는 방법
2. 성능을 고려한 웹사이트 설계 능력
3. 유저 중심의 경험을 제공하는 방법
4. 포트폴리오에 활용 가능한 완성도 높은 프로젝트

---

## 환경 설정

### 1. 기술 스택 선정 이유

#### **Create React App + TypeScript**
- **CRA**: React 프로젝트를 빠르게 시작할 수 있는 공식 보일러플레이트
- **TypeScript**: 타입 안정성을 제공하여 런타임 에러를 사전에 방지

#### **Yarn Berry (PnP 모드)**

**왜 NPM을 사용하지 않을까?**

전통적인 NPM의 문제점:
1. **무겁고 복잡한 node_modules**: 수천 개의 파일로 인한 디스크 공간 낭비
2. **비효율적인 의존성 검색**: 깊은 폴더 구조를 탐색해야 함
3. **중복 설치**: 같은 패키지의 다른 버전이 여러 번 설치됨
4. **유령 의존성(Phantom Dependencies)**: package.json에 명시되지 않은 패키지를 사용할 수 있는 문제

**Yarn Berry의 Plug'n'Play (PnP) 장점:**
```
전통적인 방식:
node_modules/
  ├── package-a/
  ├── package-b/
  └── package-c/  (용량: 수백 MB)

PnP 방식:
.yarn/
  ├── cache/  (압축된 zip 파일들)
  └── .pnp.cjs  (의존성 맵)
```

- ✅ **효율적인 의존성 검색**: 의존성 맵을 통한 즉각적인 위치 파악
- ✅ **엄격한 의존성 관리**: 명시되지 않은 패키지 사용 불가
- ✅ **CI 시간 단축**: 압축된 캐시로 설치 시간 대폭 감소
- ✅ **디스크 공간 절약**: Zip 파일로 압축되어 저장

#### **SCSS (Sass)**
CSS의 확장 언어로 다음 기능을 제공:
- **변수**: 색상, 크기 등을 변수로 관리
- **중첩(Nesting)**: 계층 구조를 직관적으로 표현
- **믹스인(Mixins)**: 재사용 가능한 스타일 블록
- **상속**: 스타일 상속으로 코드 재사용성 향상

#### **ESLint + Prettier**
- **ESLint**: 코드 품질과 패턴 검사
- **Prettier**: 일관된 코드 포맷팅
- 팀 프로젝트에서 코드 스타일 통일

---

### 2. 프로젝트 생성 및 설정 (상세 가이드)

#### **Step 1: Yarn 설치 및 프로젝트 생성**

```bash
# 1. Yarn 전역 설치
npm install -g yarn

# 2. Create React App으로 TypeScript 프로젝트 생성
yarn create react-app part1_wedding --template typescript

# 3. 프로젝트 폴더로 이동
cd part1_wedding
```

#### **Step 2: Yarn Berry 설정**

```bash
# 1. Yarn Berry로 업그레이드
yarn set version berry

# 2. .yarnrc.yml 파일 생성 및 설정
# 파일 내용:
nodeLinker: pnp

# 3. 의존성 재설치
yarn install

# 4. VSCode와 연동 (ZipFS 플러그인)
yarn dlx @yarnpkg/sdks vscode
```

**중요**: VSCode에서 TypeScript 버전 선택
1. `.vscode/settings.json` 파일 생성
2. `Ctrl+Shift+P` → "TypeScript: Select TypeScript Version"
3. "Use Workspace Version" 선택

#### **Step 3: Git 설정**

`.gitignore`에 다음 내용 추가:
```gitignore
# Yarn Berry
.yarn/*
!.yarn/cache
!.yarn/patches
!.yarn/plugins
!.yarn/releases
!.yarn/sdks
!.yarn/versions

# 기타
.pnp.*
```

**왜 이렇게 설정할까?**
- `.yarn/cache`: 의존성 캐시를 공유하여 팀원의 설치 시간 단축
- `.pnp.*`: PnP 맵 파일은 자동 생성되므로 제외

#### **Step 4: Jest 타입 에러 수정**

```bash
# 기존 패키지 제거
yarn remove @testing-library/jest-dom

# 타입 정의와 함께 재설치
yarn add -D @types/testing-library__jest-dom @testing-library/jest-dom
```

---

### 3. 코드 품질 도구 설정

#### **ESLint + Prettier 설치**

```bash
yarn add -D eslint prettier eslint-plugin-prettier eslint-config-prettier eslint-plugin-react eslint-config-react-app
```

#### **ESLint 설정 파일 (`.eslintrc.json`)**

```json
{
  "extends": [
    "react-app",
    "react-app/jest",
    "plugin:prettier/recommended"
  ],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error"
  }
}
```

**설정 해석:**
- `react-app`: CRA의 기본 ESLint 규칙
- `plugin:prettier/recommended`: Prettier와 충돌하는 규칙 비활성화
- `prettier/prettier: error`: Prettier 규칙 위반 시 에러로 표시

#### **Prettier 설정 파일 (`.prettierrc.json`)**

```json
{
  "useTabs": false,
  "printWidth": 80,
  "tabWidth": 2,
  "singleQuote": true,
  "trailingComma": "all",
  "endOfLine": "lf",
  "semi": false,
  "arrowParens": "always"
}
```

**주요 설정 설명:**
- `printWidth: 80`: 한 줄 최대 80자
- `singleQuote: true`: 작은따옴표 사용
- `trailingComma: "all"`: 후행 쉼표 추가 (Git diff 최소화)
- `semi: false`: 세미콜론 생략

#### **VSCode 연동**

```bash
yarn dlx @yarnpkg/sdks vscode
```

**VSCode Extensions 설치:**
- ESLint
- Prettier - Code formatter

**VSCode 설정 (`.vscode/settings.json`):**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

---

### 4. 경로 별칭(Alias) 설정

긴 상대 경로를 피하기 위한 설정:

**Before:**
```typescript
import App from "../../../../../components/App"
```

**After:**
```typescript
import App from "@/components/App"
```

#### **설치**

```bash
yarn add -D @craco/craco craco-alias
```

#### **tsconfig.paths.json 생성**

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"],
      "@styles/*": ["src/styles/*"]
    }
  }
}
```

#### **craco.config.js 생성**

```javascript
const CracoAlias = require('craco-alias')

module.exports = {
  plugins: [
    {
      plugin: CracoAlias,
      options: {
        source: 'tsconfig',
        baseUrl: '.',
        tsConfigPath: './tsconfig.paths.json',
      },
    },
  ],
}
```

#### **tsconfig.json 수정**

```json
{
  "extends": "./tsconfig.paths.json",
  "compilerOptions": {
    // 기존 설정...
  }
}
```

#### **package.json 스크립트 수정**

```json
{
  "scripts": {
    "start": "craco start",
    "build": "craco build",
    "test": "craco test"
  }
}
```

---

### 5. SCSS 설정

```bash
yarn add classnames sass
```

**classnames 라이브러리란?**
조건부 클래스명을 깔끔하게 작성할 수 있게 도와주는 유틸리티

```typescript
import classNames from 'classnames'

// Before
<div className={`button ${isActive ? 'active' : ''} ${isDisabled ? 'disabled' : ''}`}>

// After
<div className={classNames('button', { active: isActive, disabled: isDisabled })}>
```

**SCSS 파일 예시 (`Button.module.scss`):**

```scss
$primary-color: #4a90e2;

.button {
  padding: 12px 24px;
  background-color: $primary-color;
  
  &:hover {
    background-color: darken($primary-color, 10%);
  }
  
  &.disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
}
```

---

## 프로젝트 구조 및 구현

### 1. JSON Server 설정 (Mock API)

#### **REST API 기본 개념**

REST(Representational State Transfer)는 웹의 HTTP 프로토콜을 활용한 아키텍처 스타일입니다.

**HTTP 메서드와 CRUD 매핑:**

| HTTP 메서드 | CRUD | 예시 | 설명 |
|------------|------|-----|-----|
| GET | Read | `GET /wedding` | 모든 청첩장 조회 |
| GET | Read | `GET /wedding/1` | 특정 청첩장 조회 |
| POST | Create | `POST /wedding` | 새 청첩장 생성 |
| PUT/PATCH | Update | `PUT /wedding/1` | 청첩장 수정 |
| DELETE | Delete | `DELETE /wedding/1` | 청첩장 삭제 |

#### **JSON Server 설치 및 설정**

```bash
# JSON Server 설치
npm install -g json-server

# 또는 프로젝트 로컬에 설치
yarn add -D json-server
```

#### **db.json 파일 생성**

프로젝트 루트에 `db.json` 파일 생성:

```json
{
  "wedding": {
    "id": 1,
    "date": "2024-12-25T14:00:00",
    "location": {
      "name": "그랜드 하얏트 서울",
      "address": "서울특별시 용산구 이태원로 322",
      "lat": 37.5279,
      "lng": 127.0027,
      "waytocome": {
        "metro": ["지하철 6호선 한강진역 2번 출구"],
        "bus": ["110A, 140, 400번"]
      }
    },
    "groom": {
      "name": "김철수",
      "phoneNumber": "010-1234-5678",
      "account": {
        "bank": "카카오뱅크",
        "accountNumber": "3333-12-1234567",
        "kakaopayLink": "https://qr.kakaopay.com/Ej8HNpNJZ"
      },
      "parents": {
        "father": "김아버지",
        "mother": "김어머니"
      }
    },
    "bride": {
      "name": "이영희",
      "phoneNumber": "010-9876-5432",
      "account": {
        "bank": "국민은행",
        "accountNumber": "123-45-67890",
        "kakaopayLink": "https://qr.kakaopay.com/example"
      },
      "parents": {
        "father": "이아버지",
        "mother": "이어머니"
      }
    },
    "message": {
      "intro": "평생 함께할 반쪽을 만났습니다.",
      "invitation": "저희 두 사람이 사랑과 믿음으로 하나가 되는 날, 오셔서 축복해 주시면 감사하겠습니다."
    },
    "galleryImages": [
      "https://picsum.photos/id/1/400/600",
      "https://picsum.photos/id/10/400/600",
      "https://picsum.photos/id/100/400/600"
    ],
    "attendCount": 0
  }
}
```

#### **JSON Server 실행**

```bash
# 기본 실행 (포트 3000)
json-server --watch db.json

# 포트 변경
json-server --watch db.json --port 8888

# package.json에 스크립트 추가
{
  "scripts": {
    "server": "json-server --watch db.json --port 8888"
  }
}
```

#### **API 테스트**

브라우저 또는 Postman에서:
```
http://localhost:8888/wedding
```

**JSON Server의 강력한 기능:**
```bash
# 필터링
GET /wedding?date=2024-12-25

# 정렬
GET /wedding?_sort=date&_order=desc

# 페이지네이션
GET /wedding?_page=1&_limit=10

# 전체 텍스트 검색
GET /wedding?q=서울
```

---

### 2. 청첩장 컴포넌트 구현

#### **프로젝트 폴더 구조**

```
src/
├── components/
│   ├── sections/
│   │   ├── Heading.tsx          # 인트로 섹션
│   │   ├── Video.tsx            # 동영상 섹션
│   │   ├── ImageGallery.tsx     # 갤러리 섹션
│   │   ├── Invitation.tsx       # 초대장 본문
│   │   ├── Calendar.tsx         # 날짜 캘린더
│   │   ├── Map.tsx              # 지도 및 오시는 길
│   │   ├── Contact.tsx          # 연락처
│   │   └── Share.tsx            # 공유하기
│   ├── shared/
│   │   ├── ErrorBoundary.tsx
│   │   ├── FullScreenMessage.tsx
│   │   └── Modal.tsx
│   └── ...
├── hooks/
│   ├── useWedding.ts
│   └── useModal.ts
├── contexts/
│   └── ModalContext.tsx
├── styles/
│   ├── global.scss
│   └── variables.scss
└── App.tsx
```

---

### 3. 데이터 페칭 구현

#### **기본 Fetch 방식**

```typescript
// App.tsx
import { useState, useEffect } from 'react'
import type { Wedding } from '@/types'

function App() {
  const [wedding, setWedding] = useState<Wedding | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    const fetchWedding = async () => {
      try {
        setLoading(true)
        const response = await fetch('http://localhost:8888/wedding')
        
        if (!response.ok) {
          throw new Error('Failed to fetch wedding data')
        }
        
        const data = await response.json()
        setWedding(data)
      } catch (err) {
        setError(err as Error)
      } finally {
        setLoading(false)
      }
    }

    fetchWedding()
  }, [])

  if (loading) {
    return <FullScreenMessage type="loading" />
  }

  if (error) {
    return <FullScreenMessage type="error" />
  }

  if (!wedding) {
    return null
  }

  return (
    <div className="app">
      <Heading date={wedding.date} />
      <Video />
      {/* ... 다른 컴포넌트들 */}
    </div>
  )
}
```

#### **커스텀 훅으로 분리**

비즈니스 로직과 UI를 분리하여 재사용성과 테스트 용이성 향상:

```typescript
// hooks/useWedding.ts
import { useState, useEffect } from 'react'
import type { Wedding } from '@/types'

interface UseWeddingResult {
  wedding: Wedding | null
  loading: boolean
  error: Error | null
}

export function useWedding(): UseWeddingResult {
  const [wedding, setWedding] = useState<Wedding | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    let isMounted = true // cleanup을 위한 플래그

    const fetchWedding = async () => {
      try {
        const response = await fetch('http://localhost:8888/wedding')
        
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const data = await response.json()
        
        if (isMounted) {
          setWedding(data)
        }
      } catch (err) {
        if (isMounted) {
          setError(err as Error)
        }
      } finally {
        if (isMounted) {
          setLoading(false)
        }
      }
    }

    fetchWedding()

    return () => {
      isMounted = false // 컴포넌트 언마운트 시 상태 업데이트 방지
    }
  }, [])

  return { wedding, loading, error }
}
```

**사용법:**

```typescript
// App.tsx
import { useWedding } from '@/hooks/useWedding'

function App() {
  const { wedding, loading, error } = useWedding()

  if (loading) return <FullScreenMessage type="loading" />
  if (error) return <FullScreenMessage type="error" />
  if (!wedding) return null

  return <div>{/* 컴포넌트들 */}</div>
}
```

---

### 4. 주요 컴포넌트 구현

#### **① 인트로 동영상 (Video Component)**

**비디오 포맷 이해:**

| 포맷 | 특징 | 브라우저 지원 | 권장 사용 |
|-----|------|-------------|---------|
| MP4 | 범용성 높음, 파일 크기 중간 | 모든 브라우저 | ✅ 기본 선택 |
| WebM | 고효율 압축, 작은 파일 크기 | Chrome, Firefox, Edge | ✅ 최적화 시 |
| OGG | 오픈소스, 파일 크기 큼 | Firefox, Chrome | ❌ 잘 안 씀 |

```typescript
// components/sections/Video.tsx
import { useState } from 'react'
import styles from './Video.module.scss'

interface VideoProps {
  poster?: string // 썸네일 이미지
  autoPlay?: boolean
  muted?: boolean
}

function Video({ 
  poster = '/images/video-poster.jpg',
  autoPlay = false,
  muted = true 
}: VideoProps) {
  const [isPlaying, setIsPlaying] = useState(false)

  return (
    <section className={styles.container}>
      <video
        className={styles.video}
        poster={poster}
        controls
        autoPlay={autoPlay}
        muted={muted}
        playsInline // iOS에서 전체화면 방지
        onPlay={() => setIsPlaying(true)}
        onPause={() => setIsPlaying(false)}
      >
        {/* 여러 포맷 제공으로 브라우저 호환성 확보 */}
        <source src="/videos/intro.webm" type="video/webm" />
        <source src="/videos/intro.mp4" type="video/mp4" />
        Your browser does not support the video tag.
      </video>
    </section>
  )
}

export default Video
```

**Video.module.scss:**

```scss
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
}

.video {
  width: 100%;
  height: auto;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  
  &:focus {
    outline: none;
  }
}
```

**Video 태그 주요 속성:**

- `poster`: 로딩 중 또는 재생 전 표시할 이미지
- `controls`: 재생 컨트롤 표시
- `autoPlay`: 자동 재생 (단, muted와 함께 사용해야 대부분 브라우저에서 동작)
- `muted`: 음소거
- `playsInline`: iOS에서 인라인 재생 (전체화면 방지)
- `loop`: 반복 재생

---

#### **② 이미지 갤러리 (ImageGallery Component)**

**Swiper 라이브러리 사용:**

```bash
yarn add swiper
```

```typescript
// components/sections/ImageGallery.tsx
import { useState } from 'react'
import { Swiper, SwiperSlide } from 'swiper/react'
import { Navigation, Pagination, Autoplay } from 'swiper/modules'
import classNames from 'classnames'

// Swiper 스타일 import
import 'swiper/css'
import 'swiper/css/navigation'
import 'swiper/css/pagination'
import styles from './ImageGallery.module.scss'

interface ImageGalleryProps {
  images: string[]
}

function ImageGallery({ images }: ImageGalleryProps) {
  const [selectedIndex, setSelectedIndex] = useState<number | null>(null)

  return (
    <section className={styles.container}>
      <h2 className={styles.title}>Gallery</h2>
      
      {/* 그리드 레이아웃 */}
      <div className={styles.grid}>
        {images.map((image, index) => (
          <div 
            key={index}
            className={styles.gridItem}
            onClick={() => setSelectedIndex(index)}
          >
            <img src={image} alt={`Gallery ${index + 1}`} />
          </div>
        ))}
      </div>

      {/* 전체화면 뷰어 */}
      {selectedIndex !== null && (
        <div className={styles.fullscreenViewer}>
          <button 
            className={styles.closeButton}
            onClick={() => setSelectedIndex(null)}
          >
            ✕
          </button>
          
          <Swiper
            modules={[Navigation, Pagination, Autoplay]}
            initialSlide={selectedIndex}
            navigation
            pagination={{ clickable: true }}
            loop
            className={styles.swiper}
          >
            {images.map((image, index) => (
              <SwiperSlide key={index}>
                <img src={image} alt={`Gallery ${index + 1}`} />
              </SwiperSlide>
            ))}
          </Swiper>
        </div>
      )}
    </section>
  )
}

export default ImageGallery
```

**ImageGallery.module.scss:**

```scss
.container {
  padding: 60px 20px;
}

.title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 40px;
}

// CSS Grid 레이아웃
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.gridItem {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  cursor: pointer;
  aspect-ratio: 3 / 4;
  
  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
  }
  
  &:hover img {
    transform: scale(1.05);
  }
}

// 전체화면 뷰어
.fullscreenViewer {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.95);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
}

.closeButton {
  position: absolute;
  top: 20px;
  right: 20px;
  z-index: 10000;
  background: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  font-size: 20px;
  cursor: pointer;
  
  &:hover {
    background: #f0f0f0;
  }
}

.swiper {
  width: 100%;
  height: 100%;
  
  img {
    max-width: 90%;
    max-height: 90%;
    object-fit: contain;
  }
}
```

---

#### **③ 캘린더 (Calendar Component)**

```bash
yarn add react-day-picker date-fns
```

```typescript
// components/sections/Calendar.tsx
import { DayPicker } from 'react-day-picker'
import { format, getDay } from 'date-fns'
import { ko } from 'date-fns/locale'
import 'react-day-picker/dist/style.css'
import styles from './Calendar.module.scss'

interface CalendarProps {
  date: string // ISO 8601 형식
}

function Calendar({ date }: CalendarProps) {
  const weddingDate = new Date(date)
  
  const dayOfWeek = ['일', '월', '화', '수', '목', '금', '토']
  const dayIndex = getDay(weddingDate)

  return (
    <section className={styles.container}>
      <div className={styles.header}>
        <h2>{format(weddingDate, 'yyyy년 M월 d일', { locale: ko })}</h2>
        <p className={styles.day}>{dayOfWeek[dayIndex]}요일 오후 2시</p>
      </div>

      <DayPicker
        mode="single"
        selected={weddingDate}
        locale={ko}
        month={weddingDate}
        formatters={{
          formatCaption: (date) => format(date, 'yyyy년 M월', { locale: ko })
        }}
        modifiersStyles={{
          selected: {
            backgroundColor: '#ff6b9d',
            color: 'white',
            fontWeight: 'bold'
          }
        }}
      />
      
      <div className={styles.dday}>
        <p>결혼식까지 D-{calculateDday(weddingDate)}</p>
      </div>
    </section>
  )
}

function calculateDday(targetDate: Date): number {
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  targetDate.setHours(0, 0, 0, 0)
  
  const diffTime = targetDate.getTime() - today.getTime()
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))
  
  return diffDays
}

export default Calendar
```

**Calendar.module.scss:**

```scss
.container {
  padding: 60px 20px;
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

.header {
  margin-bottom: 40px;
  
  h2 {
    font-size: 1.8rem;
    margin-bottom: 8px;
  }
  
  .day {
    font-size: 1.2rem;
    color: #666;
  }
}

.dday {
  margin-top: 30px;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  color: white;
  
  p {
    font-size: 1.5rem;
    font-weight: bold;
    margin: 0;
  }
}

// DayPicker 커스터마이징
:global(.rdp) {
  --rdp-cell-size: 45px;
  
  :global(.rdp-day_selected) {
    background-color: #ff6b9d !important;
  }
}
```

---

#### **④ 지도 (Map Component)**

**Kakao Map API 사용:**

```typescript
// components/sections/Map.tsx
import { useEffect, useRef } from 'react'
import styles from './Map.module.scss'

interface Location {
  name: string
  address: string
  lat: number
  lng: number
  waytocome: {
    metro: string[]
    bus: string[]
  }
}

interface MapProps {
  location: Location
}

// Kakao Map 타입 선언
declare global {
  interface Window {
    kakao: any
  }
}

function Map({ location }: MapProps) {
  const mapContainer = useRef<HTMLDivElement>(null)

  useEffect(() => {
    // Kakao Map 스크립트 로드
    const script = document.createElement('script')
    script.src = `//dapi.kakao.com/v2/maps/sdk.js?appkey=YOUR_APP_KEY&autoload=false`
    script.async = true
    document.head.appendChild(script)

    script.onload = () => {
      window.kakao.maps.load(() => {
        if (!mapContainer.current) return

        const options = {
          center: new window.kakao.maps.LatLng(location.lat, location.lng),
          level: 3, // 확대 레벨
        }

        const map = new window.kakao.maps.Map(mapContainer.current, options)

        // 마커 추가
        const markerPosition = new window.kakao.maps.LatLng(
          location.lat,
          location.lng
        )
        const marker = new window.kakao.maps.Marker({
          position: markerPosition,
        })
        marker.setMap(map)

        // 인포윈도우 추가
        const infowindow = new window.kakao.maps.InfoWindow({
          content: `<div style="padding:10px;">${location.name}</div>`,
        })
        infowindow.open(map, marker)
      })
    }

    return () => {
      document.head.removeChild(script)
    }
  }, [location])

  // 지도 앱으로 열기
  const handleOpenMap = () => {
    const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent)
    
    if (isMobile) {
      // 모바일: Kakao Map 앱 또는 네이버 지도 앱
      window.location.href = `kakaomap://look?p=${location.lat},${location.lng}`
    } else {
      // 데스크톱: 새 창으로 열기
      window.open(
        `https://map.kakao.com/link/map/${location.name},${location.lat},${location.lng}`,
        '_blank'
      )
    }
  }

  // 길찾기
  const handleFindWay = () => {
    window.open(
      `https://map.kakao.com/link/to/${location.name},${location.lat},${location.lng}`,
      '_blank'
    )
  }

  return (
    <section className={styles.container}>
      <h2 className={styles.title}>오시는 길</h2>
      
      <div className={styles.locationInfo}>
        <h3>{location.name}</h3>
        <p>{location.address}</p>
      </div>

      <div ref={mapContainer} className={styles.map} />

      <div className={styles.buttons}>
        <button onClick={handleOpenMap} className={styles.button}>
          지도 앱으로 보기
        </button>
        <button onClick={handleFindWay} className={styles.button}>
          길찾기
        </button>
      </div>

      <div className={styles.waytocome}>
        <div className={styles.section}>
          <h4>🚇 지하철</h4>
          <ul>
            {location.waytocome.metro.map((line, index) => (
              <li key={index}>{line}</li>
            ))}
          </ul>
        </div>

        <div className={styles.section}>
          <h4>🚌 버스</h4>
          <p>{location.waytocome.bus.join(', ')}</p>
        </div>
      </div>
    </section>
  )
}

export default Map
```

**Map.module.scss:**

```scss
.container {
  padding: 60px 20px;
  max-width: 800px;
  margin: 0 auto;
}

.title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 30px;
}

.locationInfo {
  text-align: center;
  margin-bottom: 20px;
  
  h3 {
    font-size: 1.5rem;
    margin-bottom: 8px;
  }
  
  p {
    color: #666;
    font-size: 0.95rem;
  }
}

.map {
  width: 100%;
  height: 400px;
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 20px;
}

.buttons {
  display: flex;
  gap: 12px;
  margin-bottom: 40px;
}

.button {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 8px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s;
  
  &:hover {
    transform: translateY(-2px);
  }
  
  &:active {
    transform: translateY(0);
  }
}

.waytocome {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 30px;
}

.section {
  margin-bottom: 20px;
  
  &:last-child {
    margin-bottom: 0;
  }
  
  h4 {
    font-size: 1.2rem;
    margin-bottom: 12px;
  }
  
  ul {
    list-style: none;
    padding: 0;
    margin: 0;
    
    li {
      padding: 8px 0;
      color: #555;
    }
  }
  
  p {
    color: #555;
    line-height: 1.6;
  }
}
```

---

#### **⑤ 연락처 및 계좌정보 (Contact Component)**

```bash
yarn add react-copy-to-clipboard
```

```typescript
// components/sections/Contact.tsx
import { useState } from 'react'
import { CopyToClipboard } from 'react-copy-to-clipboard'
import classNames from 'classnames'
import styles from './Contact.module.scss'

interface Person {
  name: string
  phoneNumber: string
  account: {
    bank: string
    accountNumber: string
    kakaopayLink?: string
  }
  parents: {
    father: string
    mother: string
  }
}

interface ContactProps {
  groom: Person
  bride: Person
}

function Contact({ groom, bride }: ContactProps) {
  const [openAccordion, setOpenAccordion] = useState<string | null>(null)
  const [copiedAccount, setCopiedAccount] = useState<string | null>(null)

  const toggleAccordion = (id: string) => {
    setOpenAccordion(openAccordion === id ? null : id)
  }

  const handleCopy = (account: string) => {
    setCopiedAccount(account)
    setTimeout(() => setCopiedAccount(null), 2000)
  }

  const handleCall = (phoneNumber: string) => {
    window.location.href = `tel:${phoneNumber}`
  }

  const renderPersonContact = (person: Person, role: '신랑' | '신부') => {
    const accordionId = role === '신랑' ? 'groom' : 'bride'
    const isOpen = openAccordion === accordionId

    return (
      <div className={styles.personSection}>
        <div className={styles.header}>
          <h3>{role} {person.name}</h3>
          <button
            onClick={() => handleCall(person.phoneNumber)}
            className={styles.callButton}
          >
            📞 전화하기
          </button>
        </div>

        {/* 부모님 연락처 */}
        <div className={styles.parents}>
          <p>
            {person.parents.father} · {person.parents.mother}의 아들
          </p>
        </div>

        {/* 계좌 아코디언 */}
        <div className={styles.accordion}>
          <button
            className={classNames(styles.accordionHeader, {
              [styles.open]: isOpen,
            })}
            onClick={() => toggleAccordion(accordionId)}
          >
            <span>💰 계좌번호 보기</span>
            <span className={styles.arrow}>{isOpen ? '▲' : '▼'}</span>
          </button>

          {isOpen && (
            <div className={styles.accordionContent}>
              <div className={styles.accountInfo}>
                <p className={styles.bank}>{person.account.bank}</p>
                <p className={styles.accountNumber}>
                  {person.account.accountNumber}
                </p>
                <p className={styles.accountName}>{person.name}</p>
              </div>

              <div className={styles.actions}>
                <CopyToClipboard
                  text={person.account.accountNumber}
                  onCopy={() => handleCopy(accordionId)}
                >
                  <button className={styles.copyButton}>
                    {copiedAccount === accordionId
                      ? '✓ 복사됨'
                      : '📋 계좌번호 복사'}
                  </button>
                </CopyToClipboard>

                {person.account.kakaopayLink && (
                  <button
                    className={styles.kakaopayButton}
                    onClick={() =>
                      window.open(person.account.kakaopayLink, '_blank')
                    }
                  >
                    💛 카카오페이 송금
                  </button>
                )}
              </div>
            </div>
          )}
        </div>
      </div>
    )
  }

  return (
    <section className={styles.container}>
      <h2 className={styles.title}>마음 전하실 곳</h2>
      <p className={styles.subtitle}>
        참석이 어려우신 분들을 위해 계좌번호를 기재하였습니다.
      </p>

      {renderPersonContact(groom, '신랑')}
      {renderPersonContact(bride, '신부')}
    </section>
  )
}

export default Contact
```

**Contact.module.scss:**

```scss
.container {
  padding: 60px 20px;
  max-width: 600px;
  margin: 0 auto;
}

.title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 12px;
}

.subtitle {
  text-align: center;
  color: #666;
  margin-bottom: 40px;
  line-height: 1.6;
}

.personSection {
  margin-bottom: 40px;
  padding: 24px;
  background: #f8f9fa;
  border-radius: 12px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  
  h3 {
    font-size: 1.5rem;
    margin: 0;
  }
}

.callButton {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background: #4caf50;
  color: white;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background 0.2s;
  
  &:hover {
    background: #45a049;
  }
}

.parents {
  margin-bottom: 20px;
  
  p {
    color: #666;
    font-size: 0.95rem;
  }
}

// 아코디언
.accordion {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  background: white;
}

.accordionHeader {
  width: 100%;
  padding: 16px;
  border: none;
  background: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: background 0.2s;
  
  &:hover {
    background: #f5f5f5;
  }
  
  &.open {
    background: #f0f0f0;
  }
}

.arrow {
  color: #999;
  transition: transform 0.3s;
}

.accordionContent {
  padding: 20px;
  border-top: 1px solid #e0e0e0;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.accountInfo {
  text-align: center;
  margin-bottom: 20px;
  
  .bank {
    font-size: 1.1rem;
    font-weight: 600;
    margin-bottom: 8px;
  }
  
  .accountNumber {
    font-size: 1.3rem;
    font-weight: bold;
    color: #333;
    margin-bottom: 4px;
    letter-spacing: 0.5px;
  }
  
  .accountName {
    color: #666;
    font-size: 0.95rem;
  }
}

.actions {
  display: flex;
  gap: 10px;
}

.copyButton,
.kakaopayButton {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 6px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.copyButton {
  background: #e0e0e0;
  color: #333;
  
  &:hover {
    background: #d0d0d0;
  }
}

.kakaopayButton {
  background: #fee500;
  color: #3c1e1e;
  
  &:hover {
    background: #fdd835;
  }
}
```

---

#### **⑥ 공유하기 (Share Component)**

```typescript
// components/sections/Share.tsx
import { useEffect } from 'react'
import styles from './Share.module.scss'

interface ShareProps {
  groomName: string
  brideName: string
  date: string
}

// Kakao SDK 타입 선언
declare global {
  interface Window {
    Kakao: any
  }
}

function Share({ groomName, brideName, date }: ShareProps) {
  useEffect(() => {
    // Kakao SDK 초기화
    const script = document.createElement('script')
    script.src = 'https://developers.kakao.com/sdk/js/kakao.js'
    script.async = true
    document.head.appendChild(script)

    script.onload = () => {
      if (!window.Kakao.isInitialized()) {
        window.Kakao.init('YOUR_KAKAO_APP_KEY') // 발급받은 앱 키 입력
      }
    }

    return () => {
      document.head.removeChild(script)
    }
  }, [])

  // 카카오톡 공유하기
  const handleKakaoShare = () => {
    if (!window.Kakao) {
      alert('카카오톡 공유 기능을 불러오는 중입니다.')
      return
    }

    window.Kakao.Share.sendDefault({
      objectType: 'feed',
      content: {
        title: `${groomName} ❤️ ${brideName} 결혼합니다`,
        description: `${new Date(date).toLocaleDateString('ko-KR')} 에 저희 두 사람이 결혼합니다. 참석하셔서 축복해주세요!`,
        imageUrl: 'https://your-domain.com/images/share-image.jpg', // 공유 이미지
        link: {
          mobileWebUrl: window.location.href,
          webUrl: window.location.href,
        },
      },
      buttons: [
        {
          title: '청첩장 보기',
          link: {
            mobileWebUrl: window.location.href,
            webUrl: window.location.href,
          },
        },
      ],
    })
  }

  // 링크 복사하기
  const handleCopyLink = async () => {
    try {
      await navigator.clipboard.writeText(window.location.href)
      alert('링크가 복사되었습니다!')
    } catch (err) {
      // fallback: input 엘리먼트 사용
      const input = document.createElement('input')
      input.value = window.location.href
      document.body.appendChild(input)
      input.select()
      document.execCommand('copy')
      document.body.removeChild(input)
      alert('링크가 복사되었습니다!')
    }
  }

  return (
    <section className={styles.container}>
      <h2 className={styles.title}>청첩장 공유하기</h2>
      <p className={styles.subtitle}>
        소중한 분들에게 저희의 기쁜 소식을 전해주세요
      </p>

      <div className={styles.buttons}>
        <button onClick={handleKakaoShare} className={styles.kakaoButton}>
          <span className={styles.icon}>💬</span>
          <span>카카오톡</span>
        </button>

        <button onClick={handleCopyLink} className={styles.linkButton}>
          <span className={styles.icon}>🔗</span>
          <span>링크 복사</span>
        </button>
      </div>
    </section>
  )
}

export default Share
```

**Share.module.scss:**

```scss
.container {
  padding: 60px 20px;
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

.title {
  font-size: 2rem;
  margin-bottom: 12px;
}

.subtitle {
  color: #666;
  margin-bottom: 40px;
}

.buttons {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
}

.kakaoButton,
.linkButton {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 120px;
  height: 120px;
  border: none;
  border-radius: 16px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  
  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
  
  &:active {
    transform: translateY(-2px);
  }
}

.kakaoButton {
  background: #fee500;
  color: #3c1e1e;
}

.linkButton {
  background: #4a90e2;
  color: white;
}

.icon {
  font-size: 2.5rem;
  margin-bottom: 8px;
}
```

---

#### **⑦ 참석 여부 (AttendCount Component)**

```typescript
// contexts/ModalContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react'

interface ModalOptions {
  title: string
  body: ReactNode
  onLeftButtonClick?: () => void
  onRightButtonClick?: () => void
  leftButtonLabel?: string
  rightButtonLabel?: string
}

interface ModalContextValue {
  open: (options: ModalOptions) => void
  close: () => void
}

const ModalContext = createContext<ModalContextValue | null>(null)

export function useModalContext() {
  const context = useContext(ModalContext)
  if (!context) {
    throw new Error('useModalContext must be used within ModalProvider')
  }
  return context
}

interface ModalProviderProps {
  children: ReactNode
}

export function ModalProvider({ children }: ModalProviderProps) {
  const [modalOptions, setModalOptions] = useState<ModalOptions | null>(null)

  const open = (options: ModalOptions) => {
    setModalOptions(options)
  }

  const close = () => {
    setModalOptions(null)
  }

  return (
    <ModalContext.Provider value={{ open, close }}>
      {children}
      {modalOptions && <Modal {...modalOptions} onClose={close} />}
    </ModalContext.Provider>
  )
}

// components/shared/Modal.tsx
import { ReactNode } from 'react'
import styles from './Modal.module.scss'

interface ModalProps {
  title: string
  body: ReactNode
  onLeftButtonClick?: () => void
  onRightButtonClick?: () => void
  leftButtonLabel?: string
  rightButtonLabel?: string
  onClose: () => void
}

function Modal({
  title,
  body,
  onLeftButtonClick,
  onRightButtonClick,
  leftButtonLabel = '취소',
  rightButtonLabel = '확인',
  onClose,
}: ModalProps) {
  return (
    <>
      {/* Dimmed Background */}
      <div className={styles.dimmed} onClick={onClose} />

      {/* Modal Content */}
      <div className={styles.modal}>
        <h3 className={styles.title}>{title}</h3>
        <div className={styles.body}>{body}</div>
        <div className={styles.buttons}>
          <button
            className={styles.leftButton}
            onClick={() => {
              onLeftButtonClick?.()
              onClose()
            }}
          >
            {leftButtonLabel}
          </button>
          <button
            className={styles.rightButton}
            onClick={() => {
              onRightButtonClick?.()
              onClose()
            }}
          >
            {rightButtonLabel}
          </button>
        </div>
      </div>
    </>
  )
}

export default Modal
```

**Modal.module.scss:**

```scss
.dimmed {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  z-index: 9998;
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 90%;
  max-width: 400px;
  background: white;
  border-radius: 16px;
  padding: 30px;
  z-index: 9999;
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translate(-50%, -40%);
  }
  to {
    opacity: 1;
    transform: translate(-50%, -50%);
  }
}

.title {
  font-size: 1.5rem;
  text-align: center;
  margin-bottom: 20px;
}

.body {
  margin-bottom: 30px;
  text-align: center;
  line-height: 1.6;
  color: #555;
}

.buttons {
  display: flex;
  gap: 12px;
}

.leftButton,
.rightButton {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.leftButton {
  background: #e0e0e0;
  color: #333;
  
  &:hover {
    background: #d0d0d0;
  }
}

.rightButton {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  
  &:hover {
    opacity: 0.9;
  }
}
```

**AttendCount Component:**

```typescript
// components/sections/AttendCount.tsx
import { useState, useEffect } from 'react'
import { useModalContext } from '@/contexts/ModalContext'
import styles from './AttendCount.module.scss'

interface AttendCountProps {
  weddingId: number
  initialCount: number
}

function AttendCount({ weddingId, initialCount }: AttendCountProps) {
  const [count, setCount] = useState(initialCount)
  const [isAttending, setIsAttending] = useState(false)
  const { open, close } = useModalContext()

  useEffect(() => {
    // 로컬스토리지에서 참석 여부 확인
    const storedAttendance = localStorage.getItem(`wedding_${weddingId}_attend`)
    if (storedAttendance) {
      setIsAttending(JSON.parse(storedAttendance))
    }
  }, [weddingId])

  const handleAttendClick = () => {
    if (isAttending) {
      alert('이미 참석 의사를 표시하셨습니다.')
      return
    }

    open({
      title: '참석 여부',
      body: (
        <div>
          <p>결혼식에 참석하시겠습니까?</p>
          <p style={{ fontSize: '0.9rem', color: '#999', marginTop: '8px' }}>
            참석 인원 파악을 위한 정보이며, 변경하실 수 있습니다.
          </p>
        </div>
      ),
      leftButtonLabel: '닫기',
      rightButtonLabel: '참석',
      onLeftButtonClick: () => {
        // 로컬스토리지에 저장만 하고 카운트는 올리지 않음
        localStorage.setItem(`wedding_${weddingId}_attend`, 'false')
      },
      onRightButtonClick: async () => {
        try {
          // API 호출하여 참석 카운트 증가
          const response = await fetch(
            `http://localhost:8888/wedding/${weddingId}`,
            {
              method: 'PATCH',
              headers: {
                'Content-Type': 'application/json',
              },
              body: JSON.stringify({
                attendCount: count + 1,
              }),
            }
          )

          if (response.ok) {
            setCount((prev) => prev + 1)
            setIsAttending(true)
            localStorage.setItem(`wedding_${weddingId}_attend`, 'true')
            alert('참석 의사가 등록되었습니다!')
          }
        } catch (error) {
          console.error('Failed to update attend count:', error)
          alert('참석 등록에 실패했습니다. 다시 시도해주세요.')
        }
      },
    })
  }

  return (
    <section className={styles.container}>
      <div className={styles.content}>
        <h3 className={styles.title}>참석 여부</h3>
        <p className={styles.count}>
          현재 <strong>{count}명</strong>이 참석 의사를 밝혀주셨습니다
        </p>
        <button
          onClick={handleAttendClick}
          className={styles.button}
          disabled={isAttending}
        >
          {isAttending ? '✓ 참석 등록 완료' : '참석하기'}
        </button>
      </div>
    </section>
  )
}

export default AttendCount
```

**AttendCount.module.scss:**

```scss
.container {
  padding: 60px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.content {
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

.title {
  font-size: 2rem;
  margin-bottom: 16px;
}

.count {
  font-size: 1.2rem;
  margin-bottom: 30px;
  
  strong {
    font-size: 1.5rem;
    font-weight: bold;
    color: #fee500;
  }
}

.button {
  padding: 16px 40px;
  border: 2px solid white;
  border-radius: 50px;
  background: transparent;
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  
  &:hover:not(:disabled) {
    background: white;
    color: #667eea;
    transform: translateY(-2px);
  }
  
  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
}
```

---

## 최적화 기법

### 1. 폰트 최적화

#### **폰트 포맷의 진화**

```
EOT (2008년) → TTF/OTF (1990년대) → WOFF (2012년) → WOFF2 (2014년)
용량: 큼                                                      작음
지원: 구형 IE                                               최신 브라우저
```

**포맷별 특징:**

| 포맷 | 파일 크기 | 브라우저 지원 | 권장 사용 |
|-----|----------|-------------|---------|
| EOT | 100% | IE 6-11 | ❌ 레거시 |
| TTF/OTF | 100% | 거의 모든 브라우저 | ⚠️ 백업용 |
| WOFF | ~60% | IE9+, 모든 모던 브라우저 | ✅ 백업 |
| WOFF2 | ~40% | Chrome, Firefox, Edge, Safari | ✅ 메인 |

#### **FOIT vs FOUT 이해하기**

**FOIT (Flash of Invisible Text)**
```
시간축: [로딩] → [텍스트 없음] → [폰트 적용된 텍스트]
문제점: 폰트 로딩 동안 아무것도 보이지 않음
```

**FOUT (Flash of Unstyled Text)**
```
시간축: [로딩] → [기본 폰트] → [커스텀 폰트]
문제점: 폰트 교체 시 레이아웃 변경(깜빡임)
```

#### **font-display 속성**

```css
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap; /* 여기가 핵심! */
}
```

**font-display 옵션:**

| 값 | Block Period | Swap Period | 설명 | 추천 |
|----|-------------|-------------|-----|-----|
| **auto** | 브라우저 기본 | 브라우저 기본 | 브라우저가 결정 | ⚠️ |
| **block** | 0-3초 | 무한대 | 3초간 FOIT, 이후 FOUT | ❌ |
| **swap** | 0초 | 무한대 | 즉시 FOUT | ✅ 대부분 |
| **fallback** | 0.1초 | 3초 | 짧은 FOIT, 3초 후 포기 | ✅ 성능 중시 |
| **optional** | 0.1초 | 0초 | 네트워크 상태 고려, 포기 가능 | ✅ 모바일 |

**실전 예시:**

```scss
// styles/fonts.scss
@font-face {
  font-family: 'Nanum Myeongjo';
  src: url('/fonts/NanumMyeongjo-Regular.woff2') format('woff2'),
       url('/fonts/NanumMyeongjo-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap; // 즉시 대체 폰트 표시, 로딩 후 교체
}

@font-face {
  font-family: 'Nanum Myeongjo';
  src: url('/fonts/NanumMyeongjo-Bold.woff2') format('woff2'),
       url('/fonts/NanumMyeongjo-Bold.woff') format('woff');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: 'Nanum Myeongjo', serif;
}
```

#### **서브셋 폰트 (Subset Font)**

**왜 서브셋이 필요한가?**

```
영문: 26개 알파벳 × 2 (대소문자) = 52자 + 특수문자 = ~100자
한글: 자음(19) × 모음(21) × 받침(28) = 11,172자!

한글 폰트 파일 크기:
- 전체: 2-5MB
- 서브셋 (자주 쓰는 2,350자): 300-600KB
- 서브셋 (사용된 글자만): 50-200KB
```

**서브셋 만들기:**

1. **온라인 도구 사용:**
   - https://transfonter.org/ (WOFF2 변환)
   - https://opentype.jp/subsetfontmk.htm (서브셋 생성)

2. **Python 스크립트 사용:**
```bash
# fonttools 설치
pip install fonttools brotli

# 서브셋 생성
pyftsubset NanumMyeongjo.ttf \
  --text-file=used-chars.txt \
  --output-file=NanumMyeongjo-subset.woff2 \
  --flavor=woff2
```

3. **used-chars.txt 생성하기:**
```javascript
// scripts/extract-used-chars.js
const fs = require('fs')

const text = `
  저희 두 사람의 소중한 날에
  함께해 주시면 감사하겠습니다
  // ... 청첩장에 사용된 모든 텍스트
`

const uniqueChars = [...new Set(text)].sort().join('')
fs.writeFileSync('used-chars.txt', uniqueChars, 'utf-8')
console.log(`추출된 문자 수: ${uniqueChars.length}`)
```

#### **Preload로 폰트 우선 로딩**

```bash
yarn add -D webpack-font-preload-plugin
```

**craco.config.js 수정:**

```javascript
const FontPreloadPlugin = require('webpack-font-preload-plugin')

module.exports = {
  webpack: {
    plugins: [
      new FontPreloadPlugin({
        extensions: ['woff2', 'woff'],
        replaceCallback: ({ tag, font }) => {
          // preload 태그 생성
          return `<link rel="preload" as="font" type="font/${font.extension}" href="${font.url}" crossorigin="anonymous">`
        },
      }),
    ],
  },
}
```

**또는 수동으로 public/index.html에 추가:**

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  
  <!-- 폰트 Preload -->
  <link
    rel="preload"
    as="font"
    type="font/woff2"
    href="/fonts/NanumMyeongjo-Regular.woff2"
    crossorigin="anonymous"
  />
  <link
    rel="preload"
    as="font"
    type="font/woff2"
    href="/fonts/NanumMyeongjo-Bold.woff2"
    crossorigin="anonymous"
  />
  
  <title>Wedding Invitation</title>
</head>
<body>
  <div id="root"></div>
</body>
</html>
```

**Preload의 효과:**

```
Without Preload:
HTML 파싱 → CSS 파싱 → 폰트 발견 → 폰트 다운로드 → 렌더링
                           ↑ 여기서 발견

With Preload:
HTML 파싱 (폰트 다운로드 시작) → CSS 파싱 → 렌더링
         ↑ 여기서 미리 시작!
```

#### **폰트 최적화 체크리스트**

```typescript
// utils/fontOptimization.ts

/**
 * 폰트 최적화 체크리스트
 * 
 * ✅ WOFF2 포맷 사용 (최소 지원: Chrome 36+, Safari 12+)
 * ✅ WOFF 백업 제공 (IE11 지원)
 * ✅ font-display: swap 설정
 * ✅ 서브셋 폰트 적용 (필요한 글자만)
 * ✅ Preload 적용 (중요한 폰트만)
 * ✅ 최대 2-3개 폰트 패밀리로 제한
 * ✅ 각 패밀리당 2-3개 weight만 사용
 */

export const FONT_OPTIMIZATION = {
  maxFamilies: 3,
  maxWeightsPerFamily: 3,
  recommendedDisplay: 'swap',
  recommendedFormat: 'woff2',
} as const
```

---

### 2. 이미지 최적화

#### **Lighthouse로 문제 발견**

```bash
# Chrome DevTools에서:
1. F12 → Lighthouse 탭
2. "Generate report" 클릭
3. Performance 항목 확인
```

**주요 확인 지표:**

| 지표 | 설명 | 목표 |
|-----|------|-----|
| **LCP** (Largest Contentful Paint) | 가장 큰 콘텐츠가 표시되는 시간 | < 2.5s |
| **FID** (First Input Delay) | 사용자 입력에 대한 반응 시간 | < 100ms |
| **CLS** (Cumulative Layout Shift) | 레이아웃 변경 누적량 | < 0.1 |
| **FCP** (First Contentful Paint) | 첫 콘텐츠가 표시되는 시간 | < 1.8s |

**Lighthouse가 제안하는 이미지 최적화:**

```
⚠️ Properly size images
   → 실제 표시 크기보다 큰 이미지 다운로드 중

⚠️ Serve images in next-gen formats
   → WebP, AVIF 같은 최신 포맷 사용 권장

⚠️ Defer offscreen images
   → 화면 밖 이미지는 지연 로딩
```

#### **이미지 압축 (Squoosh)**

**Squoosh 사용법:**

1. https://squoosh.app/ 접속
2. 이미지 드래그 앤 드롭
3. 포맷 선택 (WebP 권장)
4. 품질 조정 (75-85% 권장)
5. 다운로드

**포맷 비교:**

```
원본 (JPEG): 2.5MB
최적화 JPEG (80%): 800KB (-68%)
WebP (80%): 400KB (-84%)
AVIF (80%): 250KB (-90%)
```

**이미지 포맷 선택 가이드:**

| 포맷 | 용도 | 압축률 | 브라우저 지원 |
|-----|------|--------|-------------|
| **JPEG** | 사진 | 보통 | 모든 브라우저 |
| **PNG** | 투명 배경, 로고 | 낮음 | 모든 브라우저 |
| **WebP** | 웹 최적화 | 높음 | 95%+ |
| **AVIF** | 차세대 포맷 | 매우 높음 | Chrome, Firefox |
| **SVG** | 벡터, 아이콘 | 매우 높음 | 모든 브라우저 |

**리사이징 원칙:**

```typescript
// 실제 표시 크기의 2배까지만 (Retina 디스플레이 대응)
표시 크기: 400px × 300px
권장 이미지 크기: 800px × 600px (2배)
❌ 나쁜 예: 3000px × 2000px (불필요하게 큼)
```

#### **CDN 서비스 (Cloudinary)**

**Cloudinary 설정:**

```bash
yarn add cloudinary-react
```

**기본 사용법:**

```typescript
// utils/cloudinary.ts
export const CLOUDINARY_CONFIG = {
  cloudName: 'your-cloud-name',
  apiKey: 'your-api-key',
}

export function getOptimizedImageUrl(
  publicId: string,
  options: {
    width?: number
    height?: number
    quality?: number
    format?: 'auto' | 'webp' | 'avif'
  } = {}
) {
  const {
    width = 800,
    quality = 80,
    format = 'auto',
  } = options

  return `https://res.cloudinary.com/${CLOUDINARY_CONFIG.cloudName}/image/upload/w_${width},q_${quality},f_${format}/${publicId}`
}
```

**컴포넌트에서 사용:**

```typescript
// components/OptimizedImage.tsx
import { useState } from 'react'
import { getOptimizedImageUrl } from '@/utils/cloudinary'
import styles from './OptimizedImage.module.scss'

interface OptimizedImageProps {
  publicId: string
  alt: string
  width?: number
  height?: number
  className?: string
}

function OptimizedImage({
  publicId,
  alt,
  width = 800,
  height,
  className,
}: OptimizedImageProps) {
  const [isLoaded, setIsLoaded] = useState(false)

  return (
    <div className={styles.container}>
      {/* 저화질 플레이스홀더 */}
      <img
        src={getOptimizedImageUrl(publicId, { width: 50, quality: 30 })}
        alt=""
        className={styles.placeholder}
        style={{ display: isLoaded ? 'none' : 'block' }}
      />
      
      {/* 최적화된 이미지 */}
      <picture>
        <source
          srcSet={getOptimizedImageUrl(publicId, { width, format: 'avif' })}
          type="image/avif"
        />
        <source
          srcSet={getOptimizedImageUrl(publicId, { width, format: 'webp' })}
          type="image/webp"
        />
        <img
          src={getOptimizedImageUrl(publicId, { width })}
          alt={alt}
          width={width}
          height={height}
          loading="lazy"
          className={className}
          onLoad={() => setIsLoaded(true)}
        />
      </picture>
    </div>
  )
}

export default OptimizedImage
```

**OptimizedImage.module.scss:**

```scss
.container {
  position: relative;
  overflow: hidden;
}

.placeholder {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: blur(20px);
  transform: scale(1.1); // blur로 인한 여백 방지
}
```

**Lazy Loading 구현:**

```typescript
// hooks/useLazyLoad.ts
import { useEffect, useRef, useState } from 'react'

export function useLazyLoad(options = {}) {
  const [isInView, setIsInView] = useState(false)
  const ref = useRef<HTMLDivElement>(null)

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsInView(true)
          observer.disconnect()
        }
      },
      {
        rootMargin: '50px', // 50px 전에 미리 로드
        ...options,
      }
    )

    if (ref.current) {
      observer.observe(ref.current)
    }

    return () => {
      observer.disconnect()
    }
  }, [options])

  return { ref, isInView }
}
```

**사용 예시:**

```typescript
function ImageGallery({ images }: { images: string[] }) {
  const { ref, isInView } = useLazyLoad()

  return (
    <div ref={ref}>
      {isInView &&
        images.map((image, index) => (
          <OptimizedImage key={index} publicId={image} alt={`Gallery ${index + 1}`} />
        ))}
    </div>
  )
}
```

---

### 3. 동영상 최적화

#### **동영상 압축**

**압축 도구:**
- https://www.media.io/ (온라인)
- HandBrake (데스크톱 앱)
- FFmpeg (커맨드라인)

**FFmpeg 사용 예시:**

```bash
# MP4를 WebM으로 변환 (VP9 코덱)
ffmpeg -i input.mp4 -c:v libvpx-vp9 -crf 30 -b:v 0 output.webm

# 해상도 줄이기 (1080p → 720p)
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4

# 비트레이트 제한
ffmpeg -i input.mp4 -b:v 2M output.mp4

# 길이 자르기 (0-30초만)
ffmpeg -i input.mp4 -ss 00:00:00 -t 00:00:30 output.mp4
```

**최적화 전략:**

```typescript
// constants/video.ts
export const VIDEO_OPTIMIZATION = {
  // 모바일에서는 저화질 제공
  mobile: {
    width: 720,
    bitrate: '1M',
    format: 'webm',
  },
  // 데스크톱에서는 고화질 제공
  desktop: {
    width: 1080,
    bitrate: '2.5M',
    format: 'webm',
  },
  // 백업으로 MP4
  fallback: {
    format: 'mp4',
  },
} as const
```

**적응형 비디오 컴포넌트:**

```typescript
// components/AdaptiveVideo.tsx
import { useEffect, useState } from 'react'
import styles from './AdaptiveVideo.module.scss'

interface AdaptiveVideoProps {
  src: {
    mobile: string
    desktop: string
    fallback: string
  }
  poster?: string
}

function AdaptiveVideo({ src, poster }: AdaptiveVideoProps) {
  const [isMobile, setIsMobile] = useState(false)

  useEffect(() => {
    const checkMobile = () => {
      setIsMobile(window.innerWidth < 768)
    }
    
    checkMobile()
    window.addEventListener('resize', checkMobile)
    
    return () => window.removeEventListener('resize', checkMobile)
  }, [])

  const videoSrc = isMobile ? src.mobile : src.desktop

  return (
    <video
      className={styles.video}
      poster={poster}
      controls
      preload="metadata" // 메타데이터만 미리 로드
      playsInline
    >
      <source src={`${videoSrc}.webm`} type="video/webm" />
      <source src={`${videoSrc}.mp4`} type="video/mp4" />
      <source src={src.fallback} type="video/mp4" />
    </video>
  )
}

export default AdaptiveVideo
```

---

### 4. 불필요한 렌더링 줄이기

#### **React DevTools Profiler 사용**

**설치 및 사용:**

1. Chrome Extension 설치: "React Developer Tools"
2. DevTools → ⚛️ Profiler 탭
3. 녹화 버튼 클릭 → 액션 수행 → 정지
4. Flamegraph에서 렌더링 시간 분석

**렌더링 하이라이트:**

```typescript
// DevTools → ⚛️ Components → 설정(⚙️)
// ✅ Highlight updates when components render
```

#### **React.memo 사용**

**언제 사용할까?**

```typescript
// ❌ 나쁜 예: Props가 자주 변경되는 컴포넌트
function Counter({ count }: { count: number }) {
  return <div>{count}</div>
}
export default React.memo(Counter) // 매번 렌더링되므로 memo 오버헤드만 발생

// ✅ 좋은 예: Props가 거의 변경되지 않는 컴포넌트
function Header({ title }: { title: string }) {
  return <header>{title}</header>
}
export default React.memo(Header) // title이 변경되지 않으면 렌더링 스킵
```

**실전 예시:**

```typescript
// components/sections/Invitation.tsx
import React from 'react'
import styles from './Invitation.module.scss'

interface InvitationProps {
  message: {
    intro: string
    invitation: string
  }
}

function Invitation({ message }: InvitationProps) {
  console.log('Invitation rendered')
  
  return (
    <section className={styles.container}>
      <p className={styles.intro}>{message.intro}</p>
      <p className={styles.invitation}>{message.invitation}</p>
    </section>
  )
}

// message가 변경되지 않으면 리렌더링하지 않음
export default React.memo(Invitation)
```

**얕은 비교(Shallow Comparison) 이해:**

```typescript
// React.memo는 기본적으로 얕은 비교 수행
const prevProps = { user: { name: 'John' } }
const nextProps = { user: { name: 'John' } }

// 객체 참조가 다르므로 리렌더링 발생!
prevProps.user === nextProps.user // false

// 해결 방법 1: 커스텀 비교 함수
export default React.memo(Component, (prevProps, nextProps) => {
  return prevProps.user.name === nextProps.user.name
})

// 해결 방법 2: Props를 원시값으로 전달
<Component userName={user.name} />
```

#### **useCallback 훅**

**문제 상황:**

```typescript
function Parent() {
  const [count, setCount] = useState(0)
  
  // 매 렌더링마다 새로운 함수 생성
  const handleClick = () => {
    console.log('clicked')
  }
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Child onClick={handleClick} /> {/* Child가 memo여도 리렌더링! */}
    </div>
  )
}

const Child = React.memo(({ onClick }: { onClick: () => void }) => {
  console.log('Child rendered')
  return <button onClick={onClick}>Click me</button>
})
```

**해결책:**

```typescript
import { useState, useCallback } from 'react'

function Parent() {
  const [count, setCount] = useState(0)
  
  // 함수를 캐시, 의존성 배열이 변경될 때만 재생성
  const handleClick = useCallback(() => {
    console.log('clicked')
  }, []) // 빈 배열: 컴포넌트 생명주기 동안 동일한 함수
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Child onClick={handleClick} /> {/* Child 리렌더링 안 됨! */}
    </div>
  )
}
```

**주의사항:**

```typescript
// ❌ 잘못된 사용: 의존성 누락
const handleUpdate = useCallback(() => {
  console.log(count) // count가 의존성 배열에 없음!
}, [])

// ✅ 올바른 사용: 모든 의존성 포함
const handleUpdate = useCallback(() => {
  console.log(count)
}, [count])

// ✅ 더 나은 방법: 함수형 업데이트로 의존성 제거
const handleIncrement = useCallback(() => {
  setCount((prev) => prev + 1) // count에 의존하지 않음
}, [])
```

#### **useMemo 훅**

```typescript
import { useMemo } from 'react'

function ExpensiveComponent({ items }: { items: number[] }) {
  // 매 렌더링마다 계산하면 비효율적
  const sortedItems = useMemo(() => {
    console.log('Sorting...')
    return [...items].sort((a, b) => a - b)
  }, [items]) // items가 변경될 때만 재계산
  
  return (
    <ul>
      {sortedItems.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  )
}
```

**memo, useCallback, useMemo 비교:**

| 훅 | 캐시 대상 | 사용 시기 |
|----|----------|---------|
| **React.memo** | 컴포넌트 전체 | Props가 자주 변경되지 않을 때 |
| **useCallback** | 함수 | 자식 컴포넌트에 함수 props 전달 시 |
| **useMemo** | 계산 결과 | 무거운 연산 결과를 캐시할 때 |

---

### 5. 선언적인 코드와 Suspense

#### **명령형 vs 선언형**

**명령형 코드 (어떻게 How):**

```typescript
// ❌ 명령형: 구현 세부사항이 드러남
function App() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    setLoading(true)
    fetch('/api/wedding')
      .then((res) => res.json())
      .then((data) => {
        setData(data)
        setLoading(false)
      })
      .catch((err) => {
        setError(err)
        setLoading(false)
      })
  }, [])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>
  if (!data) return null

  return <div>{/* 컴포넌트 */}</div>
}
```

**선언적 코드 (무엇을 What):**

```typescript
// ✅ 선언적: 의도만 명확히 표현
function App() {
  const { data } = useWedding() // 내부 구현은 감춤
  
  return <div>{/* 컴포넌트 */}</div>
}
```

#### **Suspense 활용**

**Suspense란?**
- React 18+에서 제공하는 선언적 로딩 처리 메커니즘
- 컴포넌트가 준비될 때까지 fallback UI 표시

```typescript
// App.tsx
import { Suspense } from 'react'
import { ErrorBoundary } from 'react-error-boundary'

function App() {
  return (
    <ErrorBoundary fallback={<ErrorFallback />}>
      <Suspense fallback={<LoadingFallback />}>
        <WeddingPage />
      </Suspense>
    </ErrorBoundary>
  )
}

// WeddingPage는 데이터 로딩 중 "suspend" (중단)
function WeddingPage() {
  const wedding = useWeddingSuspense() // Suspense 호환 훅
  
  return (
    <div>
      <Heading date={wedding.date} />
      {/* ... */}
    </div>
  )
}
```

**Suspense 호환 훅 만들기:**

```typescript
// hooks/useWeddingSuspense.ts
let cache: any = null
let promise: Promise<any> | null = null

export function useWeddingSuspense() {
  if (cache) {
    return cache
  }

  if (!promise) {
    promise = fetch('http://localhost:8888/wedding')
      .then((res) => res.json())
      .then((data) => {
        cache = data
        return data
      })
  }

  // Promise를 throw하면 Suspense가 catch
  throw promise
}
```

#### **React Query로 더 쉽게**

```bash
yarn add @tanstack/react-query
```

**설정:**

```typescript
// index.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      suspense: true, // 모든 쿼리에서 Suspense 사용
      refetchOnWindowFocus: false,
    },
  },
})    
root.render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <ModalProvider>
        <App />
      </ModalProvider>
    </QueryClientProvider>
  </React.StrictMode>
)
```

**React Query 사용:**

```typescript
// hooks/useWedding.ts
import { useQuery } from '@tanstack/react-query'
import type { Wedding } from '@/types'

async function fetchWedding(): Promise<Wedding> {
  const response = await fetch('http://localhost:8888/wedding')
  
  if (!response.ok) {
    throw new Error('Failed to fetch wedding data')
  }
  
  return response.json()
}

export function useWedding() {
  return useQuery({
    queryKey: ['wedding'],
    queryFn: fetchWedding,
    staleTime: 1000 * 60 * 5, // 5분간 캐시 유지
  })
}
```

**App 컴포넌트 최종 형태:**

```typescript
// App.tsx
import { Suspense } from 'react'
import { ErrorBoundary } from 'react-error-boundary'
import { useWedding } from '@/hooks/useWedding'
import FullScreenMessage from '@/components/shared/FullScreenMessage'
import Heading from '@/components/sections/Heading'
import Video from '@/components/sections/Video'
import ImageGallery from '@/components/sections/ImageGallery'
// ... 다른 컴포넌트들

function ErrorFallback({ error, resetErrorBoundary }: any) {
  return (
    <FullScreenMessage
      type="error"
      message="데이터를 불러오는 중 오류가 발생했습니다"
    >
      <button onClick={resetErrorBoundary}>다시 시도</button>
    </FullScreenMessage>
  )
}

function WeddingContent() {
  const { data: wedding } = useWedding()
  
  if (!wedding) return null

  return (
    <div className="app">
      <Heading date={wedding.date} />
      <Video />
      <ImageGallery images={wedding.galleryImages} />
      <Invitation message={wedding.message} />
      <Calendar date={wedding.date} />
      <Map location={wedding.location} />
      <Contact groom={wedding.groom} bride={wedding.bride} />
      <Share
        groomName={wedding.groom.name}
        brideName={wedding.bride.name}
        date={wedding.date}
      />
      <AttendCount
        weddingId={wedding.id}
        initialCount={wedding.attendCount}
      />
    </div>
  )
}

function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <Suspense fallback={<FullScreenMessage type="loading" />}>
        <WeddingContent />
      </Suspense>
    </ErrorBoundary>
  )
}

export default App
```

**선언적 코드의 장점:**

```typescript
// ✅ 읽기 쉬움: 의도가 명확
<Suspense fallback={<Loading />}>
  <Content />
</Suspense>

// ✅ 유지보수 용이: 로딩 로직 중앙 관리
// ✅ 테스트 간편: 컴포넌트 분리로 독립적 테스트 가능
// ✅ 에러 처리 일관성: ErrorBoundary로 통합 관리
```

---

### 6. ErrorBoundary로 에러 처리

#### **왜 ErrorBoundary가 필요한가?**

```typescript
// ❌ ErrorBoundary 없이
function App() {
  const { data } = useWedding()
  
  // 에러 발생 시 전체 앱이 크래시!
  return <div>{data.groom.name}</div> // data가 undefined면 앱 중단
}

// ✅ ErrorBoundary로 보호
function App() {
  return (
    <ErrorBoundary fallback={<ErrorScreen />}>
      <WeddingPage />
    </ErrorBoundary>
  )
}
```

#### **ErrorBoundary 구현**

**Class Component 방식:**

```typescript
// components/shared/ErrorBoundary.tsx
import React, { Component, ReactNode } from 'react'

interface Props {
  children: ReactNode
  fallback?: ReactNode
  onError?: (error: Error, errorInfo: React.ErrorInfo) => void
}

interface State {
  hasError: boolean
  error: Error | null
}

class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props)
    this.state = {
      hasError: false,
      error: null,
    }
  }

  static getDerivedStateFromError(error: Error): State {
    // 에러 발생 시 상태 업데이트
    return {
      hasError: true,
      error,
    }
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // 에러 로깅 (Sentry, LogRocket 등)
    console.error('ErrorBoundary caught:', error, errorInfo)
    
    // 부모 컴포넌트에 에러 전달
    this.props.onError?.(error, errorInfo)
    
    // 실제 서비스에서는 에러 리포팅 서비스로 전송
    // Sentry.captureException(error)
  }

  resetError = () => {
    this.setState({
      hasError: false,
      error: null,
    })
  }

  render() {
    if (this.state.hasError) {
      // 커스텀 fallback이 있으면 사용
      if (this.props.fallback) {
        return this.props.fallback
      }

      // 기본 에러 화면
      return (
        <div style={{ padding: '40px', textAlign: 'center' }}>
          <h2>⚠️ 오류가 발생했습니다</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={this.resetError}>다시 시도</button>
        </div>
      )
    }

    return this.props.children
  }
}

export default ErrorBoundary
```

**react-error-boundary 라이브러리 사용 (권장):**

```bash
yarn add react-error-boundary
```

```typescript
// App.tsx
import { ErrorBoundary } from 'react-error-boundary'
import FullScreenMessage from '@/components/shared/FullScreenMessage'

function ErrorFallback({ error, resetErrorBoundary }: any) {
  return (
    <FullScreenMessage type="error">
      <h2>예상치 못한 오류가 발생했습니다</h2>
      <details style={{ marginTop: '20px' }}>
        <summary>오류 상세 정보</summary>
        <pre style={{ textAlign: 'left', padding: '10px' }}>
          {error.message}
        </pre>
      </details>
      <button onClick={resetErrorBoundary}>다시 시도</button>
    </FullScreenMessage>
  )
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onError={(error, errorInfo) => {
        // 에러 로깅
        console.error('Error:', error)
        console.error('Error Info:', errorInfo)
      }}
      onReset={() => {
        // 에러 리셋 시 수행할 작업
        window.location.reload()
      }}
    >
      <Suspense fallback={<FullScreenMessage type="loading" />}>
        <WeddingContent />
      </Suspense>
    </ErrorBoundary>
  )
}
```

#### **계층적 ErrorBoundary**

```typescript
// 전체 앱을 감싸는 최상위 ErrorBoundary
function App() {
  return (
    <ErrorBoundary fallback={<GlobalErrorScreen />}>
      <Header />
      
      {/* 갤러리만 보호하는 ErrorBoundary */}
      <ErrorBoundary fallback={<div>갤러리를 불러올 수 없습니다</div>}>
        <ImageGallery />
      </ErrorBoundary>
      
      {/* 지도만 보호하는 ErrorBoundary */}
      <ErrorBoundary fallback={<div>지도를 불러올 수 없습니다</div>}>
        <Map />
      </ErrorBoundary>
      
      <Footer />
    </ErrorBoundary>
  )
}
```

**효과:**
- 갤러리에서 에러 발생 → 갤러리만 fallback, 나머지는 정상 작동
- 전체 앱 크래시 방지

#### **FullScreenMessage 컴포넌트**

```typescript
// components/shared/FullScreenMessage.tsx
import styles from './FullScreenMessage.module.scss'

interface FullScreenMessageProps {
  type: 'loading' | 'error'
  message?: string
  children?: React.ReactNode
}

function FullScreenMessage({
  type,
  message,
  children,
}: FullScreenMessageProps) {
  return (
    <div className={styles.container}>
      <div className={styles.content}>
        {type === 'loading' ? (
          <>
            <div className={styles.spinner} />
            <p>{message || '로딩 중입니다...'}</p>
          </>
        ) : (
          <>
            <div className={styles.errorIcon}>⚠️</div>
            <p>{message || '오류가 발생했습니다'}</p>
            {children}
          </>
        )}
      </div>
    </div>
  )
}

export default FullScreenMessage
```

**FullScreenMessage.module.scss:**

```scss
.container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  z-index: 10000;
}

.content {
  text-align: center;
  padding: 40px;
}

// 로딩 스피너
.spinner {
  width: 50px;
  height: 50px;
  margin: 0 auto 20px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

// 에러 아이콘
.errorIcon {
  font-size: 4rem;
  margin-bottom: 20px;
  animation: shake 0.5s;
}

@keyframes shake {
  0%, 100% {
    transform: translateX(0);
  }
  25% {
    transform: translateX(-10px);
  }
  75% {
    transform: translateX(10px);
  }
}
```

---

## 고급 React 패턴

### 1. 커스텀 훅으로 로직 재사용

#### **useModal 훅**

```typescript
// hooks/useModal.ts
import { useState, useCallback } from 'react'

export function useModal() {
  const [isOpen, setIsOpen] = useState(false)

  const open = useCallback(() => {
    setIsOpen(true)
  }, [])

  const close = useCallback(() => {
    setIsOpen(false)
  }, [])

  const toggle = useCallback(() => {
    setIsOpen((prev) => !prev)
  }, [])

  return {
    isOpen,
    open,
    close,
    toggle,
  }
}
```

**사용 예시:**

```typescript
function MyComponent() {
  const modal = useModal()

  return (
    <>
      <button onClick={modal.open}>모달 열기</button>
      
      {modal.isOpen && (
        <Modal onClose={modal.close}>
          <h2>모달 내용</h2>
        </Modal>
      )}
    </>
  )
}
```

#### **useLocalStorage 훅**

```typescript
// hooks/useLocalStorage.ts
import { useState, useEffect } from 'react'

export function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((prev: T) => T)) => void] {
  // 초기값 가져오기
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = localStorage.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch (error) {
      console.error(`Error loading localStorage key "${key}":`, error)
      return initialValue
    }
  })

  // 값 저장하기
  const setValue = (value: T | ((prev: T) => T)) => {
    try {
      const valueToStore =
        value instanceof Function ? value(storedValue) : value
      
      setStoredValue(valueToStore)
      localStorage.setItem(key, JSON.stringify(valueToStore))
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error)
    }
  }

  return [storedValue, setValue]
}
```

**사용 예시:**

```typescript
function AttendCount({ weddingId }: { weddingId: number }) {
  const [isAttending, setIsAttending] = useLocalStorage(
    `wedding_${weddingId}_attend`,
    false
  )

  return (
    <button onClick={() => setIsAttending(true)}>
      {isAttending ? '참석 완료' : '참석하기'}
    </button>
  )
}
```

#### **useIntersectionObserver 훅**

```typescript
// hooks/useIntersectionObserver.ts
import { useEffect, useRef, useState } from 'react'

interface UseIntersectionObserverOptions {
  threshold?: number
  rootMargin?: string
  triggerOnce?: boolean
}

export function useIntersectionObserver(
  options: UseIntersectionObserverOptions = {}
) {
  const {
    threshold = 0,
    rootMargin = '0px',
    triggerOnce = false,
  } = options

  const ref = useRef<HTMLDivElement>(null)
  const [isIntersecting, setIsIntersecting] = useState(false)

  useEffect(() => {
    const element = ref.current
    if (!element) return

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsIntersecting(entry.isIntersecting)

        // triggerOnce가 true면 한 번만 감지
        if (entry.isIntersecting && triggerOnce) {
          observer.unobserve(element)
        }
      },
      { threshold, rootMargin }
    )

    observer.observe(element)

    return () => {
      observer.disconnect()
    }
  }, [threshold, rootMargin, triggerOnce])

  return { ref, isIntersecting }
}
```

**사용 예시 - Fade In 애니메이션:**

```typescript
// components/FadeInSection.tsx
import { useIntersectionObserver } from '@/hooks/useIntersectionObserver'
import styles from './FadeInSection.module.scss'
import classNames from 'classnames'

function FadeInSection({ children }: { children: React.ReactNode }) {
  const { ref, isIntersecting } = useIntersectionObserver({
    threshold: 0.1,
    triggerOnce: true,
  })

  return (
    <div
      ref={ref}
      className={classNames(styles.section, {
        [styles.visible]: isIntersecting,
      })}
    >
      {children}
    </div>
  )
}

export default FadeInSection
```

**FadeInSection.module.scss:**

```scss
.section {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
  
  &.visible {
    opacity: 1;
    transform: translateY(0);
  }
}
```

---

### 2. Context API 활용

#### **테마 Context**

```typescript
// contexts/ThemeContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react'

type Theme = 'light' | 'dark'

interface ThemeContextValue {
  theme: Theme
  toggleTheme: () => void
}

const ThemeContext = createContext<ThemeContextValue | null>(null)

export function useTheme() {
  const context = useContext(ThemeContext)
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider')
  }
  return context
}

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light')

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'))
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      <div className={`app-${theme}`}>{children}</div>
    </ThemeContext.Provider>
  )
}
```

#### **다국어 Context**

```typescript
// contexts/I18nContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react'

type Language = 'ko' | 'en'

interface Translations {
  [key: string]: {
    ko: string
    en: string
  }
}

const translations: Translations = {
  invitation: {
    ko: '초대합니다',
    en: 'You are invited',
  },
  location: {
    ko: '오시는 길',
    en: 'Location',
  },
  // ... 더 많은 번역
}

interface I18nContextValue {
  language: Language
  setLanguage: (lang: Language) => void
  t: (key: string) => string
}

const I18nContext = createContext<I18nContextValue | null>(null)

export function useI18n() {
  const context = useContext(I18nContext)
  if (!context) {
    throw new Error('useI18n must be used within I18nProvider')
  }
  return context
}

export function I18nProvider({ children }: { children: ReactNode }) {
  const [language, setLanguage] = useState<Language>('ko')

  const t = (key: string): string => {
    return translations[key]?.[language] || key
  }

  return (
    <I18nContext.Provider value={{ language, setLanguage, t }}>
      {children}
    </I18nContext.Provider>
  )
}
```

**사용 예시:**

```typescript
function Heading() {
  const { t, language, setLanguage } = useI18n()

  return (
    <div>
      <h1>{t('invitation')}</h1>
      <button onClick={() => setLanguage(language === 'ko' ? 'en' : 'ko')}>
        {language === 'ko' ? 'English' : '한국어'}
      </button>
    </div>
  )
}
```

---

### 3. 컴포넌트 합성 패턴

#### **Compound Component Pattern**

```typescript
// components/Accordion/index.tsx
import { createContext, useContext, useState, ReactNode } from 'react'
import styles from './Accordion.module.scss'

interface AccordionContextValue {
  openId: string | null
  toggle: (id: string) => void
}

const AccordionContext = createContext<AccordionContextValue | null>(null)

function useAccordionContext() {
  const context = useContext(AccordionContext)
  if (!context) {
    throw new Error('Accordion components must be used within Accordion')
  }
  return context
}

// 메인 컴포넌트
function Accordion({ children }: { children: ReactNode }) {
  const [openId, setOpenId] = useState<string | null>(null)

  const toggle = (id: string) => {
    setOpenId((prev) => (prev === id ? null : id))
  }

  return (
    <AccordionContext.Provider value={{ openId, toggle }}>
      <div className={styles.accordion}>{children}</div>
    </AccordionContext.Provider>
  )
}

// 아이템 컴포넌트
function AccordionItem({
  id,
  children,
}: {
  id: string
  children: ReactNode
}) {
  return <div className={styles.item}>{children}</div>
}

// 헤더 컴포넌트
function AccordionHeader({
  id,
  children,
}: {
  id: string
  children: ReactNode
}) {
  const { openId, toggle } = useAccordionContext()
  const isOpen = openId === id

  return (
    <button
      className={styles.header}
      onClick={() => toggle(id)}
      aria-expanded={isOpen}
    >
      {children}
      <span className={styles.arrow}>{isOpen ? '▲' : '▼'}</span>
    </button>
  )
}

// 패널 컴포넌트
function AccordionPanel({
  id,
  children,
}: {
  id: string
  children: ReactNode
}) {
  const { openId } = useAccordionContext()
  const isOpen = openId === id

  if (!isOpen) return null

  return <div className={styles.panel}>{children}</div>
}

// 서브 컴포넌트 연결
Accordion.Item = AccordionItem
Accordion.Header = AccordionHeader
Accordion.Panel = AccordionPanel

export default Accordion
```

**사용 예시:**

```typescript
function Contact() {
  return (
    <Accordion>
      <Accordion.Item id="groom">
        <Accordion.Header id="groom">신랑 계좌</Accordion.Header>
        <Accordion.Panel id="groom">
          <p>카카오뱅크 3333-12-1234567</p>
        </Accordion.Panel>
      </Accordion.Item>

      <Accordion.Item id="bride">
        <Accordion.Header id="bride">신부 계좌</Accordion.Header>
        <Accordion.Panel id="bride">
          <p>국민은행 123-45-67890</p>
        </Accordion.Panel>
      </Accordion.Item>
    </Accordion>
  )
}
```

---

### 4. 성능 최적화 패턴

#### **Virtual Scrolling (대용량 리스트)**

```bash
yarn add react-window
```

```typescript
// components/VirtualList.tsx
import { FixedSizeList } from 'react-window'

interface Item {
  id: number
  title: string
}

interface VirtualListProps {
  items: Item[]
}

function VirtualList({ items }: VirtualListProps) {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
    <div style={style}>
      {items[index].title}
    </div>
  )

  return (
    <FixedSizeList
      height={600} // 보여질 영역 높이
      itemCount={items.length}
      itemSize={50} // 각 아이템 높이
      width="100%"
    >
      {Row}
    </FixedSizeList>
  )
}

export default VirtualList
```

**효과:**
- 10,000개 아이템도 부드럽게 스크롤
- 화면에 보이는 것만 렌더링

#### **Code Splitting (지연 로딩)**

```typescript
// App.tsx
import { lazy, Suspense } from 'react'

// 지연 로딩할 컴포넌트
const ImageGallery = lazy(() => import('@/components/sections/ImageGallery'))
const Map = lazy(() => import('@/components/sections/Map'))

function App() {
  return (
    <div>
      <Heading />
      <Video />
      
      {/* ImageGallery는 필요할 때만 로드 */}
      <Suspense fallback={<div>갤러리 로딩 중...</div>}>
        <ImageGallery images={images} />
      </Suspense>
      
      {/* Map도 필요할 때만 로드 */}
      <Suspense fallback={<div>지도 로딩 중...</div>}>
        <Map location={location} />
      </Suspense>
    </div>
  )
}
```

**효과:**
- 초기 번들 사이즈 감소
- 필요한 코드만 다운로드

---

## 학습 정리

### 프로젝트 체크리스트

#### **환경 설정**
- [ ] Yarn Berry (PnP) 설정 완료
- [ ] TypeScript 설정 완료
- [ ] ESLint + Prettier 설정 완료
- [ ] 경로 별칭 (Alias) 설정 완료
- [ ] SCSS 설정 완료

#### **기능 구현**
- [ ] JSON Server로 Mock API 구축
- [ ] 청첩장 데이터 페칭
- [ ] 인트로 동영상 구현
- [ ] 이미지 갤러리 (Swiper) 구현
- [ ] 캘린더 (react-day-picker) 구현
- [ ] 지도 (Kakao Map) 구현
- [ ] 연락처 및 계좌정보 구현
- [ ] 카카오톡 공유하기 구현
- [ ] 참석 여부 등록 구현

#### **최적화**
- [ ] 폰트 최적화 (WOFF2, Subset, Preload)
- [ ] 이미지 최적화 (압축, WebP, Lazy Loading)
- [ ] 동영상 최적화 (압축, WebM)
- [ ] React.memo로 불필요한 렌더링 방지
- [ ] useCallback으로 함수 캐싱
- [ ] Code Splitting 적용

#### **UX 개선**
- [ ] Loading 상태 처리 (Suspense)
- [ ] Error 처리 (ErrorBoundary)
- [ ] 모달 구현 (Context API)
- [ ] Fade In 애니메이션 구현
- [ ] 반응형 디자인 적용

---

### 핵심 개념 정리

#### **1. React 기본**

```typescript
// 컴포넌트
function MyComponent({ prop }: { prop: string }) {
  return <div>{prop}</div>
}

// 상태 관리
const [state, setState] = useState(initialValue)

// 부수 효과
useEffect(() => {
  // 실행할 코드
  return () => {
    // 클린업
  }
}, [dependencies])

// 메모이제이션
const memoizedValue = useMemo(() => compute(), [deps])
const memoizedCallback = useCallback(() => {}, [deps])
const MemoizedComponent = React.memo(Component)
```

#### **2. 최적화 핵심 원칙**

```
1. 측정 먼저 (Lighthouse, React DevTools)
2. 필요한 것만 최적화 (Premature Optimization is Evil)
3. 사용자 경험 우선 (Performance ≠ User Experience)
4. 점진적 개선 (작은 개선의 누적)
```

#### **3. 성능 지표**

| 지표 | 의미 | 목표 |
|-----|------|------|
| **FCP** | 첫 콘텐츠 표시 시간 | < 1.8s |
| **LCP** | 주요 콘텐츠 표시 시간 | < 2.5s |
| **TTI** | 상호작용 가능 시간 | < 3.8s |
| **TBT** | 총 차단 시간 | < 200ms |
| **CLS** | 레이아웃 변경 | < 0.1 |

#### **4. 번들 사이즈 최적화**

```bash
# 번들 분석
yarn add -D webpack-bundle-analyzer

# package.json에 추가
{
  "scripts": {
    "analyze": "source-map-explorer 'build/static/js/*.js'"
  }
}

# 실행
yarn build
yarn analyze
```

---

### 다음 학습 방향

#### **프로젝트 2: 카드사 사이트**
- 번들 사이즈 다이어트
- 효율적인 폼 처리
- 유저 친화적 UI/UX

#### **프로젝트 3: 여행 커머스**
- 첫 페이지 렌더링 최적화
- 대용량 리스트 처리
- 애니메이션 최적화
- SEO 최적화

#### **프로젝트 4: 자산 관리 (NextJS)**
- SSR 환경 최적화
- 로그 시스템 구축
- 고급 에러 핸들링

---

### 유용한 리소스

#### **공식 문서**
- React: https://react.dev/
- TypeScript: https://www.typescriptlang.org/
- Yarn Berry: https://yarnpkg.com/
- React Query: https://tanstack.com/query/

#### **최적화 도구**
- Lighthouse: Chrome DevTools
- React DevTools: Chrome Extension
- Squoosh: https://squoosh.app/
- Cloudinary: https://cloudinary.com/

#### **학습 자료**
- MDN Web Docs: https://developer.mozilla.org/
- Web.dev: https://web.dev/
- React Patterns: https://reactpatterns.com/

---

### 프로젝트 실행 가이드

```bash
# 의존성 설치
yarn install

# JSON Server 실행 (터미널 1)
yarn server

# 개발 서버 실행 (터미널 2)
yarn start
# 프로덕션 빌드
yarn build

# 빌드 결과물 분석
yarn analyze

# 타입 체크
yarn tsc --noEmit

# 린트 검사
yarn eslint src/

# 포맷팅
yarn prettier --write "src/**/*.{ts,tsx,scss}"
```

---

### 트러블슈팅 가이드

#### **문제 1: Yarn Berry PnP 에러**

**증상:**
```
Error: Cannot find module 'react'
```

**해결:**
```bash
# 1. SDK 재설치
yarn dlx @yarnpkg/sdks vscode

# 2. VSCode TypeScript 버전 선택
# Ctrl+Shift+P → "TypeScript: Select TypeScript Version"
# → "Use Workspace Version"

# 3. VSCode 재시작

# 4. 그래도 안 되면 캐시 삭제
rm -rf .yarn/cache
yarn install
```

#### **문제 2: ESLint/Prettier 충돌**

**증상:**
```
Delete `␍` prettier/prettier
```

**해결:**
```json
// .prettierrc.json
{
  "endOfLine": "auto" // lf 대신 auto로 변경
}
```

#### **문제 3: CORS 에러**

**증상:**
```
Access to fetch at 'http://localhost:8888/wedding' from origin 
'http://localhost:3000' has been blocked by CORS policy
```

**해결:**
```bash
# JSON Server에 CORS 미들웨어 추가
json-server --watch db.json --port 8888 --middlewares ./cors.js
```

```javascript
// cors.js
module.exports = (req, res, next) => {
  res.header('Access-Control-Allow-Origin', '*')
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, PATCH')
  res.header('Access-Control-Allow-Headers', 'Content-Type')
  next()
}
```

#### **문제 4: 폰트가 로드되지 않음**

**증상:**
- 폰트가 적용되지 않거나 깜빡임

**해결:**
```scss
// ❌ 잘못된 경로
@font-face {
  font-family: 'CustomFont';
  src: url('./fonts/custom.woff2'); // 상대 경로
}

// ✅ 올바른 경로
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2'); // public 폴더 기준 절대 경로
}
```

**public 폴더 구조:**
```
public/
├── fonts/
│   ├── CustomFont-Regular.woff2
│   └── CustomFont-Bold.woff2
├── images/
└── videos/
```

#### **문제 5: 이미지가 너무 느리게 로드됨**

**해결 방법:**

1. **이미지 압축**
```bash
# Squoosh로 압축하거나 CLI 도구 사용
npm install -g sharp-cli

# 이미지 리사이징 및 압축
sharp -i input.jpg -o output.webp --resize 800 --format webp --quality 80
```

2. **Lazy Loading 적용**
```typescript
<img 
  src="image.jpg" 
  alt="Description"
  loading="lazy" // 네이티브 lazy loading
/>
```

3. **Placeholder 추가**
```typescript
// Progressive Image Loading
function ProgressiveImage({ src, placeholder }: any) {
  const [imgSrc, setImgSrc] = useState(placeholder)

  useEffect(() => {
    const img = new Image()
    img.src = src
    img.onload = () => setImgSrc(src)
  }, [src])

  return (
    <img 
      src={imgSrc} 
      alt="" 
      style={{ filter: imgSrc === placeholder ? 'blur(10px)' : 'none' }}
    />
  )
}
```

#### **문제 6: 모바일에서 동영상 자동재생 안 됨**

**증상:**
- iOS Safari에서 autoPlay가 작동하지 않음

**해결:**
```typescript
<video
  autoPlay
  muted // 필수! iOS는 음소거 상태에서만 자동재생 허용
  playsInline // 필수! 전체화면 방지
>
  <source src="video.mp4" type="video/mp4" />
</video>
```

#### **문제 7: Kakao Map이 표시되지 않음**

**증상:**
- 지도가 회색 화면으로 표시

**해결:**

1. **App Key 확인**
```typescript
// ❌ 잘못된 방법
<script src="//dapi.kakao.com/v2/maps/sdk.js?appkey=YOUR_KEY"></script>

// ✅ 올바른 방법 (autoload=false 추가)
<script src="//dapi.kakao.com/v2/maps/sdk.js?appkey=YOUR_KEY&autoload=false"></script>
```

2. **동적 로딩**
```typescript
useEffect(() => {
  const script = document.createElement('script')
  script.src = `//dapi.kakao.com/v2/maps/sdk.js?appkey=${APP_KEY}&autoload=false`
  script.async = true
  document.head.appendChild(script)

  script.onload = () => {
    window.kakao.maps.load(() => {
      // 지도 초기화
    })
  }

  return () => {
    document.head.removeChild(script)
  }
}, [])
```

3. **도메인 등록**
- Kakao Developers에서 플랫폼 추가
- Web 플랫폼에 `http://localhost:3000` 등록

---

### 고급 최적화 기법

#### **1. Tree Shaking 최적화**

**lodash 예시:**

```typescript
// ❌ 전체 라이브러리 import (큰 번들 사이즈)
import _ from 'lodash'
_.debounce(fn, 300)

// ✅ 필요한 함수만 import
import debounce from 'lodash/debounce'
debounce(fn, 300)

// ✅ lodash-es 사용 (ES Module)
import { debounce } from 'lodash-es'
```

**date-fns 예시:**

```typescript
// ❌ 전체 import
import * as dateFns from 'date-fns'

// ✅ 필요한 함수만 import
import { format, addDays } from 'date-fns'
```

#### **2. 번들 사이즈 줄이기**

**불필요한 의존성 제거:**

```bash
# 번들에 포함된 패키지 확인
yarn why package-name

# 사용하지 않는 패키지 제거
yarn remove unused-package
```

**동적 import 활용:**

```typescript
// components/HeavyComponent.tsx
export default function HeavyComponent() {
  // 무거운 컴포넌트
}

// App.tsx
function App() {
  const [showHeavy, setShowHeavy] = useState(false)

  const loadHeavyComponent = async () => {
    const { default: HeavyComponent } = await import('./components/HeavyComponent')
    // 컴포넌트 사용
  }

  return (
    <button onClick={loadHeavyComponent}>
      Load Heavy Component
    </button>
  )
}
```

#### **3. 이미지 스프라이트**

**여러 아이콘을 하나의 이미지로:**

```scss
// 아이콘 스프라이트
.icon {
  background: url('/images/sprite.png') no-repeat;
  width: 24px;
  height: 24px;
}

.icon-home {
  background-position: 0 0;
}

.icon-search {
  background-position: -24px 0;
}

.icon-user {
  background-position: -48px 0;
}
```

**또는 SVG 스프라이트:**

```html
<!-- public/sprite.svg -->
<svg xmlns="http://www.w3.org/2000/svg">
  <symbol id="icon-home" viewBox="0 0 24 24">
    <path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/>
  </symbol>
  <symbol id="icon-search" viewBox="0 0 24 24">
    <path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/>
  </symbol>
</svg>
```

```typescript
// 사용
function Icon({ name }: { name: string }) {
  return (
    <svg width="24" height="24">
      <use href={`/sprite.svg#icon-${name}`} />
    </svg>
  )
}
```

#### **4. Service Worker로 캐싱**

```typescript
// src/serviceWorkerRegistration.ts
export function register() {
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker
        .register('/service-worker.js')
        .then((registration) => {
          console.log('SW registered:', registration)
        })
        .catch((error) => {
          console.log('SW registration failed:', error)
        })
    })
  }
}
```

```javascript
// public/service-worker.js
const CACHE_NAME = 'wedding-v1'
const urlsToCache = [
  '/',
  '/static/css/main.css',
  '/static/js/main.js',
  '/fonts/CustomFont.woff2',
]

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(urlsToCache)
    })
  )
})

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request)
    })
  )
})
```

#### **5. Web Workers로 무거운 작업 분리**

```typescript
// workers/imageProcessor.worker.ts
self.addEventListener('message', (e) => {
  const { imageData } = e.data
  
  // 무거운 이미지 처리
  const processed = processImage(imageData)
  
  self.postMessage({ processed })
})

function processImage(data: any) {
  // 복잡한 이미지 처리 로직
  return data
}
```

```typescript
// 사용
function ImageProcessor() {
  useEffect(() => {
    const worker = new Worker(new URL('./workers/imageProcessor.worker.ts', import.meta.url))
    
    worker.postMessage({ imageData: data })
    
    worker.onmessage = (e) => {
      console.log('Processed:', e.data.processed)
    }
    
    return () => worker.terminate()
  }, [])
}
```

---

### 실전 패턴 모음

#### **1. Debounce/Throttle 패턴**

```typescript
// hooks/useDebounce.ts
import { useEffect, useState } from 'react'

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value)

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value)
    }, delay)

    return () => {
      clearTimeout(handler)
    }
  }, [value, delay])

  return debouncedValue
}
```

**사용 예시:**

```typescript
function SearchBox() {
  const [searchTerm, setSearchTerm] = useState('')
  const debouncedSearchTerm = useDebounce(searchTerm, 500)

  useEffect(() => {
    if (debouncedSearchTerm) {
      // API 호출 (500ms 후에 한 번만)
      fetch(`/api/search?q=${debouncedSearchTerm}`)
    }
  }, [debouncedSearchTerm])

  return (
    <input
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="검색..."
    />
  )
}
```

#### **2. Optimistic Update 패턴**

```typescript
// 낙관적 업데이트: UI를 먼저 업데이트하고 서버 응답 대기
function AttendButton({ weddingId }: { weddingId: number }) {
  const queryClient = useQueryClient()

  const { mutate } = useMutation({
    mutationFn: (attendCount: number) => {
      return fetch(`/api/wedding/${weddingId}`, {
        method: 'PATCH',
        body: JSON.stringify({ attendCount }),
      })
    },
    onMutate: async (newCount) => {
      // 기존 쿼리 취소
      await queryClient.cancelQueries(['wedding', weddingId])

      // 이전 데이터 백업
      const previousData = queryClient.getQueryData(['wedding', weddingId])

      // 낙관적 업데이트 (UI 즉시 반영)
      queryClient.setQueryData(['wedding', weddingId], (old: any) => ({
        ...old,
        attendCount: newCount,
      }))

      return { previousData }
    },
    onError: (err, newCount, context) => {
      // 에러 시 이전 데이터로 복구
      queryClient.setQueryData(['wedding', weddingId], context?.previousData)
    },
    onSettled: () => {
      // 최종적으로 서버 데이터로 동기화
      queryClient.invalidateQueries(['wedding', weddingId])
    },
  })

  return <button onClick={() => mutate(10)}>참석하기</button>
}
```

#### **3. Skeleton Screen 패턴**

```typescript
// components/shared/Skeleton.tsx
import styles from './Skeleton.module.scss'

interface SkeletonProps {
  width?: string | number
  height?: string | number
  variant?: 'text' | 'circular' | 'rectangular'
}

function Skeleton({ width, height, variant = 'text' }: SkeletonProps) {
  return (
    <div
      className={`${styles.skeleton} ${styles[variant]}`}
      style={{ width, height }}
    />
  )
}

export default Skeleton
```

```scss
// Skeleton.module.scss
.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: loading 1.5s infinite;
}

@keyframes loading {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

.text {
  border-radius: 4px;
  height: 1em;
}

.circular {
  border-radius: 50%;
}

.rectangular {
  border-radius: 4px;
}
```

**사용 예시:**

```typescript
function WeddingCardSkeleton() {
  return (
    <div>
      <Skeleton variant="rectangular" width="100%" height={200} />
      <Skeleton variant="text" width="80%" />
      <Skeleton variant="text" width="60%" />
    </div>
  )
}

function WeddingList() {
  const { data, isLoading } = useWedding()

  if (isLoading) {
    return (
      <>
        <WeddingCardSkeleton />
        <WeddingCardSkeleton />
        <WeddingCardSkeleton />
      </>
    )
  }

  return <div>{/* 실제 데이터 */}</div>
}
```

#### **4. Portal 패턴**

```typescript
// components/shared/Portal.tsx
import { ReactNode, useEffect, useState } from 'react'
import { createPortal } from 'react-dom'

interface PortalProps {
  children: ReactNode
  containerId?: string
}

function Portal({ children, containerId = 'portal-root' }: PortalProps) {
  const [container, setContainer] = useState<HTMLElement | null>(null)

  useEffect(() => {
    let element = document.getElementById(containerId)

    if (!element) {
      element = document.createElement('div')
      element.id = containerId
      document.body.appendChild(element)
    }

    setContainer(element)

    return () => {
      if (element && element.childNodes.length === 0) {
        document.body.removeChild(element)
      }
    }
  }, [containerId])

  if (!container) return null

  return createPortal(children, container)
}

export default Portal
```

**사용 예시:**

```typescript
function Modal({ isOpen, onClose, children }: any) {
  if (!isOpen) return null

  return (
    <Portal>
      <div className="modal-overlay" onClick={onClose}>
        <div className="modal-content" onClick={(e) => e.stopPropagation()}>
          {children}
        </div>
      </div>
    </Portal>
  )
}
```

#### **5. Compound Pattern (고급)**

```typescript
// components/Card/index.tsx
import { createContext, useContext, ReactNode } from 'react'

// Context
const CardContext = createContext<{ variant: 'default' | 'elevated' }>({ 
  variant: 'default' 
})

// Main Component
function Card({ 
  children, 
  variant = 'default' 
}: { 
  children: ReactNode
  variant?: 'default' | 'elevated'
}) {
  return (
    <CardContext.Provider value={{ variant }}>
      <div className={`card card--${variant}`}>
        {children}
      </div>
    </CardContext.Provider>
  )
}

// Sub Components
function CardHeader({ children }: { children: ReactNode }) {
  const { variant } = useContext(CardContext)
  return <div className={`card-header card-header--${variant}`}>{children}</div>
}

function CardBody({ children }: { children: ReactNode }) {
  return <div className="card-body">{children}</div>
}

function CardFooter({ children }: { children: ReactNode }) {
  return <div className="card-footer">{children}</div>
}

// Export
Card.Header = CardHeader
Card.Body = CardBody
Card.Footer = CardFooter

export default Card
```

**사용:**

```typescript
<Card variant="elevated">
  <Card.Header>
    <h2>제목</h2>
  </Card.Header>
  <Card.Body>
    <p>내용</p>
  </Card.Body>
  <Card.Footer>
    <button>확인</button>
  </Card.Footer>
</Card>
```

---

### 배포 가이드

#### **1. Netlify 배포**

```bash
# 1. 프로젝트 빌드
yarn build

# 2. Netlify CLI 설치
npm install -g netlify-cli

# 3. Netlify 로그인
netlify login

# 4. 배포
netlify deploy --prod --dir=build
```

**netlify.toml 설정:**

```toml
[build]
  command = "yarn build"
  publish = "build"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/static/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

#### **2. Vercel 배포**

```bash
# 1. Vercel CLI 설치
npm install -g vercel

# 2. 배포
vercel --prod
```

**vercel.json 설정:**

```json
{
  "buildCommand": "yarn build",
  "outputDirectory": "build",
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ],
  "headers": [
    {
      "source": "/static/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

#### **3. GitHub Pages 배포**

```bash
# gh-pages 패키지 설치
yarn add -D gh-pages
```

**package.json 수정:**

```json
{
  "homepage": "https://yourusername.github.io/wedding",
  "scripts": {
    "predeploy": "yarn build",
    "deploy": "gh-pages -d build"
  }
}
```

```bash
# 배포
yarn deploy
```

#### **4. 환경 변수 설정**

**.env.local 파일:**

```env
REACT_APP_API_URL=https://api.yourdomain.com
REACT_APP_KAKAO_APP_KEY=your_kakao_app_key
REACT_APP_GOOGLE_ANALYTICS_ID=UA-XXXXXXXXX-X
```

**사용:**

```typescript
const API_URL = process.env.REACT_APP_API_URL
const KAKAO_KEY = process.env.REACT_APP_KAKAO_APP_KEY
```

**주의사항:**
- `REACT_APP_` 접두사 필수
- `.env.local`은 git에 커밋하지 않기
- 배포 플랫폼에서 환경 변수 별도 설정

---

### 성능 모니터링

#### **1. Google Analytics 설정**

```bash
yarn add react-ga4
```

```typescript
// utils/analytics.ts
import ReactGA from 'react-ga4'

export function initGA() {
  const measurementId = process.env.REACT_APP_GA_MEASUREMENT_ID
  if (measurementId) {
    ReactGA.initialize(measurementId)
  }
}

export function logPageView(path: string) {
  ReactGA.send({ hitType: 'pageview', page: path })
}

export function logEvent(category: string, action: string, label?: string) {
  ReactGA.event({
    category,
    action,
    label,
  })
}
```

**App.tsx에서 사용:**

```typescript
import { useEffect } from 'react'
import { initGA, logPageView } from './utils/analytics'

function App() {
  useEffect(() => {
    initGA()
    logPageView(window.location.pathname)
  }, [])

  return <div>{/* 컴포넌트 */}</div>
}
```

**이벤트 추적:**

```typescript
function AttendButton() {
  const handleClick = () => {
    logEvent('User', 'Click', 'Attend Button')
    // 참석 로직
  }

  return <button onClick={handleClick}>참석하기</button>
}
```

#### **2. Sentry 에러 추적**

```bash
yarn add @sentry/react
```

```typescript
// index.tsx
import * as Sentry from '@sentry/react'

Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
})

root.render(
  <Sentry.ErrorBoundary fallback={<ErrorFallback />}>
    <App />
  </Sentry.ErrorBoundary>
)
```

#### **3. Web Vitals 측정**

```typescript
// reportWebVitals.ts
import { ReportHandler } from 'web-vitals'

const reportWebVitals = (onPerfEntry?: ReportHandler) => {
  if (onPerfEntry && onPerfEntry instanceof Function) {
    import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
      getCLS(onPerfEntry)
      getFID(onPerfEntry)
      getFCP(onPerfEntry)
      getLCP(onPerfEntry)
      getTTFB(onPerfEntry)
    })
  }
}

export default reportWebVitals
```

```typescript
// index.tsx
import reportWebVitals from './reportWebVitals'

reportWebVitals((metric) => {
  console.log(metric)
  // Google Analytics로 전송
  ReactGA.event({
    category: 'Web Vitals',
    action: metric.name,
    value: Math.round(metric.value),
    label: metric.id,
    nonInteraction: true,
  })
})
```

---

### 마무리 체크리스트

#### **코드 품질**
- [ ] TypeScript 타입 에러 없음
- [ ] ESLint 경고 없음
- [ ] Prettier 포맷팅 완료
- [ ] 불필요한 console.log 제거
- [ ] 주석 및 문서화 완료

#### **성능**
- [ ] Lighthouse 점수 90+ (Performance)
- [ ] 이미지 최적화 완료 (WebP, 압축)
- [ ] 폰트 최적화 완료 (WOFF2, Subset, Preload)
- [ ] 동영상 최적화 완료 (압축, WebM)
- [ ] Code Splitting 적용
- [ ] Lazy Loading 적용

#### **사용자 경험**
- [ ] 로딩 상태 처리 (Suspense)
- [ ] 에러 상태 처리 (ErrorBoundary)
- [ ] 모바일 반응형 완료
- [ ] 터치 제스처 지원
- [ ] 접근성 (a11y) 검증

#### **배포**
- [ ] 환경 변수 설정 완료
- [ ] 프로덕션 빌드 테스트
- [ ] 배포 플랫폼 선택 및 설정
- [ ] 도메인 연결 (선택)
- [ ] SSL 인증서 설정

#### **모니터링**
- [ ] Google Analytics 설정
- [ ] 에러 추적 도구 설정 (Sentry 등)
- [ ] Web Vitals 측정

---

### 추가 학습 자료

#### **React 심화**
- **React Docs (New)**: https://react.dev/learn
- **React Patterns**: https://reactpatterns.com/
- **React TypeScript Cheatsheet**: https://react-typescript-cheatsheet.netlify.app/

#### **성능 최적화**
- **Web.dev - Performance**: https://web.dev/performance/
- **MDN - Performance**: https://developer.mozilla.org/en-US/docs/Web/Performance
- **Chrome DevTools**: https://developer.chrome.com/docs/devtools/

#### **디자인 패턴**
- **Refactoring Guru**: https://refactoring.guru/design-patterns
- **Patterns.dev**: https://www.patterns.dev/

#### **도구 및 라이브러리**
- **React Query**: https://tanstack.com/query/latest
- **React Hook Form**: https://react-hook-form.com/
- **Tailwind CSS**: https://tailwindcss.com/
- **Framer Motion**: https://www.framer.com/motion/

---

### 프로젝트 확장 아이디어

#### **기능 추가**
1. **방명록 기능**
   - 축하 메시지 작성 및 조회
   - 실시간 업데이트

2. **사진 업로드**
   - 게스트가 직접 사진 업로드
   - 관리자 승인 시스템

3. **초대장 커스터마이징**
   - 테마 선택 (색상, 폰트)
   - 레이아웃 변경

4. **QR 코드 생성**
   - 청첩장 링크를 QR 코드로 변환
   - 인쇄용 PDF 생성

5. **음악 재생**
   - 배경 음악 자동 재생
   - 재생/정지 컨트롤

#### **고급 최적화**
1. **PWA (Progressive Web App)**
   - 오프라인 지원
   - 홈 화면 추가

2. **Internationalization (i18n)**
   - 다국어 지원 (한국어, 영어)

3. **Dark Mode**
   - 다크 모드 토글

4. **A/B Testing**
   - 다양한 레이아웃 테스트

---

이 README는 Wedding 프로젝트의 완전한 학습 가이드입니다. 단계별로 따라하면서 실무 수준의 React 개발 능력과 최적화 기법을 익힐 수 있습니다. 각 섹션의 코드를 직접 작성해보고, 문제가 발생하면 트러블슈팅 가이드를 참고하세요. 

**행운을 빕니다! 🎉**