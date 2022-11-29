

일시 | 22.11.29. 10:30
-- | --
참석자 | 권나영, 송민종, 백수만, 이준영


<h1>🍊 어제 한 일</h1>
<h2>👪 다 같이 한 일</h2>
<ul>
<li>데모 시나리오 작성</li>
<li>주간 스프린트 계획 작성</li>
<li>채널 관련 논의</li>
</ul>
<h2>🙆🏻 각자 한 일</h2>
<ul>
<li>권나영
<ul>
<li>커뮤니티 입장 시 사용자 public 채널에 추가되도록 수정</li>
<li>소켓 이벤트 구현</li>
<li>MongoDB server test 찍먹, Socket test 찍먹</li>
</ul>
</li>
<li>백수만
<ul>
<li>채널 초대 API 작성</li>
<li>채널 lastRead API 작성</li>
<li>NestJS 소켓 학습</li>
<li>REST API 공부</li>
</ul>
</li>
<li>송민종
<ul>
<li>공통 모달</li>
<li>커뮤니티 초대</li>
</ul>
</li>
<li>이준영
<ul>
<li>채팅 메시지</li>
<li>intersection observer 공부</li>
</ul>
</li>
</ul>


<h1>🍊 오늘 할 일</h1>
<h2>👪 다 같이 할 일</h2>
<ul>
<li>[x]  REST API naming 검토</li>
<li>[ ]  배포 버전 오류 확인</li>
</ul>


시간 | 할 일
-- | --
10:30~ | 스크럼
  | Rest API naming 검토
12:00~ | 점심


<h2>🙆🏻 각자 할 일</h2>
<ul>
<li>권나영
<ul>
<li>[ ]  docker</li>
<li>[ ]  Test 전체 작성</li>
<li>[ ]  nginx 추가 할 설정 있는지 검토</li>
<li>[ ]  refactoring…</li>
</ul>
</li>
<li>백수만
<ul>
<li>[x]  refactoring…</li>
<li>[x]  안읽은 메세지 로직 설계</li>
<li>[x]  채팅 저장 API</li>
</ul>
</li>
<li>송민종
<ul>
<li>채널 생성</li>
<li>채널 삭제</li>
</ul>
</li>
<li>이준영
<ul>
<li>무한 스크롤</li>
<li>API 받아서 리팩토링</li>
</ul>
</li>
</ul>
<h1>🔥 기타</h1>
<h1>🤔 오늘 회고</h1>
<h2>권나영</h2>
<pre><code>Fact : docker랑 너가 죽냐 내가 죽냐 기싸움하는 중인데 아직 내가 지고 있다.
Feeling : 과정만 있고 결과만 있는 하루다.. 하루 온전히 투자하면 할 수 있을 줄 알았는데, 아직 10시니까 하루가 다 안끝났다고 생각하고 집에가서 더 봐야할 것 같다. 예전에 졸프할 때 docker 한테 졌기때문에 이번엔 절대 안질거다..
Finding : docker 공부하다가 nginx에서도 막혔는데 아무래도 설정을 하는거다 보니 내가 검색을 하는 부분만 부분적으로 알고있어서 다시 확인하고 test 해보는데 혼란이 온다.. ㅂㄷㅂㄷ
Future : 내가 끝까지 하면 이기는거니까 nginx랑 docker랑 내가 다 부실거다.
Feedback :
  - 우리 팀 devops 화이팅 &gt; 저 devops 아니에요
  - docker 쉽지 않지만 화이팅 합시다 ㅎㅎ
  - CI/CD 화이팅하시고 공부하면 저 알려주세요;;
</code></pre>
<h2>백수만</h2>
<pre><code>Fact : 안 읽은 채팅 어느정도 감 잡은 듯?
Feeling : 눈이 나빠지는 느낌
Finding : 초반에 설계를 잘 해서 채팅도 스무스하게 진행됐다. 설계의 중요성을 다시 느낌
Future : 얼른 끝내고 나도 도커 해야겠다.. 나영님이 너무 힘들어하는게 보임
Feedback :
  - 오늘 커서 페이지네이션 설계 공유해주셔서 감사합니다 덕분에 저도 이해가 더 잘 갔어요
  - 오늘 열심히 설계를 하더니 잘 완성한 것 같네요! 칭찬합니다~
  - 채팅 구현 고생하셨고 API 리팩토링 감사합니다 ㅋㅋ.
</code></pre>
<h2>송민종</h2>
<pre><code>Fact : 리팩토링만 했다.
Feeling : 눈이 건강해진 느낌
Finding : 모달이 포탈 기반이라 그런지 모달1에서 모달2를 열면 언마운트된 모달1에서는 상태 추적이 안되는 듯.
Future : 리팩토링 마무리하고 채널 만드는건 금방 할듯하다.
Feedback :
  - PR 설명 항상 꼼꼼히 해주시고 피드백 잘 들어주셔서 감사합니다~
  - 오늘 하루 큰 모니터로 보고와서 내일 또 노트북으로 보면 눈이 침침해질 수 있는데, 받침대가 왔으니 다행이네요.. 누가 금요일에 찜질방에서 밤새 코딩하자는 걸 건의했습니다.
  - PR 보니까 어제 집가서 많이 하셨던데 수고 많았어요!
</code></pre>
<h2>이준영</h2>
<pre><code>Fact : 무한 스크롤 이상한 오류나는 거 빼곤 구현했다(fetching중인지가 검사가 안 됨)
Feeling : 나쁘지 않다~
Finding : JSON.stringify하면 undefined인 필드는 없어지는지 처음 알았다. intersection observer API랑 커서 기반 무한 스크롤 구현하는 방법을 알게 되었다.
Future : 오류 나는거 마무리하고 리팩토링해야지
Feedback :
  - 오늘 날카로운 피드백으로 좋은 리팩토링을 진행할 수 있었어요 감사해요.
  - 안 읽은 메세지에 대해 저 스스로 정리가 안돼서 설명이 부족했는데 잘 이해해주셔서 좋았어요!
  - JSON.stringify 부분은 저도 처음알았네요! 주워갑니다. 내일 docker 책 꼭 가져와주세요 제가 docker 부실거에요..
</code></pre>
