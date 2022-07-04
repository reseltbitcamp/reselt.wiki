# 1. Node.js 설치
1. [Node.js 홈페이지](https://nodejs.org/ko/)에서 LTS 버전 다운로드 및 설치
2. 설치시 'Automatically install the necessary tools...' 체크 하고 설치 완료
3. (옵션) 터미널에서 `node -v` `npm -v` 커맨드로 정상 설치 확인

# 2. TailwindCSS CLI 설치
1. 터미널 실행 후 프로젝트 위치로 이동 (cd ../..)
2. `npm install -D tailwindcss` 입력하여 설치

# 3. 실행방법
CLI 방법은 JSP파일 내 TailwindCSS 클래스 추가/수정/삭제시 반드시 컴파일 해주어야 한다.
* 저장시 자동 컴파일: `npm run watch`
* 수동 컴파일: `npm run build`