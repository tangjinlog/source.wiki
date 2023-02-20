- **기능 목표**<br>

   내 글쓰기 목록에서 리뷰가 달린 글은 초록색 보더컬러로 보여준다.

- **예상했던 구현 과정**<br>
  - 쉽게 isReview , setIsReview로 boolean값을 상태관리하고<br>
  - 컴포넌트에 props로 넘겨서 true/false 조건으로 border 색을 다르게 보여준다. 끝<br> --> **안됨**
<br>


- **문제 해결 과정**<br>
<img width="250" alt="error-1" src="https://user-images.githubusercontent.com/96574345/220076779-87ad3c49-4539-4da7-957e-e7f20fb18b17.png"><br>
state를 설정하고 자식컴포넌트에 props를 넘기려는 순간! props가 안넘어간다.

   - 부모 컴포넌트에 `MyPost:React.FC<isReview> = ()=> {}`로 타입정의
<br> --> **역시나 안됨**<br>

   - `MyPost.defaultProps = { isReview: false }`로 디폴트 프롭스 정의
<br> --> **역시나 안됨**<br>

   - `App.tsx` 에서 `<MyPost isReview={false} />`로 props 내려주고 MyPost에서 받기
<br> --> **역시나 안됨**<br>

  파워 구글링했더니 Props를 넘겨주는 쪽에서도 타입을 정해줘야 한다고 한다.<br>
  여기서는 styled-components로 Post 컴포넌트를 만드는 부분.<br>



   **styled.ts**<br>
   <img width="300" alt="error-2" src="https://user-images.githubusercontent.com/96574345/220076823-cf9a61a6-dab8-4e55-a284-2d7b880036db.png">

   **MyPost.tsx**<br>
   <img width="250" alt="error-3" src="https://user-images.githubusercontent.com/96574345/220076847-5cbd16e2-fb78-45f8-9bb9-eb4c5453c114.png">
<br>
  그랬더니 에러 사라짐!
<br>

- **최종코드**<br>
<img width="450" alt="error-4" src="https://user-images.githubusercontent.com/96574345/220076873-f5f0f825-d8e8-4ad4-8ee7-67f52af17d52.png">

   변경사항으로는 map이나 반복문 안에서 setState 즉, 훅을 쓰면 안된다고 한다(무한 호출).<br>
또, 넘겨받은 Props를 수정하면 리액트에서 제대로된 변화 감지를 못할 수 있다고 한다.<br>그래서 **최종적으로 boolean 타입의 변수를 사용.**<br>

- **결과**<br>

<img width="300" alt="error-5" src="https://user-images.githubusercontent.com/96574345/220076888-63ea2073-a21e-4d22-bc96-120d222f71e5.png">