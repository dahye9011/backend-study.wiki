## HTTP 특징 (Cookie/Session 사용하는 이유) 
* connectionless => 클라이언트 요청 시, 서버는 클라이언트에 요청에 맞는 응답 보내고 접속 끊음 (여러 클라이언트와의 접속 원활하게 하기 위해)
* stateless => 통신 끝나면 상태 정보 유지 X (로그인 성공한 user만 다음 페이지 이동할 수 있도록 구현하려면 매번 로그인 여부 확인하는 request 보내야 함...)

## Cookie
* 사이트가 사용하고 있는 서버에서 사용자의 컴퓨터에 저장하는 작은 기록 정보 파일
> 클라이언트가 서버에 요청 보내면 서버가 답할 때 Cookie에 데이터 포함시켜서 보냄 -> Cookie로 설정된 데이터는 HTTP Response Header에 저장되어 클라이언트에게 전송 -> 응답받은 클라이언트는 Cookie의 데이터를 클라이언트의 Cookie에 자체적으로 저장 -> 이후 동일한 서버와 재통신 할 경우, 사용자가 따로 설정하지 않아도 Cookie에 저장한 데이터를 서버에 함께 전송 !! (서버에서 이전 상태 정보 변경해야 한다면 쿠키 업데이트 하여 변경된 쿠키를 헤더에 포함시켜 응답)
* 클라이언트에서 자바스크립트로 조회할 수 있어 위변조 위험 O => HTTP Only Cookie 설정하면 클라이언트에서 해당 쿠키로 접근할 수 없게 됨 !! (개인 정보 같은 거 브라우저에서 접근하지 못하도록)
* 쿠키 종류 => Session Cookie(브라우저 종료 시 삭제), Persistent Cookie(브라우저 종료 후에도 남아 있음), Secure Cookie(HTTPS에서만 사용, 쿠키 정보 암호화되어 전송), Third-Party Cookie(방문한 도메인과 다른 도메인의 쿠키, 주로 광고 추적에 사용)
> 쿠키 기한 명시 안 하면 session cookie 돼서 브라우저 종료 시 자동으로 삭제 됨 (만료 기한 설정 => 쿠키는 key-value로 저장되는데, MaxAge나 Expires 속성)

## Session
* 사용자가 웹 브라우저를 통해 웹 서버에 접속한 시점부터 종료할 때까지 클라이언트의 요청을 유지
> 클라이언트가 서버 접속 시 session ID 발급받고, 쿠키 사용해 브라우저에 저장 -> 서버에 요청할 때 쿠키의 session ID 같이 전달 (세션 ID를 쿠키에 담아서 통신) -> 서버는 session ID 전달받아 세션에 있는 클라이언트 정보 가져와서 요청 처리하고 응답
* 사용자 정보를 서버에 저장, 브라우저 종료 시 쿠키 삭제 => 비교적 보안 good
* 근데 서버 자원 사용해서 쿠키에 비해 속도 느림
* session Cookie랑 다른 점은 session은 쿠키 기반으로 하지만, 서버 측에서 관리됨 !!! (쿠키들은 전부 클라이언트에 저장 !!)

![스크린샷 2024-10-09 175148](https://github.com/user-attachments/assets/e7b0fe6a-6f14-4628-a09f-7ce496ec1fb6)

## JWT (Json Web Token)
* JSON 포맷으로 사용자 정보 저장하는 웹 토큰 => 인증, 데이터 전달에 사용
> user가 로그인 할 때, 서버가 유저 정보에 기반한 토큰 발급하여 유저에게 전달 -> 유저가 서버에 요청할 때마다 JWT 포함하여 전달 -> 서버는 요청 받을 때마다 해당 토큰이 유효하고 인증된 건지 검증, 유저가 요청한 작업에 권한 있는지 확인하여 작업 처리 => 서버는 JWT만 확인해서 인증해 주면 되니까 세션 DB에 저장할 필요 없음 !!
* . 기준으로 header, payload, signature => base64로 인코딩 되어 있고, 각각 디코딩 하면 JSON 형식
* header, payload 암호화 X => 값을 바꿀 수 있음 => signature 통해서 JWT 내부의 값 변동되었다는 것을 알 수 있음 !!
* Header => 알고리즘 방식(서명 해싱하기 위해), 토큰 타입 지정
* Payload => 서버와 클라이언트 토큰 주고받을 때 사용되는 정보 담고 있음, key-value 타입으로 표현, 정보 단위 Claim, 토큰에 여러 개의 Claim 포함 가능
* Signature => 토큰의 무결성 검증 (값이 변동되었는지)
> header + payload 결합해서 base64로 인코딩 -> 인코딩 된 값을 비밀 키를 이용해 헤더에서 정의한 알고리즘으로 해싱 -> 이 값을 다시 base64로 인코딩
* 생성된 토큰은 HTTP 통신 할 때 Authorization이라는 key의 value로 사용됨

* base64는 암호화 된 문자열을 반환하는 게 아님 !!! => payload가 암호화 된 게 아니라 base64로 인코딩 된 거니까 디코딩 하면 데이터 볼 수 있으므로 JWE로 암호화하거나 payload에 중요한 데이터 넣지 말거나 해야 함

> 서명 추가 => JWS (무결성, JWT 보통 JWS 의미함) / 토큰 자체를 암호화 => JWE (무결성, 기밀성)

> 암호화는 데이터 해독할 수 있는 특정한 키가 필요함 !! JWT 암호화되면 복호화할 수 있는 권한을 가져야만 볼 수 있음

## Session과 JWT 차이
* session 정보 DB에 저장되고, 클라이언트는 session ID 가지고 있음 -> 클라이언트 요청 시 쿠키에 session ID 저장해서 보내고 서버에서는 전달받은 아이디로 DB에서 session 조회 !!
* JWT는 DB에 저장하는 게 아니라서 DB 리소스가 필요 없음 !!

> 로그인 시, 클라이언트에서 서버로 로그인 정보 POST로 보냄 -> 서버에서 이 정보가 맞는지 검사하고, 유저 정보 올바르고 권한 있으면 인가 => 근데 서버로 요청 보낼 때마다 아이디와 비밀번호 입력해서 로그인 하지는 X => 사용자가 한 번의 로그인만으로 한동안 다시 로그인 하는 일 없이 사용할 수 있도록 Authentication => HTTP 통신 특성 상, 클라이언트가 이전에 로그인 했는지 서버가 기억하지 않음 => 클라이언트가 자신이 조금 전 로그인 했다는 사실 증명할 증서를 같이 보내기 => 증서를 무엇으로 사용하느냐에 따라 세션/JWT !!

## Spring Security
* 스프링 기반의 애플리케이션 보안(인증, 인가 등) 담당하는 프레임워크
> 인증(Authentication) => 본인이 누구인지 확인 (로그인) / 인가(Authorizarion) => 인증된 사용자가 특정 리소스에 접근할 권한이 있는지 확인 (권한 부여) 
* Session/Cookie/JWT 기반 인증
* 필터 => 클라이언트와 자원 사이에서 요청과 응답 정보를 이용해 다양한 처리 (Spring Security는 다양한 기능을 가진 필터 10개 이상 기본 제공 => Security Filter Chain)

> JWT 기반 인증 과정
* 1. 사용자가 로그인 정보와 함께 인증 요청 (HTTP Request) 
* 2. AuthenticationFilter가 요청을 가로채서 UsernamePasswordAuthenticationToken의 인증용 객체 생성 
* 3. AuthenticationManager의 구현체인 ProviderManager에게 UsernamePasswordToken 객체 전달 
* 4. AuthenticationManager는 등록된 DaoAuthenticationProvider 조회하여 인증
* 5. DaoAuthenticationProvider가 UserDetailService 통해 DB에서 사용자 정보 조회
* 6. UserDetailsService는 DB에서 찾은 사용자 정보로 UserDetails 객체 생성 
* 7. DaoAuthenticationProvider는 UserDetails 넘겨받고 사용자 정보를 비교 (로그인 시 입력한 비밀번호랑)
* 8. 인증 완료되면 서버는 JWT 토큰 생성하여 클라이언트에 반환
* => 클라이언트가 JWT 토큰 저장하고, 이후 요청 시마다 JWT 토큰을 HTTP 헤더에 포함하여 서버에 전달 => 서버는 매 요청마다 JWT 토큰 검증하고, 토큰 유효하면 인증된 상태로 처리하여 요청 수행

> ProviderManager는 여러 AuthenticationManager 목록을 가지고 있으며, 객체 전달받으면 순차적으로 각 AuthenticationProvider가 토큰 처리할 수 있는지 확인함 (예를 들어, DaoAuthenticationProvider는 UsernamePasswordAuthenticationToken 처리할 수 있는 AuthenticationProvider)

* JWT는 stateless 인증 방식 (사용자가 인증된 후 서버와의 통신을 위한 인증 수단)
* 사용자가 처음 로그인 할 때는 DB에서 사용자 정보 조회해야 하므로 DaoAuthentication 사용되어 DB 기반 인증 처리
* JwtAuthenticationProvider는 JWT 기반으로 인증 => UsernamePasswordAuthenticationToken 대신 JWT 토큰에서 사용자 정보 추출하여 인증 !! (DB 조회 X, 토큰 자체에 포함된 정보로 인증)

