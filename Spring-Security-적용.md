### dependency 추가 pom.xml

```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

### SequrityConfig 추가 

```java
package com.common.seq.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SequrityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
	    .authorizeHttpRequests()
            .requestMatchers("/api/v1/auth/**").permitAll()
            .requestMatchers("/swagger-ui/**").permitAll()
            .requestMatchers("/v3/api-docs/**").permitAll()
            .anyRequest().authenticated().and()
            .formLogin().and()
            .csrf().disable()
            .headers()
            .frameOptions().sameOrigin()
            ;
		
        return http.build();
    }
}

```

 - h2-console 사용을 위해 추가 
```
.headers()
   .frameOptions().sameOrigin()
```

### User table 추가 
   - implements UserDetails 
   - getUsername() getPassword()가 security 에서 사용하는 id/password 

```java
public class User extends BaseEntity implements UserDetails{


    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique= true, nullable = false)
    private String email;
    
    @Column(nullable = false)
    private String pwd;
    
    @Column
    private LocalDateTime lastLoginTime;



    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        Collection<GrantedAuthority> collectors = new ArrayList<>();
        collectors.add(() -> {
            return "계정별 등록 권한";
        });

        return collectors;
    }

    @Override
    public String getPassword() {
        return this.pwd;
    }

    @Override
    public String getUsername() {
        return this.email;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }
    
}
```

### UserDetailsService 
   
 - password encoding 안해주면 아래 exception 발생 
      
      java.lang.illegalargumentexception: there is no passwordencoder mapped for the id "null" 


  - db에 저장된 password가 {bcrypt} 시작되는 것 확인

```java
public class UserServiceImpl implements UserDetailsService {
    
    private final UserDAO userDAO;

    @Override
    @Transactional
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        
        User user = userDAO.getUserByEmail(username);
        
        if ( user == null ) throw new UsernameNotFoundException("Not found account.");

        user.setLastLoginTime(LocalDateTime.now());

        return user;
    }

    @Transactional
    public void joinUser(ReqUserDto reqUserDto) {
        
        PasswordEncoder passwordEncoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();

        // log.info("{} {} {}", reqUserDto.getPwd(), reqUserDto.getEmail(), passwordEncoder.encode(reqUserDto.getPwd()));
        
        userDAO.save(User.builder()
                        .pwd(passwordEncoder.encode(reqUserDto.getPwd()))
                        .email(reqUserDto.getEmail())
                        .build());
    }
    
}

```

### login data 사용 
```
        User activeUser = (User)SecurityContextHolder.getContext().getAuthentication().getPrincipal();

        log.info("User increaseSEQ [{}] ", activeUser.getUsername());

```
![image](https://user-images.githubusercontent.com/49774897/230396752-3ef434ea-8e59-4e14-83dc-baa13e769a5c.png)


### successHandler & failureHandler

SimpleUrlAuthenticationSuccessHandler & SimpleUrlAuthenticationFailureHandler를 상속 받아서 구현

SecurityFilterChain option에 successHandler, failureHandler 등록 

```java
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
			.authorizeHttpRequests()
            .requestMatchers("/api/v1/auth/**").permitAll()
            .requestMatchers("/swagger-ui/**").permitAll()
            .requestMatchers("/v3/api-docs/**").permitAll()
            .anyRequest().authenticated().and()
            .formLogin()
            .successHandler(authSuccessHandler)
            .failureHandler(authFailureHandler)
            .and()
            .csrf().disable()
            .headers()
            .frameOptions().sameOrigin()
            ;
		
        return http.build();
    }
```

### login & logout 

기본 제공하는 http://localhost:8080/login, http://localhost:8080/logout 사용

![image](https://user-images.githubusercontent.com/49774897/230613393-c09eea97-4c68-405b-a150-d86ec9186c45.png)
![image](https://user-images.githubusercontent.com/49774897/230614715-f216ff91-11c9-426c-971a-b6b762f01053.png)

