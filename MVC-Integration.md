## MvcRequestMatcher
스프링 시큐리티는 `MvcRequestMatcher`를 사용하여 URL에서 스프링 MVC가 일치하는 방식과 긴밀하게 통합됩니다. 이는 보안 규칙으로 요청을 처리하는 데 사용되는 로직과 일치하도록 도움을 줍니다.

`MvcRequestMatcher`를 사용하려면 스프링 보안 구성을 DispatherServlet과 동일한 ApplicationContext에 배치해야합니다. 스프링 시큐리티의 `MvcRequestMatcher`는 `HandlerMappingIntorspector` 빈이 매치를 수행하는데 사용되는 스프링 MVC 구성에 의해 등록될 것을 예상하기 때문입니다.

> 항상 HttpServletRequest 및 메소드 보안에서 일치시켜 권한 부여 규칙을 제공하는 것을 권장합니다.
> HttpServletRequest에서 일치하여 권한 부여 규칙을 제공하면 코드 경로에서 먼저 발생하여 공격에 대한 영역을 줄일 수 있습니다.
> 메소드 보안은 누군가가 웹 권한 부여 규칙을 무시한 경우에도 애플리케이션의 보안을 유지합니다.

```java
protected configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests(authorizeRequests ->
            authorizeRequests
                .antMatchers("/admin").hasRole("ADMIN")
        );
}
```
이 방식의 문제점은 보안 규칙이 오직 `/admin`을 보호한다는 것입니다.
대신에 스프링 시큐리티의 `MvcRequestMatcher`를 활용하면 스프링 MVC이 매치하는 URL을 보호할 수 있습니다.

```java
protected configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests(authorizeRequests ->
            authorizeRequests
                .mvcMatchers("/admin").hasRole("ADMIN")
        );
}
```

## @AuthenticationPrincipal
스프링 시큐리티는 스프링 MVC 매개변수에 현재 `Authentication.getPrincipal()`를 자동으로 리졸버하는  `AuthenticationPrincipalArgumentResolver`를 제공합니다. `@EnableWebSecurity`를 사용하면 자동으로 스프링 MVC 구성에 추가됩니다.

