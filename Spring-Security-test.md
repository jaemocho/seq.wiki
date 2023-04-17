### @WithSecurityContext를 이용한 test 진행 

- 공식 문서 
https://docs.spring.io/spring-security/site/docs/4.2.x/reference/html/test-method.html

 Custom Annotation 만들어서 Authentication 객체를 바인딩

 Authentication token 생성 후 SecurityContext에 추가 

### Custom Annotation 생성 
```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

import org.springframework.security.test.context.support.WithSecurityContext;

@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithAuthUserSecurityContextFactory.class)
public @interface WithAuthUser {
    
    String email();

    String role();
}

```

### WithSecurityContextFactory 구현

```java
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContext;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.test.context.support.WithSecurityContextFactory;

import com.common.seq.data.entity.User;

public class WithAuthUserSecurityContextFactory implements WithSecurityContextFactory<WithAuthUser> {

    @Override
    public SecurityContext createSecurityContext(WithAuthUser annotation) {
        String email = annotation.email();
        
        User authUser = User.builder()
                         .email(email)
                         .build();

        UsernamePasswordAuthenticationToken token = 
          new UsernamePasswordAuthenticationToken(authUser, "password", null);
        SecurityContext context = SecurityContextHolder.getContext();

        context.setAuthentication(token);
        
        return context;
    }
    
}
```

### test 코드에 Custom Annotation으로 인증정보 추가 

- @WithAuthUser(email = "test@gmail.com", role = "ROLE_USER") 
- class/method level 모두 가능

```java
@Transactional
@AutoConfigureMockMvc
@SpringBootTest(webEnvironment = WebEnvironment.MOCK) 
@WithAuthUser(email = "test@gmail.com", role = "ROLE_USER") 
public class ShortenUrlControllerTest {
    
    @Autowired
	private MockMvc mockMvc;

    @Test
	public void getShortenUrl_test() throws Exception{

		String content = "www.naver.com";
		
		ResultActions resultAction = mockMvc.perform(get("/api/v1/shorten-url/")
                .param("originUrl", content)
				.contentType(MediaType.TEXT_PLAIN_VALUE)
				.accept(MediaType.APPLICATION_JSON_VALUE));

		resultAction
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.orgUrl").value("www.naver.com"))
        .andExpect(jsonPath("$.shortenUrl", containsString("https://me2.do")))
		
		.andDo(MockMvcResultHandlers.print());

    }
}
```
