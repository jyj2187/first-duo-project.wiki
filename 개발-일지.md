### 22.08.02

- 첫 작성
- Posts Entity, Repository, Controller, Dto 작성
- 배운 점 :
    - @Setter를 사용하지 않는 원칙을 지킬 수 있었다.
        - 데이터에 직접 변조를 방지한다.
        - Dto에서 Entity로 매핑해주는 주는 로직 구현.
        - Entity Class에 Update 메서드를 작성.
    - Mapper를 사용하는 대신에 Dto에 Posts 객체 생성자(@Builder)를 만듦으로써 기능과 역할을 분리할 수 있었다.

---

### 22.08.06

- Done:
    - [x] Update, Delete 핸들러 메서드 완성
    - [x] Service 클래스
    - [x] 테스트
    - [x] 템플릿
    - DB 연동

---

### 22.08.07

- Done:
    - [x] Member 엔티티 생성, Posts와 매핑
    - [x] DTO Validation 추가

---

### 22.08.10

- Done
    - 타임리프 로그인 if문 (https://cornarong.tistory.com/73)
    - [x] 시큐리티 기능 구현
    - [x] 예외 처리
    - [x] 다대다 매핑 -> Tag
    - [x] 우선순위 목록화

---

### 22.08.13

- Done
    - [x] 현재 MemberSaveRequestDto의 Password인코딩 과정이 복잡하다. 개선필요
    - 에러메시지 팝업으로 반환하고 리다이렉트 구현
    - 예외처리는 발견할때마다 추가
    - [x] Controller 리팩토링
    - API 컨트롤러를 만들어서 JSON 형식으로 내보내기
    - 페이지네이션

---

### 22.08.14

- Done:
  - 파일 업로드 기능
    - 파일은 이미지 경로를 따로 쏴줘야 한다.
  - MemberService, MemberController, Member 템플릿 메서드 추가 및 수정

- 소감
  - 강 : 할 수 있는 것부터 하고 못 하는 것은 따로 공부해야겠다. 
  - 정 : 할 수 있는 건 다 해서 이제 뭐해야 되지? <- 열정이 부족한가? 

---

### 22.08.15 대한민국만세

- Done
  - 게시판 모범 사례 분석(네이버 카페 등등)
  - 글 작성, 회원가입시 유효성 메시지 템플릿 출력
  - Post,Member Response Dto생성 및 API 컨트롤러 생성

---
### 22.08.17 
- Done
  - 글 분류(카테고리를 가장한) 구현
  - 페이지네이션 구현
    - Pageable과 PageRequest에 대한 탐구中
---
### 22.08.20
- Done
  - 댓글 기능 구현

- TODO
  - 대댓글
  - 지금까지 했던 것 리뷰 및 정리

- 소감
  - 강 : CRUD는 쉽다. 라고 생각했지만 DTO의 생성자를 만들어야 된다는 것도 몰랐다. 기본에 충실해야 한다.
  - 정 : 자바의 기본에 대한 지속적인 숙지. 