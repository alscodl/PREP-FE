# PREP | 창업 아이디어 검진 서비스

> 아이디어를 입력하면 시장성·실현 가능성·규제 및 지원 정보를 검토할 수 있도록 돕는 창업 아이디어 검진 서비스입니다.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/ko/docs/Web/JavaScript)

## 📌 프로젝트 소개

PREP은 창업 아이디어를 구체화하는 과정에서 필요한 검토 항목과 참고 정보를 한곳에서 확인할 수 있도록 기획한 웹 서비스입니다.

사용자가 아이디어를 입력하면 간편 검진과 정밀 검진 흐름을 통해 아이디어의 핵심 요소를 살펴보고, 분석 결과를 바탕으로 다음 단계의 의사결정을 돕는 것을 목표로 합니다.

## ✨ 주요 기능

- **아이디어 입력 및 검진 흐름**: 아이디어 정보를 입력하고 검진 유형에 따라 분석을 진행합니다.
- **분석 결과 확인**: 검진 요청 결과를 화면에서 확인할 수 있도록 구성합니다.
- **분석 API 연동**: 프론트엔드와 백엔드 간 요청·응답을 연결하고 결과 데이터에 맞춰 화면을 구성합니다.
- **결과 화면 구성**: 분석 단계와 결과 정보를 사용자가 이해하기 쉬운 형태로 제공합니다.

> 실제 제공 기능과 분석 항목은 백엔드 및 서비스 통합 상태에 따라 달라질 수 있습니다.

## 🛠️ 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | React 19, JavaScript |
| Build | Vite |
| Routing | React Router |
| Code Quality | Oxlint |
| API 연동 | JavaScript 기반 비동기 HTTP 요청 |

## 🧩 프로젝트 구조

```text
src/
├── api/          # API 요청 모듈
├── components/   # 공통 UI 컴포넌트
├── constants/    # 상수 및 설정
├── data/         # 화면 데이터
├── mock/         # 개발용 목업 데이터
├── pages/        # 페이지 단위 화면
├── types/        # 데이터 타입 관련 정의
└── utils/        # 공통 유틸리티
```

## 🚀 실행 방법

### 요구 사항
- Node.js
- npm

### 설치 및 실행

```bash
npm install
npm run dev
```

### 빌드 및 코드 검사

```bash
npm run build
npm run lint
```

## 👩‍💻 개발 기록

본 저장소는 PREP 서비스의 프론트엔드 코드입니다. 서비스 전체의 기술 구성 및 백엔드 실행 방법은 백엔드 저장소와 함께 확인해야 합니다.

## 🔒 환경 변수 및 보안

- 실제 API 주소와 비밀 값은 환경 변수로 관리합니다.
- 개인 키, 토큰, 비밀번호가 포함된 파일은 저장소에 커밋하지 않습니다.
- 배포 환경별 설정은 별도로 관리합니다.
