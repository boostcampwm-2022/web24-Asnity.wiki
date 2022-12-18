# 🍊 Asnity - 커뮤니티 기반 실시간 채팅 웹 애플리케이션
<div align="center">
  <img width="850" alt="asnity" src="https://user-images.githubusercontent.com/57662010/208286167-7455c68e-45a7-4025-9f1a-2f97181c9b88.png">
</div>

**Asnity Wiki**에 오신 것을 환영합니다! Wiki의 모든 문서는 [Notion](https://grand-beanie-e57.notion.site/Asnity-cbd4dcce58f540b4b5b7ff33c8cea984)에서도 볼 수 있습니다.


## 🗂 Development Doc
설계, 명세 등 개발 관련 문서를 기록합니다. 자세한 사항은 사이드바에서 확인하세요.

### 🤔 [모든 것은 다 이유가 있어야지: 기술을 선택한 이유를 정리합니다.](https://grand-beanie-e57.notion.site/Series-3a8b1b09d4884e23be38f1dcff3f0e05)
<html>
<body>
<!--StartFragment-->

모든 것에는 다 이유가 있어야지 Serise | 작성자
-- | --
DB | 권나영
Docker | 권나영
NGINX | 권나영
NestJS | 백수만
Socket.IO | 백수만
React Query | 이준영
Tailwind CSS | 이준영
Mock Service Worker | 송민종
Zustand | 송민종


<!--EndFragment-->
</body>
</html>

### 🤔 [고민한 사항: 설계, 구현 과정에서 고민을 정리합니다.](https://grand-beanie-e57.notion.site/ecc5ac6aba994a34b6afe4534fc0a8b9)

<details>
<summary>FE, 무엇을 고민했는가?</summary>
<div>
    <li>디바운싱을 적용한 검색 기능 만들기</li>
    <li>Intersection Observer API와 callback ref를 사용한 무한 스크롤 만들기</li>
    <li>여러 종류의 사용자 정보를 비교하기</li>
    <li>Silent Refresh, 새로고침시 로그인 유지하기</li>
    <li>모달을 관리하는 상태를 최소화하기</li>
    <li>채팅 Send, Receive시 스크롤바 위치 조절해주기</li>
    <li>[Socket.IO](http://socket.io/) Emit Callback을 통한 채팅 전송 상태 관리</li>
    <li>안 읽은 채팅을 위한 채널 방문 기록을 언제 해야할까?</li>
    <li>Socket 명세 변경에 유연하게 대응하려면?</li>
    <li>현재 클라이언트의 채팅 상태 저장 방식의 문제점과 개선할 방법</li>
</div>
</details>

<details>
<summary>BE, 무엇을 고민했는가?</summary>
<div>
    <li>DB를 2개 사용하는 것은 어떨까?</li>
    <li>백엔드 에러처리 어디까지?</li>
    <li>안 읽은 메세지</li>
    <li>Backend 개발 중 불편함 감지</li>
    <li>실시간 소통을 위한 Socket 어떻게 설계할 것인가</li>
    <li>jwt 어디에 저장</li>
    <li>Array includes 이대로 괜찮은가</li>
    <li>DTO 처리 어떻게 해야할까?</li>
    <li>Backend 성능 향상을 위한 시도들</li>
    <li>Unit Test? Integration Test!</li>
    <li>Socket Multi Namespace Connect 옳은가?</li>
</div>
</details>

## 🗓 Planning
백로그, 스프린트 계획을 기록합니다. 자세한 사항은 사이드바에서 확인하세요.


## 📚 Meet up
스크럼, 회의록 등을 기록합니다. 자세한 사항은 사이드바에서 확인하세요.

## 🎥 Presentation
발표 자료와 영상을 기록합니다. 자세한 사항은 사이드바에서 확인하세요.

## 📜 Ground Rule
Team Asmi 내부 규칙, 컨벤션 등을 기록합니다. 자세한 사항은 사이드바에서 확인하세요.


## 🛠 Asnity Architecture
<img src="https://user-images.githubusercontent.com/57662010/208287058-fb8cd1d5-2918-4bbe-b757-09baa7d3bafb.png" width="800"/>


