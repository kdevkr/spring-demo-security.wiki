## 스프링 시큐리티 3.2
- 자바 코드 구성 지원
- 크로스 사이트 요청 위조 (CSRF) 방지 지원
- 보안 HTTP 응답 헤더
- @AuthenticationPrincipal 추가
- 동시성 지원
- 서블릿 3.1+ 통합
- 표준 JDK8 리플렉션 지원
- 어노테이션 기반의 변경 지원
- 인터페이스 파라미터 이름 변경
- Spring Data의 @Param 태그와 통합
- RequestMater 구현체 추가
  - MediaTypeRqeustMather
  - OrRequestMatcher
  - AndRequestMatcher
  - NegatedRequestMatcher
- DebugFiler가 요청 헤더를 출력

## 스프링 시큐리티 4.0
- 웹 소켓 지원
- 테스트 지원
- 스프링 데이터 통합
- CSRF 토큰 인수 리졸버
- 더욱 안전한 기본값
- @EnableWebMvcSecurity 제외 및 @EnableWebSecurity로 통합

## 스프링 시큐리티 4.1
- 간단해진 UserDetailsService 자바 구성
- 간단해진 AuthenticationProvider 자바 구성
- LogoutConfigurer를 통한 컨텐트 협상 LogoutSuccessHandler 구성 가능
- SessionManagementConfigurer를 통한 InvalidSessionStrategy 구성 가능
- HttpSecurity.addFilterAt를 사용하여 시큐리티 체인에서 특정 위치에 필터 추가 기능
- ForwardAuthenticationFailureHandler 와 ForwardAuthenticationSuccessHandler 추가
- Authentication.getPrincipal() 변환을 위한 @AuthenticationPrincipal 표현식 속성 지원
- 웹 보안 표현식에서의 경로 변수 지원
- 메소드 보안을 위한 메타 어노테이션
- SCryptPasswordEncoder로 SCrypt 지원
- Pbkdf2PasswordEncoder로 PBKDF2 지원

## 스프링 시큐리티 4.2
- Jackson 지원
- 리퍼러 정책
- HTTP 응답 분할 방지 추가
- @AuthenticationPrincipal의 빈 참조 지원
- ConcurrentSessionFilter의 InvalidSessionStrategy 지원
- CompositeLogoutHandler 추가
- WebSecurityConfigurerAdapter의 사용자 정의 구성
- UserBuilder 추가
- 스프링 5 지원

## 스프링 시큐리티 5.0
> https://docs.spring.io/spring-security/site/docs/5.0.x/reference/htmlsingle/#new

- OAuth 2.0 Login
- 리액티브 스택 지원
  - @EnableWebFluxSecurity
  - @EnableReactiveMethodSecurity
  - WebFlux 테스트 지원
- 모던화된 패스워드 인코딩

## 스프링 시큐리티 5.1
> https://docs.spring.io/spring-security/site/docs/5.1.x/reference/htmlsingle/#new

- UserDetailsPasswordService를 통한 자동 패스워드 스토리지 업그레이드
- OAuth 2.0 Client
  - 사용자 정의 가능한 인증 및 토큰 요청
  - authorization_code 부여 지원
  - client_credentials 부여 지원
- OAuth 2.0 Resource Server
- OAuth2 WebClient 통합 추가
- HTTP 방화벽은 HTTP 동사 변조 및 크로스 사이트 추적으로부터 보호
- RequestMatcher에 의한 AccessDeniedHandler 선택하기 위한 ExceptionTranslationFilter 지원
- 특정 요청 제외를 위한 CSRF 지원
- @Transient 인증 토큰 추가
- 기본 로그인 페이지 모던화
- 환경 변수를 사용한 LDAP 인증 구현

## 스프링 시큐리티 5.2
> https://docs.spring.io/spring-security/site/docs/5.2.x/reference/htmlsingle/#new

- HTTP 보안 DSL안에서 중첩된 빌더 지원
- OAuth 2.0 Client 향상
  - 리소스 소유자 패스워드 자격증명 부여 지원
  - OAuth2AuthorizedClientManager / OAuth2AuthorizedClientProvider 추가
  - AuthorizedClientServiceOAuth2AuthorizedClientManager 추가
- OAuth 2.0 Resource Server 향상
  - 토큰 내부 검사 지원 (불투명 토큰?)
  - 멀티 테넌시 지원
  - 베어러 토큰 전파를 수행하는 ExchangeFilterFunction 추가
- RSocket 지원
- SAML 서비스 프로바이더 지원
- Configuration 클래스의 proxyBeanMethods=false
- 메소드 인수에 대한 @CurrentSecurityContext 추가
- 일반 AuthenticationFilter 추가
- AuthenticationManagerResolver 추가
- Clear-Site-Data 헤더 추가
