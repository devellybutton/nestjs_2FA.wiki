```
@startuml
actor 사용자 as User
participant 클라이언트 as Client  
participant 서버 as Server
participant DB as Database
participant "Google Authenticator" as GA
participant "Speakeasy Library" as Speakeasy

== 초기 로그인 시도 ==
User -> Client: 이메일, 비밀번호 입력
Client -> Server: POST /login (credentials)
Server -> Database: 사용자 인증 정보 검증

alt 로그인 실패
    Server -> Client: 401 Unauthorized
    Client -> User: 인증 실패 알림
else 로그인 성공 (정상)
    Server -> Client: 200 OK + JWT Token
    Client -> User: 로그인 성공
else 로그인 성공 (의심스러운 로그인)
    Server -> Client: 200 OK + suspicious_login flag
    Client -> User: 의심스러운 로그인 감지\n2단계 인증 또는 계속 진행?
    
    alt 기존대로 로그인
        User -> Client: 그냥 로그인 선택
        Client -> Server: POST /login/skip-2fa
        Server -> Client: 200 OK + JWT Token
        Client -> User: 로그인 완료
        
    else 2단계 인증 진행
        User -> Client: 2단계 인증 선택
        Client -> Server: POST /2fa/setup
        
        alt 2FA 이미 설정된 사용자
            Server -> Database: 기존 2FA 시크릿 조회
            Server -> Client: 200 OK (QR 코드 불필요)
            Client -> User: 2FA 코드 입력 요청
            
        else 2FA 처음 설정하는 사용자  
            Server -> Server: 2FA 시크릿 생성
            Server -> Database: 암호화된 시크릿 저장
            Server -> Client: 200 OK + QR 코드 데이터
            Client -> User: QR 코드 표시
            User -> GA: QR 코드 스캔
            GA -> User: 등록 완료
        end
        
        == 2FA 코드 검증 ==
        User -> Client: 6자리 2FA 코드 입력
        Client -> Server: POST /2fa/verify (code + timestamp)
        Server -> Database: 사용자 실패 횟수 및 lockedUntil 조회

        alt 현재 시간 < lockedUntil
            Server -> Client: 429 Too Many Requests
            Client -> User: 5분 동안 인증이 잠금되었습니다
        else
            Server -> Server: 현재 시간 기준 유효한 시간 윈도우 계산\n(현재, 이전, 다음 30초 구간)
            
            loop 시간 윈도우 검증 (현재 ±30초)
                Server -> Speakeasy: verify(secret, code, window)
                Speakeasy -> Server: true or false
                
                alt 유효한 코드 발견
                    Server -> Database: 사용된 코드 저장 (재사용 방지)
                    break
                end
            end
            
            alt 모든 시간 윈도우에서 인증 실패
                Server -> Database: 실패 횟수 +1

                alt 실패 횟수 == 3
                    Server -> Database: lockedUntil = now + 5분
                    Server -> Client: 429 Too Many Requests
                    Client -> User: 3회 실패로 잠금\n5분 후 다시 시도하세요
                else 실패 횟수 == 6
                    Server -> Client: 403 Forbidden
                    Client -> User: 인증 시도 6회 초과\n계정이 잠겼습니다
                else
                    Server -> Client: 401 Unauthorized + 남은 시간 정보
                    Client -> User: 인증 실패 (n/3)\n코드는 30초마다 갱신됩니다
                end
                
            else 코드 재사용 시도
                Server -> Database: 해당 코드 사용 이력 확인
                alt 이미 사용된 코드
                    Server -> Client: 409 Conflict
                    Client -> User: 이미 사용된 코드입니다\n새 코드를 입력하세요
                else 인증 성공
                    Server -> Database: 실패 횟수 및 lockedUntil 초기화
                    Server -> Database: 사용된 코드 기록 저장
                    Server -> Client: 200 OK + JWT Token
                    Client -> User: 로그인 성공
                end
            end
        end
    end
end

== 2FA 코드 만료 처리 ==
note over Server: 백그라운드 작업으로 주기적으로 실행
Server -> Database: 5분 이상 된 사용된 코드 기록 삭제
Server -> Database: 잠금 시간이 지난 계정 해제

@enduml
```