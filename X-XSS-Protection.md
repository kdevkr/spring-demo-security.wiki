## X-XSS-Protection
스프링 시큐리티는 기본적으로 X-XSS-Protection 헤더를 설정하여 브라우저에게 XSS 공격에 대해 차단하라고 지시를 내립니다.
단, XSS 공격에 대한 차단은 브라우저에게 위임하므로 별도의 애플리케이션 XSS 필터를 적용하는 것을 추천합니다.

> https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/X-XSS-Protection