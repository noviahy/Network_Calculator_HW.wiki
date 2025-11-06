Application-Layer Protocol Definition

메시지 인코딩 방식

모든 메시지는 ASCII 문자 기반

메시지 종료는 줄바꿈 문자(\n)로 처리

각 필드는 공백(Space)으로 구분

Client → Server Request Format
COMMAND OPERAND1 OPERAND2
(예시)
ADD 10 20
SUB 30 10
DIV 25 0

Server → Client Response Format
성공 응답:
STATUS 200
RESULT <답>

오류 응답:
STATUS <ERROR_CODE>
MESSAGE <ERROR_TYPE>

Error Code 정의
400 INVALID_ARGUMENT (피연산자 개수 오류)
401 DIVIDE_BY_ZERO (0으로 나누기)
402 UNKNOWN_COMMAND (정의되지 않은 명령 사용)
500 INTERNAL_ERROR (서버 내부 처리 오류)

지원 연산(Command)
ADD : 덧셈
SUB : 뺄셈
MUL : 곱셈
DIV : 나눗셈

동작 방식 요약

Client는 요청 1개 전송

Server는 결과 또는 에러 1회 응답

다중 클라이언트 접속 시 ThreadPool 사용

예시 통신 흐름
Client: MUL 6 7
Server: STATUS 200
Server: RESULT 42

Client: DIV 10 0
Server: STATUS 401
Server: MESSAGE DIVIDE_BY_ZERO