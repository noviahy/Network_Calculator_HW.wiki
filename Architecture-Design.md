✔ Software Structure
Client  ⇄  Server (ThreadPool Handling)

✔ Operation Flow

Client가 사용자 입력으로 연산식 생성

서버에게 Protocol 형식으로 메시지 전송

서버에서 메시지 파싱 & 연산 수행

STATUS + RESULT 또는 STATUS + ERROR 반환

클라이언트는 결과를 사용자에게 출력

✔ Class Structure Diagram (Text-based)
ClientApp.java
 ├─ ClientConnection
 └─ ServerInfoConfig (server_info.dat 읽기)

ServerApp.java
 ├─ ClientHandler implements Runnable
 └─ ThreadPoolExecutor 관리

작성 목적

네트워크 기반 Client–Server 구조 이해

멀티스레드 서버 구현 능력 향상

실제 서비스 환경과 유사한 구조 학습