# 팀 원칙 및 규칙

- 팀규칙 / 페어규칙 정하기
  - 페어규칙
    - 페어규칙은 (1,1,1,1,1/ 2,2,1/ 2,3) 유동적으로 정한다
    - 페어할 때 집중을 잘하자 + 잘 쉬자
  - 팀규칙
    - Daily Meeting
      - 1인당 최대 2분 발언
      - 이슈관련, 공유할 것 등에 관한 이야기 (어디까지 했는지, 얼마나 남았는지 등)
      - 마감시간 준수 : 조정 필요 시 데일리 미팅에서 언급할 것
        - 기능 구현 완료의 기준 : TDD기반 개발
    - Code Review
      - 구현한 것에 대한 리뷰 요청을 2건이상 받으면 그때 공식적으로 리뷰를 한다
      - 오후 5시는 하던 일을 잠시 멈추고 코드 리뷰를 의식적으로 한다
    - Deploy
      - 가능한 자주 서버에 배포한다
- Github( 이슈관리, 브랜치 생성 원칙, 역할 분담 원칙, 온라인 코드리뷰 원칙 등 )
  - 이슈 관리
    - 백로그 생성은 함께 한다
      Project생성 단위를 어떻게 쪼개볼까?
      : Sprint 단위로 (1주) 쪼개자


# Code Convention
## Java

> [nextstep.camp](https://nextstep.camp)의 내용을 바탕으로 작성했습니다.

### 중요!! 🤔

_**`alt⌥ + command⌘ + L` 활용해서 기본 컨벤션 맞추기!!**_

_**`control⌃ + alt⌥ + O`로 import 최적화 하기!!**_

#### Naming Convention

- 자바는 낙타 표기법(Camel Case)를 따른다.

- 클래스명은 대문자로 시작, 변수 메소드는 소문자로 시작

- 클래스 이름 예 : Rectangle, LaundryList, StudentDirectory

- 변수 이름 예 : firstName, description, mediaController

- 메소드 이름 예 : getFirstName(), cancelOrder(), isDeleted()