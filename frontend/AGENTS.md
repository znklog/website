# 프론트엔드 지침

## 기술 구성

- 이 폴더는 Astro 7 기반 웹 프론트엔드다.
- JavaScript 런타임은 저장소 루트 `mise.toml`에 지정된 Node.js 26을 사용한다.
- 별도 요청이 없으면 정적 사이트로 구현하고 `astro.config.mjs`의 `output: 'static'` 설정을 유지한다.

## 개발 및 빌드

- 의존성은 이 폴더의 `package.json`에서 관리한다.
- 로컬 개발은 `npm run dev`, 배포 빌드는 `npm run build`, 빌드 결과 확인은 `npm run preview`를 사용한다.
- Cloudflare Pages 배포를 고려해 빌드 결과물은 `dist/`에 생성한다.
- 서버 렌더링이나 Cloudflare 런타임 기능이 실제로 필요해지면 적절한 어댑터와 배포 설정을 추가하고, 정적 배포 설정과 함께 검토한다.

## 보안과 구조

- 브라우저로 전달되는 코드와 환경 변수에 API 키, 토큰 등 비밀 값을 넣지 않는다. 비밀 값이 필요한 처리는 `backend/` API를 사용한다.
- 페이지는 `src/pages/`에 두고, 공통 UI나 스타일은 필요가 생길 때 작은 단위로 분리한다.
- 루트 `AGENTS.md`의 모노레포 공통 지침도 함께 따른다.
