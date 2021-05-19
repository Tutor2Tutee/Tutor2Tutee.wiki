| Code | Message                       | Description                                                  |
| ---- | ----------------------------- | ------------------------------------------------------------ |
| 100  | Continue                      | 요청을 받았으며 프로세스를 계속 진행한다. 먼저 클라이언트가 헤더에 ` Expect : 100-continue` 를 첨부해야함, 그리고 request body를 송신하기 전에 HTTP status code 100을 받아야함. |
| 200  | OK                            | request가 정상적으로 처리가 되었음.<br />HTTP request 메소드에 따라 다르게 설명함.<br />The request has succeeded. The meaning of the success depends on the HTTP method:<br/>**GET**: The resource has been **fetched** and **is transmitted** in the message body.<br/>HEAD: The entity headers are in the message body.<br/>PUT or POST: The resource describing the result of the action is transmitted in the message body.<br/>TRACE: The message body contains the request message as received by the server. |
| 201  | Created                       | 요청이 성공하고 새로운 자원이 생성되었음.<br />POST와 PUT의 response로 많이 쓰임 |
| 202  | Accepted                      | HTTP **202 Accepted** 는 요청이 성공적으로 접수되었으나, 아직 해당 요청에 대해 처리 중이거나 처리 시작 전임을 의미합니다. 요청이 처리 중 실패할 수도 있기 때문에 요청은 실행될 수도 실행되지 않을수도 있습니다.<br />이 상태 코드는는 비확약적, 즉 HTTP가 나중에 요청 처리 결과를 나타내는 비동기 응답을 보낼 방법이 없다는 것을 의미합니다. 이는 다른 프로세스나 서버가 요청을 처리하는 경우 또는 일괄 처리를 위한 것입니다.<br />잘 모르겠음 |
| 203  | Non_Authoritative Information | 이 응답 코드는 돌려받은 메타 정보 세트가 오리진 서버의 것과 일치하지 않지만 로컬이나 서드 파티 복사본에서 모아졌음을 의미합니다. 이러한 조건에서는 이 응답이 아니라 200 OK 응답을 반드시 우선됩니다. |
| 204  | No content                    | 요구가 처리되었으나 클라이언트에게 전달할 문서 없음.         |
| 205  | Reset Content                 | 문서 뷰를 리셋하라는 신호                                    |
| 206  | Partial Content               | Range헤더 지정 요청에 응답하는 데에 사용, 여러개로 분리되어 오는 요청을 받는데 사용? 분할 다운로드~ |
| 301  | Moved Permanently             | 리소스의 URI가 변경되었음을 알림. 새로운 URI를 response할수 있음 |
| 304  | Not Modified                  | 캐싱용                                                       |
| 400  | Bad request                   | 잘못된 요청                                                  |
| 401  | Unauthorized                  | 비록 HTTP 표준에서는 "미승인(unauthorized)"를 명확히 하고 있지만, 의미상 이 응답은 "비인증(unauthenticated)"을 의미합니다. 클라이언트는 요청한 응답을 받기 위해서는 반드시 스스로를 인증해야 합니다. |
| 403  | Forbidden                     | 접근권한 없음                                                |
| 404  | Not found                     | 요청한 내용이나 파일을 찾을 수 없음                          |
| 405  | Method Not Allowed            | 요청한 메소드는 서버에서 알고 있지만, 제거되었고 사용할 수 없습니다. 예를 들어, 어떤 API에서 리소스를 삭제하는 것을 금지할 수 있습니다. 필수적인 메소드인 `GET`과 `HEAD`는 제거될 수 없으며 이 에러 코드를 리턴할 수 없습니다. |
| 408  | Request Timeout               | 클라이언트가 요청을 보내는 데 너무 오랜 시간이 걸림          |
| 414  | Request URI Too Long          | URI가 너무 길어서 오류 발생                                  |
| 500  | Internal Server Error         | 서버에러                                                     |
| 503  | Service Unavailable           | 서버 한계 초과 등의 오류                                     |

https://developer.mozilla.org/en-US/docs/Web/HTTP/Status