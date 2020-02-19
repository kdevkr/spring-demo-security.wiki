## 리퍼러 정책
스프링 시큐리티는 리퍼러 정책 헤더를 기본적으로 추가하지 않습니다. 이것은 HttpSecurity를 이용하여 활성화 할 수 있습니다.
```java
http.headers(headers ->
   headers.referrerPolicy(referrerPolicy ->
       referrerPolicy.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.SAME_ORIGIN)));
```