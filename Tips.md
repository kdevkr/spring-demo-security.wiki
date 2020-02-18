
#### 이미 인증된 사용자의 정보 또는 권한을 변경하고 싶어요
우리는 SecurityContextHolder를 이용하여 보안 컨텍스트를 가져오고 Authentication 객체를 저장할 수 있다는 것을 확인했습니다. 그러면 우리는 Authentication 객체의 이미 인증된 사용자의 정보를 활용하여 새로운 Authentication 객체를 만들어서 저장하면 됩니다.

첫째, 인증된 사용자의 Authentication 가져오기
둘째, 인증된 사용자의 변경된 사용자 정보 가져오기
셋째, 인증된 사용자의 이름(Username)과 크레덴셜(Credentials)으로 새로운 Authentication 발급
넷째, 보안 컨텍스트에 저장된 Authentication 교체

```java

```