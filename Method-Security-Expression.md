본 페이지는 스프링 시큐리티가 지원하는 메소드 보안 표현식에 대해서 설명합니다.

## 메소드 보안이란 무엇인가?
메소드에 대한 보안을 지원하기 위해서 스프링 시큐리티가 2.0+ 부터 추가된 보안 적용 방식입니다. `@Secured` 어노테이션으로 알려진 `JSR-250` 어노테이션에 대한 지원을 제공합니다. 또한, 3.0+부터는 새로운 표현식 기반의 어노테이션을 추가했습니다. AspectJ 스타일의 포인트 컷을 사용해서 서비스 계층에서 복수의 빈들을 보안할 수 있게됩니다.


## 표현식 기반의 접근 제어
스프링 시큐리티 3.0+부터 `Spring EL` 표현식을 사용해 권한 부여 매커니즘을 적용할 수 있습니다. 표현식 기반의 접근 제어는 동일한 아키텍처를 기반으로 하지만 복잡한 Boolean 로직을 단일 표현식으로 캡슐화 합니다.

### 일반 내장된 표현식
`SecurityExpressionRoot`는 최상위 표현식 오브젝트를 위한 기초 클래스입니다. 이 클래스는 웹 과 메소드 보안에 사용할 수 있는 몇가지 일반 표현식을 제공합니다.

**Table 1. 일반 내장 표현식**
|표현식|설명|
|---|---|
|`hasRole(String role)`|현재 인증 주체가 특정 롤을 가지면 `true`를 리턴합니다. <br/> 예를 들어, `hasRole('admin')` <br/> 기본적으로 적용된 롤이 'ROLE_'로 시작하지 않으면 'ROLE_'이 앞에 추가됩니다. `DefaultWebSecurityExpressionHandler`의 `defaultRolePrefix`를 수정해서 커스터마이징 할 수 있습니다.|
|`hasAnyRole(String... roles)`|현재 인증 주체가 적용된 롤들 중에서 하나 이상을 가지면 `true`를 리턴합니다. <br/> 예를 들어, `hasAnyRole('admin', 'user')`|
|`hasAuthority(String authority)`|현재 인증 주체가 특정 권한을 가지면 `true`를 리턴합니다. <br/> 예를 들어, `hasAuthority('read')|
|`hasAnyAuthority(String... authorities)`|현재 인증 주체가 적용된 권한 중에서 하나 이상을 가지만 `true`를 리턴합니다. <br/> 예를 들어, `hasAnyAuthority('read', 'write')`|
|`principal`|현재 사용자를 표현하는 인증 주체 오브젝트에 직접적으로 접근할 수 있습니다.|
|`authentication`|`SecurityContext`으로부터 현재 `Authentication` 오브젝트를 얻어 직접적으로 접근할 수 있습니다.|
|`permitAll`|항상 `true`로 평가합니다.|
|`denyAll`|항상 `false`로 평가합니다.|
|`isAnonymous()`|현재 인증 주체가 익명의 사용자인 경우 `true`를 리턴합니다.|
|`isRememberMe()`|현재 인증 주체가 리멤버-미 사용자인 경우 `true`를 리턴합니다.|
|`isAuthenticated()`|현재 사용자가 익명이 아닌 경우 `true`를 리턴합니다.|
|`isFullyAuthenticated()`|현재 사용자가 익명이 아니거나 리멤버-미 사용자이면 `true`를 리턴합니다.|
|`hasPermission(Object target, Object permission)`|현재 사용자가 주어진 퍼미션에 대해 제공된 타겟에 접근할 수 있으면 `true`를 리턴합니다. <br/> `hasPermission('domainObject', 'read')`|
|`hasPermission(Object targetId, String targetType, Object permission)`|현재 사용자가 주어진 퍼미션에 대해 제공된 타겟에 접근할 수 있으면 `true`를 리턴합니다. <br/> `hasPermission(1, 'com.example.domain.Message', 'read')`|

### 웹 보안 표현식

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http.authorizeRequests()
            .antMatchers("/admin/**").access("hasRole('admin') and hasIpAddress('192.168.1.0/24')");
}
```

## 참고
- [Method Security](https://docs.spring.io/spring-security/site/docs/current/reference/html5/#jc-method)
- [Expression-Based Access Control](https://docs.spring.io/spring-security/site/docs/current/reference/html5/#el-access)