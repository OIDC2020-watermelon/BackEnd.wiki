[API 문서 보기](http://27.96.135.244:8081/swagger-ui.html)

### /auth/signin
> 관리자 로그인입니다. 로그인 후 jwt 토큰을 발행합니다.

### /auth/signin/{provider}
>소셜(네이버) 로그인입니다. 로그인 후 jwt 토큰을 발행합니다.

### /auth/user       
> jwt토큰을 헤더 값으로 받으면 인증 후 회원 정보를 가져옵니다.       
       
### /auth/user       
> 인증받은 회원의 정보 수정       
       
### /auth/user       
> 인증받은 회원의 탈퇴       
       
## 다른 Service에서 호출       
### /auth/user/{id}        
> 회원 단건 조회       
       
### /auth/userId       
> 회원 아이디 & 이름 단건 조회       
       
### /auth/userRoles       
> 회원 아이디 & 권한 단건 조회 - 관리자 권한 확인 후 관리자 페이지에 접근 가능합니다