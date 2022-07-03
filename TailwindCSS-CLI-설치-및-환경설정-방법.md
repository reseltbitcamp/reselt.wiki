# 1. Node.js 설치
1. [Node.js 홈페이지](https://nodejs.org/ko/)에서 LTS 버전 다운로드 및 설치
2. 설치시 'Automatically install the necessary tools...' 체크 하고 설치 완료
3. (옵션) 터미널에서 `node -v` `npm -v` 커맨드로 정상 설치 확인

# 2. TailwindCSS CLI 설치
1. 터미널 실행 후 프로젝트 위치로 이동 (cd ../..)
2. TailwindCSS CLI 설치:
    1. `npm install -D tailwindcss` 입력
    2. `npx tailwindcss init` 입력
    3. root 디렉토리에 생성된 `tailwind.config.js` 파일에 하기 코드 삽입
        ```
        /** @type {import('tailwindcss').Config} */
        module.exports = {
          content: ["./src/**/*.{html,js,jsp}"],
          theme: {
            fontFamily: {
          'notoSans': ['Noto Sans KR', 'sans-serif'],
            },
            extend: {},
          },
          plugins: [],
        }
        ```