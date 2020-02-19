## 패스워드 인코딩
spring-security-crypto 모듈의 password 패키지는 패스워드 인코딩을 위한 지원을 제공합니다.

```java
public interface PasswordEncoder {
    String encode(String rawPassword);
    boolean matches(String rawPassword, String encodedPassword);
}
```