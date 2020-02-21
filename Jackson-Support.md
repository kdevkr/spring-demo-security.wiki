## Jackson 지원
스프링 시큐리티는 스프링 시큐리티와 연관된 클래스를 저장하기 위한 Jackson 지원을 추가했습니다. 이것은 분산화된 세션으로 동작할때 스프링 시큐리티 관련 클래스를 직렬화화는 성능을 향상시킵니다. 이를 사용하기 위해서 Jackson 모듈에 `SecurityJackson2Modules.getModules(ClassLoader)`를 등록하세요.

```java
ObjectMapper mapper = new ObjectMapper();
ClassLoader loader = getClass().getClassLoader();
List<Module> modules = SecurityJackson2Modules.getModules(loader);
mapper.registerModules(modules);

// ... use ObjectMapper as normally ...
SecurityContext context = new SecurityContextImpl();
// ...
String json = mapper.writeValueAsString(context);
```