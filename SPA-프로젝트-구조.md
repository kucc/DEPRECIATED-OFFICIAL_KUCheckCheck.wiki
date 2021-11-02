> `KUCheckCheck` 프로젝트의 `src` 디렉토리에 대한 설명입니다.

- `index.js`: 프로젝트의 엔트리포인트입니다. Redux와 같이 전체적으로 사용되는 
- `App.js`: SPA 최상단 컴포너트로, 라우트와 관련된 처리를 합니다.
- `App.css`: 전역 스타일을 지정합니다. 주로 폰트 스타일을 정의합니다.
- `firebase.js`: 구글 파이어베이스의 서비스를 사용하기 위한 설정이 있습니다.
- `routes/`: `App.js`에서 정의된 라우트(Login, SignUp, ...) 컴포넌트들을 개발합니다.
  - `*/components/`: 해당 라우트에서만 사용되는 컴포넌트들을 개발합니다.
- `redux/`: 상태관리를 위한 Redux 디렉토리입니다.
- `components/`: 공통적으로 자주 사용되는 재사용 컴포넌트들을 개발합니다. 컴포넌트 이름이 길더라도 역할을 한번에 알 수 있도록 하는 것이 중요합니다. (ex. InputBoxWithLabel)
- `constants/`: 에러 메시지와 같은 const 데이터를 위한 디렉토리입니다. 파일명은 `UPPER_SNAKE_CASE.js` 형태로 작성합니다. (ex. `ERROR_MESSAGE.js`)