# 22.08.17 (작성자 : 강도경)

- 카테고리  
Category 엔티티를 만들고 id와 글 타입정보를 가지게 했다.  
그리고 enum타입을 사용해서 공지, 일반글 등 분류를 넣었다.  
도중 카테고리에 대한 의문이 들었다.  
공지, 일반글 등에 대한 분류는 어찌보면 말머리에 가까웠고  
jpa를 통한 매핑을 이용한 카테고리는 정확하게는 게시판의 분류였다.  
그래서 지금 당장 하려했던 것은 

- 글 종류  
말머리와 같이 Post에 글 종류를 받기로 했다.  
조금 더 편하게 받기 위해서 Enum타입을 활용했다.  
어느 작성자라도 공지타입으로 글을 쓸 수 있다는 것이 문제였다.  
템플릿에서 권한에따라 공지자체를 선택할 수 없게 할 수도 있었는데  
그 이전에 공지를 배제한 채 템플릿에 넘겨주도록 했다.  

- 페이지네이션  
검색에서 RequestParam이 너무 많은 문제가 있다.  
검색조건이 늘어날수록 더 길어지게된다.  
기본값을 설정하고 실행해봤는데 페이지네이션이 되지않았다.  
로그를 확인해보니 페이지는 정상적으로 나누어졌으나 model로 전달할때 그냥 전체 정보를 한번에 전달하는 듯 했다.  
---
# 22.08.20 (작성자 : 정윤조)

게시물 주소로 이미 HTTP 메서드가 보내지고 있다.
-> 템플릿에서 새로운 주소로 메서드를 받을 수 있다.

Posts와 Comments는 1:N
양방향일 필요 없음

Member와 Comments 1:N

@OrderBy -> 해당 필드를 정렬해주는 어노테이션

commentrequestdto에서 posts, member 객체를 받는다.
commnetresponsedto 에서 member의 nickname과 posts의 id만 반환한다.

그리고 posts의 responsedto에서 commnets의 responsedto(list)를 반환한다.


commentresponsedto를 쓰는 이유 -> comment 엔티티를 그대로 반환하면 무한 참조가 생긴다.

(+추가)
대댓글이 달린 댓글을 삭제할 시,
댓글의 주인을 Admin으로 바꾸고
에러 핸들러로 댓글이 없다는 메시지를 출력 -> 댓글의 내용으로 반환
그리고 댓글을 수정, 삭제 불가능하게 readonly로 처리

requestdto.toentity()
와 
entity.builder()


타임리프 문법 th:action = "@{/주소/}"

타임리프 템플릿 엔진에서
댓글을 받아오는 과정에 문제가 생김.
request와 response는 제대로 반응한다. -> 댓글 입력을 받아 출력까진 된다.
하지만, 댓글 내용을 requestDto에서 받아오지 못함 -> null 값.

어떻게 해야 할까? 어디가 문제일까
-> RequestDto의 생성자를 누락했다.

---

# 22.08.21 (작성자: 강도경)
## 오늘 한 것
- 대댓글 구현  
대댓글은 두가지 방식이 떠올랐다.  
    1. 대댓글 엔티티를 새로 만들기
    2. 기존 댓글을 이용하기    

    기존 댓글을 이용해보기로 했다.  
    우선 기존 댓글 객체에 parent 댓글과 children 댓글 List를 추가했다.  
    그리고 대댓글이 부모댓글에 대한 정보를 알 수 있도록 PostMapping에서 commentId로의 매핑을 추가했다.  


---
## 트러블 슈팅
1. 대댓글이 두번 달리는 문제  
대댓글도 일단 댓글이기에 따로 부모댓글 아래에 출력하도록해도  
기존 댓글처럼 아래에 하나 더 달리는 문제가 발생했다.  

    - RecommentDto의 추가  
    출력, 확인용 대댓글에 대한 Dto를 생성했다.  
    이렇게하면 CommentResponseDto는 reCommentDtoList를 반환해야하고  
    children도 reCommentDto를 반환하도록 해야한다.  
    그리고 Map을 통해 댓글을 그룹지었다.  
    대댓글이 아래에 출력되는 문제는 parent의 null 여부로 판단했다.  
    PostMan에서는 정상적으로 그루핑되는 것을 확인했다.  
    템플릿을 수정하면 될것같다.

    - 대대댓글 문제  
    대대댓글을 달 경우 대댓글의 아래가 아닌 새로운 그룹이 만들어지는 문제가 발생한다.  
        1. 대대댓글 이상은 달지 못하도록 조치
        2. 그루핑하는 새로운 방법을 찾기
---

# 22.08.24(작성자 : 강도경)
## 오늘 한 것
- 공지 기능  
공지로 설정된 글이 항상 상단에 위치할 수 있어야한다.  
    - 시도 : 템플릿에서 글 타입이 '공지'인것은 위에 한번 더 출력되게해봤다.  
    페이지네이션 때문에 현재 페이지에 글이 없으면 첫페이지라도 조회되지않는 문제가 발생했다.  
    : **애초에 정렬할때, 가장 위에 공지글이 오도록하면 되지 않을까?** or **템플릿에 공지를 따로 뿌리면?**  
    
    - 성공 : 공지만 따로 찾아서 공지리스트를 따로 뿌리는 방식을 택했다.  

        ```java
        public List<Posts> findNotice(){
            return postRepository.findAllByPostType(PostType.NOTICE);
        }
        ```
        Repository에 PostType별로 글을 찾을 수 있는 메서드를 명명한 후 Service에 공지를 찾는 메서드를 만들었다.  
        이후 컨트롤러에서 페이지네이션을 함과는 별개로 위 메서드를 통해서 찾은 공지를 modelAttriubute전달하도록했다.  
        그리고 템플릿에서 따로 받은 공지를 항상 기본 글위에 위치하도록 하면 된다.   
        PostType으로 글을 찾는 메서드는 이뿐만 아니라 글 타입별로 조회하는 데에도 사용하기 좋을 것 같다.

- 새로 작성한 모든 글이 잡답으로 저장되는 문제  
어떤 타입을 설정하건간에 새로 작성한 글은 잡답(PostType.CHAT)으로 저장되는 문제를 해결해야한다.  
    - 시도 : dto부터 무엇을 받는지 탐색해봤는데 **null값이 아니면 기본값으로 잡답이 설정되도록** 코드가 잘 짜여있었다.  
    즉 템플릿에서 글 타입을 제대로 받지 못한다는 것이다.  

    - 성공 : dto가 postType을 정확히 받을 수 있도록 수정해줬다.  

        ```html
        <!--수정전-->
        <select th:field="*{postType}" class="form-select">
                        <option th:each="postType : ${postTypes}" th:value="${postType}"
                                th:text="${postType.type}">CHAT</option>
                    </select>
        ```

        ```html
        <!--수정후-->
        <select name="postType" class="form-select">
                        <option th:each="postType : ${postTypes}" th:value="${postType}"
                                th:text="${postType.type}">CHAT</option>
                    </select>
        ```
        th:field="*{}"이 코드는 객체의 필드를 지정해서 데이터를 입력하는 코드다.  
        그리고 객체는 th:object="${}"로 지정해야하는데 이것도 없어서 그냥 없는 목적지에 값을 넣는 코드였다.  
        제대로 dto에 값이 입력되도록 name 태그를 사용해서 이름을 지정해줬다.  
        아마 이렇게가 아니라 위 처럼하는 대신에 th:object="${}"를 사용했어도 해결되었을 것 같다.  
        select태그가 아닌 option 태그에 name을 입력했다가 안되서 아주 잠깐 헤맸다.
     
