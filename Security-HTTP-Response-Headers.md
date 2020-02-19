> https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#headers

## Default Headers
```sh
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
```

## X-XSS-Protection
스프링 시큐리티는 기본적으로 X-XSS-Protection 헤더를 설정하여 브라우저에게 XSS 공격에 대해 차단하라고 지시를 내립니다.
단, XSS 공격에 대한 차단은 브라우저에게 위임하므로 별도의 애플리케이션 XSS 필터를 적용하는 것을 추천합니다.

> https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/X-XSS-Protection

## Referrer Policy
스프링 시큐리티는 리퍼러 정책 헤더를 기본적으로 추가하지 않습니다. 이것은 HttpSecurity를 이용하여 활성화 할 수 있습니다.
```java
http.headers(headers ->
   headers.referrerPolicy(referrerPolicy ->
       referrerPolicy.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.SAME_ORIGIN)));
```