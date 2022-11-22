

일시 | 22.11.21. 11:00
-- | --
참석자 | 권나영, 송민종, 백수만, 이준영



<h1>🍊 어제 한 일</h1>
<h2>👪 다 같이 한 일</h2>
<h2>🙆🏻 각자 한 일</h2>
<ul>
<li>권나영
<ul>
<li>nCloud server에서 error 발생하면 slack bot이 msg를 보내는걸 개발</li>
<li>server jest test를 push 시 자동 trigger</li>
</ul>
</li>
<li>백수만
<ul>
<li>JWT 검증을 할 수 있는 Guard 생성</li>
</ul>
</li>
<li>송민종
<ul>
<li>클라이언트 인증 흐름 생각</li>
<li>멘토님께 여쭤볼 질문 추가 (React-router-dom loader 관련)</li>
<li>워크플로우 작성</li>
<li>라이브러리 공부</li>
</ul>
</li>
<li>이준영
<ul>
<li>디바운싱 검색 구현</li>
<li>언팔로우 optimistic ui update 구현</li>
</ul>
</li>
</ul>
<h1>🍊 오늘 할 일</h1>
<h2>👪 다 같이 할 일</h2>
<ul>
<li>[x]  기술 공유</li>
<li>[x]  이번주 스프린트 계획</li>
<li>[ ]  이슈 작성</li>
<li>[x]  main으로 merge</li>
</ul>


시간 | 할 일
-- | --
11:00~ | 스크럼
11:30~ | 점심
12:30~ | 스프린트 계획
17:00~ | 마스터클래스
  |  
  |  


<h2>🙆🏻 각자 할 일</h2>
<ul>
<li>권나영
<ul>
<li>community 생성 및 test 구현</li>
</ul>
</li>
<li>백수만
<ul>
<li>accessToken 재발행 로직 구현</li>
<li>로그아웃 로직 구현</li>
</ul>
</li>
<li>송민종
<ul>
<li>리팩토링, 코드리뷰, 컨벤션 확정</li>
</ul>
</li>
<li>이준영
<ul>
<li>테스트 작성하기</li>
<li>컨벤션 정하기</li>
</ul>
</li>
</ul>

<h1>🔥 기타</h1>
<p>리펙토링 학습 스터디 가지는 거 어떤가요??</p>
<p>(3주 뒤에 있을 리펙토링 주간을 위해서 간간히 공부하면 좋을거 같아요)</p>
<ul>
<li>코딩바닥 리펙토링 스터디: <a href="https://www.youtube.com/watch?v=51xsW7fH7fU"><a href="https://www.youtube.com/watch?v=51xsW7fH7fU">https://www.youtube.com/watch?v=51xsW7fH7fU</a></a></li>
</ul>

<h1>🤔 오늘 회고</h1>
<h2>권나영</h2>
<pre><code>Fact : 커뮤니티를 생성하고 test를 했다.
Feeling : 커뮤니티 생성 비지니스 로직이 repository에 의존하고있어서 repository를 mocking하는 unit test의 의미가 너무 없는 느낌이었다.. 이번주에는 unit test의 장점을 체감하고싶다. repository도 커뮤니티에서 사용자 레포를 참고하고 있는 것 때문에 의존성 주입에 해매느라 어려웠다..
Finding : 다른 모듈에서 주입한 repository를 가져오는게 
Future : NestJs 의존성 주입 공부를 더 해야할 것 같다 (라고 2주 째 말하는 중이다.)
Feedback :
  - socket.io에 잘 알고 계셔서 socket 서버 구축에 대해 의논할 때 많은 도움이 되었어요!
	- 오늘 회의하다가 너무 자세히 파고들 뻔했는데 끊어주셔서 감사해요!
	- 첫번째 기술공유 축하해요~~~
</code></pre>
<h2>백수만</h2>
<pre><code>Fact : 로그인은 이제 완전히 끝났다!(아마..?)
Feeling : 주말을 쉬고와서 오늘 컨디션이 좋았다.
Finding : main으로 머지할 때 오류를 해결하면서 git branch 전략에 대해 많이 배웠다.(git push, reflog, revert 등등)
Future : 아스니티 채널 구현해야지 ㅎ
Feedback :
  - 오늘 dev 병합 고생 많았습니다~
  - 어려운 것 투성인데 언제나 열심히 해줘서 저도 힘이 나요~
  - 오늘 main으로 merge 하느라 고생 많았고 스프링처럼 잘 뛰네요! 힘들 땐 주말에 쉬어도 괜찮아요!
</code></pre>
<h2>송민종</h2>
<pre><code>Fact : 머지하면서 컨벤션 다시 정하고 리팩토링, main 머지를 하였다.
Feeling : 머지가 너무 어려워서 어지럽다~~
Finding : 머지가 정말 어렵다는걸 알았다. 충돌 해결 너무 힘들다.
Future : 리팩토링 마무리해야겠다.
Feedback :
  - 깃 명령어를 잘 아셔서 메인으로 merge할 때 충돌 해결하면서 많이 배웠어요!
  - 리팩토링 힘내봅시다~
  - merge 하느라 고생 했습니다. 이번주 PM도 잘 부탁드립니다.
</code></pre>
<h2>이준영</h2>
<pre><code>Fact : 머지하고 리팩토링했음
Feeling : 팀원 간에 공유가 잘 되는 거 같다.
Finding : 테스트를 대충 어떻게 하는지~
Future : 친구 탭 만들고~ 테스트 하고~ 테스크 쓰고~
Feedback :
  - 오늘 dev-fe 리팩토링하느라 고생했어요~
  - 디바운싱 쓰로틀링 평소에 이름만 들어보고 궁금했었는데 잘 설명해주셔서 고마워요!
  - frontend에서 사용한 기술공유를 해줘서 고마워요!
</code></pre>
