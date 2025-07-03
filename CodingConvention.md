# Coding Convention

## Naming Convention

- 클래스 및 인터페이스: 파스칼 케이스(PascalCase)를 사용. (예: MainActivity, UserRepository)

- 메서드 및 변수: 카멜 케이스(camelCase)를 사용. (예: onCreate, userName)

- 패키지명 : 소문자를 사용함. (예: apikeys)

- 상수(Constants): 모두 대문자로 표기하고 단어 사이에 언더스코어(_)를 사용함. (예: MAX_ITEM_COUNT, API_KEY)

- 레이아웃 ID: snake_case를 사용하며, 뷰의 종류를 접두사로 붙이는 것을 사용함. (예: tv_title, btn_submit)

- 하드코딩된 문자열 피하기: 모든 텍스트는 strings.xml에 정의하여 사용함. (예: android:text="@string/hello_world" 대신 android:text="Hello World!"는 지양)

- 색상 및 스타일: colors.xml과 styles.xml에 정의하여 사용함.



##  Resource File Convention 파일 컨벤션

### Drawable :

- ic_ 접두사를 사용하여 아이콘을 나타냄. (예: ic_back)

- img_ 접두사를 사용하여 이미지를 나타냄. (예: img_background)


### Layout:

activity_, fragment_, item_, view_ 등의 접두사를 사용하여 용도를 명확히 할 것. (예: activity_main, fragment_detail, item_user)

값(Values) 파일:

colors.xml, strings.xml, dimens.xml, styles.xml, themes.xml 등 표준 이름 사용.

### 기타 권장 사항

- 항상 커밋 전에 코드 정렬할 것.

- 커밋 전에 빌드하여 정상 동작확인 할 것.

- 커밋 메시지: 의미 있고 명확하게 작성할 것. 어떤 변경 사항이 있었는지 한눈에 파악할 수 있도록 할 것 ( 하단에 추가 ) 

- 불필요한 import문, 주석 제거: 사용하지 않는 import 문과 주석은 항상 제거함.

- 의존성 관리: Gradle 파일에서 의존성 버전을 명시적으로 관리하고, 최신 버전으로 유지할 것.


## Commit message Convention

- feat: 새로운 기능(feature)을 추가했을 때 사용.
- fix: 버그(bug)를 수정했을 때 사용.
- docs: 문서 내용을 변경했을 때 사용. 주로 README.md 파일, 주석 사용시 씀.
- style: 코드의 동작에는 영향을 주지 않으면서 코드 스타일을 변경했을 때 사용, (들여쓰기, 세미콜론, 공백, 줄 바꿈 등이 해당)
- refactor: 코드를 리팩토링 했을 때 사용함, 기능의 변경 없이 코드의 구조를 개선하는 경우
- test: 테스트 코드(test code)를 작성하거나 수정했을 때 사용.
- chore: 빌드 시스템, 외부 라이브러리 설정, 패키지 관리 등 코드 자체보다는 프로젝트의 일반적인 작업(chore)과 관련된 변경 사항일 때 사용함.

##
-  커밋 메세지  ex)feat - 로그인 기능 구현
-  pr 제목 ex) [feat] 로그인 화면 구현