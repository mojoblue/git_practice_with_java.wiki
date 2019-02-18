## Commit 규칙
- #### 기본 커밋 메시지 형태는 다음과 같이 사용한다.
    - 제목(아래 그림의 A)
        - < Type >: < Comment >
    - 본문(아래 그림의 B)
        - 어떤 작업을 했는지(what), 왜 했는지 명시한다(why).

    > ![commit_picture_1](https://user-images.githubusercontent.com/16370438/52926322-9b883d80-3378-11e9-8352-c981fb133b4e.PNG)

- #### 제목의 Type
    - 어떤 작업을 했는지에 대한 약어
    - 종류
    ```
    feat : 하나의 큰 단위의 작업을 진행한 경우.

    refactor : 기능은 유지되었으나 코드의 구조나 변수를 크게 변경한 경우. - 가독성과 유지 보수 목적

    fix : 코드 작동은 되었으나 원하는 결과가 나오지 않았을 때 고친 경우.

    chore : 자잘한 일들. 작은 단위의 코드 수정 작업. 오타 수정 등...
    ```

- #### 제목의 Comment
    - 맨 처음 단어는 동사 원형으로 적는다.
    - 첫 단어 이외의 문장은 모두 소문자(lower-case)인 한 문장으로 적는다.
    - 어떤 일을 했는지 알 수 있도록 50자 이내로 간략하게 쓴다. 상세히 쓸 내용은 본문에 쓴다.
    - 마지막에 마침표, 느낌표, 물음표와 같은 문자를 사용하지 않는다.

- ##### 제목 예시
    - 스택의 pop() 함수를 구현, 추가한 경우
    - feat: Add pop() function on stack structure code

- #### 본문
    - 어떤 작업을 했는지 "What i did." 아래 행에 적는다.
    - 왜 이 작업을 했는지 "Why i did." 아래 행에 적는다.
    - 본문은 한글로 쓰되 영어와 함께 병기. 영어만 써도 OK.
    - 본문의 시작은 한 칸 띄워서 시작한다. (아래 그림에는 적용되지 않았음)

    > ![commit_picture_2](https://user-images.githubusercontent.com/16370438/52927193-a0e78700-337c-11e9-90b4-13bb0ddd62c5.PNG)

#### History
 - Init commit convention - 19.02.18

#### References
 - https://meetup.toast.com/posts/106 ( 좋은 git 커밋 메시지를 작성하는 방법 )
 - https://blog.jonnung.com/git/2018/01/02/guide-to-better-git-commit-message/ ( Guide to better Git - 좋은 커밋 메시지 작성하기 )


 > 이 내용들은 구성원들과의 논의를 통해 변경될 수 있음.