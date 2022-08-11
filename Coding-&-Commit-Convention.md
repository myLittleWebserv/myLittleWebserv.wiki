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

## 커밋 컨벤션
- FEAT : 새로운 기능
- FIX : 알려진 에러에 대한 수정
- REFACTOR : 코드의 리팩토링
- REARRANGE : 파일 및 폴더 구조의 조정
- STYLE : 줄바꿈, 띄어쓰기 등 겉보기 요소만 변경
- 풀 리퀘스트 머지하기 전에 같이 코드리뷰 세션이 있으면 좋겠습니다.
- 브랜치는 클래스단위로 판다.
- test 브랜치를 둔 후, 작업이 완료된 클래스들은 test 브랜치로 merge.
- test 완료 후 main으로 merge. 


