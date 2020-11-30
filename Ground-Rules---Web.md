
## Web
### 공통
- eslint : 국룰 airbnb
- 변수명은 길어도 무방(Camel case)
- promise then X, async await O
- 트러블슈팅 (디버깅 문서화)
    - 디버깅에 2시간 이상 걸릴시 문서화
- export시 먼저 변수 선언 후 export
- class vs function => function

### BE
- 파일명은 kebab-case로 관리
- arrow function
- error 미들웨어로 처리 (custom)

### FE
- vue 파일은 PascalCase로 관리
   - template 내에서 사용할 때는 kebab-case로 사용
- 스크립트 파일은 kebab-case로 관리
- vue script 객체 내부의 메소드 선언은 ES6의 축약 메소드를 사용
- 기본 함수 선언은 arrow function을 사용