## 코딩 컨벤션
- 클래스 이름은 파스칼 케이스 ( class PascalCase )
- 변수 이름은 카멜 케이스 ( char carmelCase )
- 함수의 지역 변수 이름은 스네이크 케이스 ( char snake_case )
- 클래스 멤버 변수 앞에 언더바( int _var ), 항상 private
- 괄호는 K&R
- 들여쓰기는 스페이스 2개 (탭 아님)
- 중괄호는 한 줄만 있어도 열기
- 구조체(struct)는 특수한 사항(ex. 성능 문제)을 제외하고 사용하지 않는다.
- 매크로 상수와 enum값 대문자 ( enum MyBool { FALSE, TRUE } )
- 클래스 private, protected 멤버 함수 앞에는 _(언더바) 한 개 + 카멜 케이스 ( void _myFunc )
- 클래스 public 멤버 함수 카멜 케이스 ( void myInterface )
- 클래스 멤버 함수의 구현이 2줄 이상일 때, 클래스의 정의에서 밖으로 뺀다.
- 미리 협의된 단어만 줄여 쓸 수 있다.
- 합의된 축약어 : 

- 어떤 함수를 구현했으면 테스트를 작성한다.
- clang format 사용.

- 주석 : 한글로 작성, 줄단위 주석 가능, 메서드 내부 주석 가능. 암튼 다됨. 단, 본인이 생각할때 함수가 이해하기 힘들다 싶으면 자세하게 설명 해주기!


## 커밋 컨벤션
- FEAT : 새로운 기능
- FIX : 알려진 에러에 대한 수정
- REFACTOR : 코드의 리팩토링
- REARRANGE : 파일 및 폴더 구조의 조정
- STYLE : 줄바꿈, 띄어쓰기 등 겉보기 요소만 변경
- 브랜치는 클래스단위로 판다.
- test 브랜치를 둔 후, 작업이 완료된 클래스들은 test 브랜치로 merge.
- test 완료 후 main으로 merge.
- pull request는 test branch로.
- 본인 판단 하에 특정 기능이 구현 완료 되었다면, pull request.
- 풀리퀘 전 팀원의 코드 리뷰 필수.



