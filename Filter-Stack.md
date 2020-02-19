> https://docs.spring.io/spring-security/site/docs/5.2.2.RELEASE/reference/html5/#filter-stack

## 표준 필터 별칭 및 순서
아래는 필터 체인에서 발생하는 순서대로 나열된 필터입니다.

|별칭|필터 클래스|속성|
|---|---|---|
|CHANNEL_FILTER|ChannelProcessingFilter|http/intercept-url@requires-channel|
|SECURITY_CONTEXT_FILTER|SecurityContextPersistenceFilter|http|
|CONCURRENT_SESSION_FILTER|ConcurrentSessionFilter|session-management/concurrency-control|
|HEADERS_FILTER|HeaderWriterFilter|http/headers|
|CSRF_FILTER|CsrfFilter|http/csrf|
|LOGOUT_FILTER|LogoutFilter|http/logout|
|X509_FILTER|X509AuthenticationFilter|http/x509|
|PRE_AUTH_FILTER|AbstractPreAuthenticatedProcessingFilter Subclasses|N/A|
|CAS_FILTER|CasAuthenticationFilter|N/A|
|FORM_LOGIN_FILTER|UsernamePasswordAuthenticationFilter|http/form-login|
|BASIC_AUTH_FILTER|BasicAuthenticationFilter|http/http-basic|
|SERVLET_API_SUPPORT_FILTER|SecurityContextHolderAwareRequestFilter|http/@servlet-api-provision|
|JAAS_API_SUPPORT_FILTER|JaasApiIntegrationFilter|http/@jaas-api-provision|
|REMEMBER_ME_FILTER|RememberMeAuthenticationFilter|http/remember-me|
|ANONYMOUS_FILTER|AnonymousAuthenticationFilter|http/anonymous|
|SESSION_MANAGEMENT_FILTER|SessionManagementFilter|session-management|
|EXCEPTION_TRANSLATION_FILTER|ExceptionTranslationFilter|http|
|FILTER_SECURITY_INTERCEPTOR|FilterSecurityInterceptor|http|
|SWITCH_USER_FILTER|SwitchUserFilter|N/A|

사용자 정의 필터를 만드는 경우 위에 나열된 특정 필터 사이에 추가할 수 있습니다. 단, 같은 위치에 필터가 추가되는 것을 방지하기 위해 교체하기 원하는 필터를 제거하길 바랍니다. 또한, `http`로 만들어지는 `SecurityContextPersistenceFilter`, `ExceptionTranslationFilter` 또는 `FilterSecurityInterceptor` 필터의 경우 교체할 수 없습니다. 기본으로 추가되는 다른 필터는 비활성화 할 수 있습니다. `AnonymousAuthenticationFilter`는 기본으로 추가되며 세션 수정 보호를 비활성화하는 경우 `SessionManagementFilter`가 필터 체인에 추가됩니다.

