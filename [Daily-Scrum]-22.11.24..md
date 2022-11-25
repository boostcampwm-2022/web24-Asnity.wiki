

일시 | 22.11.23. 10:30
-- | --
참석자 | 권나영, 송민종, 백수만, 이준영

<h1>🍊 어제 한 일</h1>
<h2>👪 다 같이 한 일</h2>
<ul>
<li>소켓 설계 및 검토</li>
</ul>
<h2>🙆🏻 각자 한 일</h2>
<ul>
<li>권나영
<ul>
<li>소켓 설계</li>
<li>커뮤니티 사용자 추가</li>
<li>커뮤니티 정보 수정</li>
</ul>
</li>
<li>백수만
<ul>
<li>소켓 학습 및 설계</li>
<li>DB 설계 학습</li>
</ul>
</li>
<li>송민종
<ul>
<li>Silent Refresh</li>
</ul>
</li>
<li>이준영
<ul>
<li>리팩토링 PR</li>
</ul>
</li>
</ul>
<h1>🍊 오늘 할 일</h1>
<h2>👪 다 같이 할 일</h2>
<ul>
<li>[x]  소켓 설계</li>
</ul>


시간 | 할 일
-- | --
10:30~ | 스크럼
12:00~ | 점심
17:00~ | 마스터 클래스




<h2>🙆🏻 각자 할 일</h2>
<ul>
<li>권나영
<ul>
<li>[ ]  자신이 속한 커뮤니티 정보 전달</li>
<li>[ ]  NGINX 설정 (https)</li>
<li>[x]  커뮤니티 삭제</li>
</ul>
</li>
<li>백수만
<ul>
<li>[x]  DB 재검토</li>
<li>[x]  소켓 설계</li>
<li>[x]  채널 생성</li>
<li>[ ]  채널 정보 전달</li>
<li>[ ]  채널 삭제</li>
<li>[ ]  NGINX 설정 (https)</li>
</ul>
</li>
<li>송민종
<ul>
<li>[x]  Silent Refresh 마무리
<ul>
<li>[ ]  User Type Shared에서 FE Project로 옮기기</li>
</ul>
</li>
<li>[x]  리팩터링 브랜치 병합</li>
<li>[ ]  Axios 인스턴스 정의 (tokenAxios, publicAxios)</li>
<li>[ ]  모달 정보 찾아보기 (구현하거나 라이브러리 쓰거나..)</li>
</ul>
</li>
<li>이준영
<ul>
<li>[ ]  suspense 오류 해결 → 못함</li>
<li>[ ]  gnb, sidebar</li>
<li>[x]  팔로워 탭</li>
<li>[x]  사용자 검색 탭 약간의 오류 있음</li>
</ul>
</li>
</ul>
<h1>🔥 기타</h1>
<h1>🤔 오늘 회고</h1>
<h2>권나영</h2>
<pre><code>Fact : 커뮤니티 삭제 soft delete를 했다. 커뮤니티 정보 전달내용을 구현하려고 하니, 사용자 document가 가지고있는 내부 커뮤니티 스키마를 어떻게 정의해야할지 몰라서 (object 의 object 의 object..) 해매하다가 하루가 끝났다.
Feeling : 어제 저녁부터 불안해서 이래저래 많이 심란했던 것 같다. 마스터 클래스 쉬는 시간에 잠깐 잤더니 안좋은 기분이 어느정도 씻겨내려간 것 같다.
Finding : db에 query를 최대한 덜 나눠 던지려고 하다보니 findAndUpdate 처럼 신기한 함수들을 알게되었다. 신기한 함수들을 더 많이 알아서 뿅뿅 잘 쓰는 사람이 되고싶다.
Future : 내일은 미뤄왔던 nginx 나 docker에 대해서 좀 더 생각해보고 싶다. 그러려면 커뮤니티 CRUD를 끝내야하는데 시간이 너무 모자라다..
Feedback :
  - 몽구스 마스터! 덕분에 DB 접근하는데 큰 어려움 없었어요! 그리고 커뮤니티 먼저 구현해주셔서 채널 구현하는데 비슷한 로직이 많아 도움이 되었어요!
	- 나타해지는데 덕분에 항상 현재를 생각해보게 돼요~
  - 일미집 닭고기일까요 돼지고기일까요?? 저는 닭고기🐔같아요!!
</code></pre>
<h2>백수만</h2>
<pre><code>Fact : DB 재검토, 소켓 서버 설계, 채널 생성을 하는 중이다.
Feeling : 계획은 앞으로 현실적으로 ㅎㅎ..
Finding : 채널 생성 결코 만만하지 않다. 세상에 만만한건 없구나..
Future : 채널 생성, 정보전달, 삭제 내일 끝낼 예정
Feedback :
	- 할 일 많은데 힘냅시다~
  - 다음에는 하루 계획을 적게 잡아봐요!!~~
  - 오늘 channel create 해보면서 전과 다르게 이것저것 검토할 것이 많았던걸 알게되었을 것 같아요. 내일 열심히 해봅시다.
</code></pre>
<h2>송민종</h2>
<pre><code>Fact : Silent Refresh 로직 작성, 안 읽은 채팅 표시하기 관련 소켓 설계 토론.
Feeling : 내일 벌써 데모를 찍어야하는게 너무 무섭다.
Finding : 소켓을 이용한 실시간 서비스들이 엄청 잘 만들어진거구나 하는걸 새삼 느꼈다.
Future : Axios instance, 모달 구현할 예정.
Feedback :
	- authorized layer랑 unauthorized layer 구현하시는데 정말 고생많으셨습니다~ 덕분에 저도 많이 배워가요
  - 권한에 대해서 깊게 생각하시고 고민해주셔서 많이 배워가요!
  - https 제가 열심히 해오겠습니다.. 조금만 기다려주세요
</code></pre>
<h2>이준영</h2>
<pre><code>Fact : 소켓 설계, 팔로워 탭 구현했음~ 사용자 검색 탭도~ 근데 react query 제대로 공부안했는지 뭔가 애매함~
Feeling : 어지러움~ 
Finding : `git rebase` conflict 해결하는 거 알아냄~ 차근차근 conflict 해결하고 스테이징하고 --continue하면 됨~
Future : 오늘 밤에 gnb랑 sidebar할 거임~
Feedback : 
	- 오늘 전역 상태관리 관련해서 인사이트 주신거 감사해요~
  - 소켓 서버 설계 너무 어려웠는데, 덕분에 잘 해결되었어요! 감사합니다!
  - 오늘 밤 샌다구요? 같이 화이팅 해보자요~
</code></pre>
