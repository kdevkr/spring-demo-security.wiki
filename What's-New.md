What's New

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
