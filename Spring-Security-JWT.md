### dependency

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>

				<!-- jwt token -->
		<dependency>
			<groupId>io.jsonwebtoken</groupId>
			<artifactId>jjwt-api</artifactId>
			<version>0.11.2</version>
		</dependency>
		<dependency>
			<groupId>io.jsonwebtoken</groupId>
			<artifactId>jjwt-impl</artifactId>
			<version>0.11.2</version>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>io.jsonwebtoken</groupId>
			<artifactId>jjwt-jackson</artifactId>
			<version>0.11.2</version>
			<scope>runtime</scope>
		</dependency>
```

### UserDetails & UserDetailsService 생성 

 - Spring Security 적용에 작성되어있어 생략
[Spring Security 적용](/jaemocho/seq/wiki/Spring-Security-적용)

```java
public class UserServiceImpl implements UserDetailsService {
}


public class User extends BaseEntity implements UserDetails{
  @Override
  public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
  }
}
```

### SequrityConfig 설정 변경
 - session을 사용하지 않음, sessionCreationPolicy.STATELESS
 - cors filter 추가 
 - token의 유효성을 검증하고 SecurityContextHolder에 authentication을 등록해주는 custom filter(JWTAuthenticationFilter)를 추가 

```java
@RequiredArgsConstructor
@Configuration
@EnableWebSecurity
public class SequrityConfig {

    // private final AuthFailureHandler authFailureHandler;
    
    // private final AuthSuccessHandler authSuccessHandler;

    private final JWTProvider jwtProvider;

    private final CorsFilter corsFilter;


    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            
            // jwt 사용으로 form login 관련 부분 disable 및 customhandler 주석 처리
            .formLogin().disable()
            .httpBasic().disable()
            // .successHandler(authSuccessHandler)
            // .failureHandler(authFailureHandler)

            // enable h2-console
            .headers()
            .frameOptions()
            .sameOrigin()

            // session 사용 안함
            .and()
            .sessionManagement() 
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS)

            // api 경로 
            .and()
            .authorizeHttpRequests()
            .requestMatchers("/api/v1/auth/**").permitAll()
            .requestMatchers("/swagger-ui/**").permitAll()
            .requestMatchers("/v3/api-docs/**").permitAll()
            .anyRequest().authenticated()

            .and()
            .addFilter(corsFilter)
            .addFilterBefore(new JWTAuthenticationFilter(jwtProvider)
                        , UsernamePasswordAuthenticationFilter.class)
            
            // 상세한 인증/인가 관련 핸들링이 필요할 때 작성
            // .exceptionHandling()
            // .authenticationEntryPoint(jwtAuthenticationEntryPoint) // 인증 실패 시 핸들링 implements AuthenticationEntryPoint 
            // .accessDeniedHandler(jwtAccessDeniedHandler) // 인가 실패 시 핸들링 implements AccessDeniedHandler 

            ;
		
        return http.build();
    }

}
```

### JWTProvider 작성 

 - jwt 생성/검증, Authentication 생성 
 - JWTAuthenticationFilter 에서 token 검증 및 Authentication 생성 시 사용

```java
@Slf4j
@RequiredArgsConstructor
@Component
public class JWTProvider {
    
    protected static final String AUTHORITIES_KEY = "auth";

    @Value("${jwt.secret}")
    private String secret;
    
    @Value("${jwt.access-token-validity-in-seconds}")
    private long accessTokenValidityInseconds;

    protected Key key;

    @PostConstruct
    protected void init() {
        secret = Base64.getEncoder().encodeToString(secret.getBytes());
        this.key = Keys.hmacShaKeyFor(secret.getBytes());
    }
    

    // 토큰 생성
    public String createToken(Authentication authentication) {
        
        String authorities = authentication.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.joining(","));

        Date now = new Date();

        return Jwts.builder()
                .setSubject(authentication.getName())
                .claim(AUTHORITIES_KEY, authorities)
                .setIssuedAt(now) // 토큰 발행 시간 정보
                .setExpiration(new Date(now.getTime() + accessTokenValidityInseconds)) // set Expire Time
                .signWith(key, SignatureAlgorithm.HS256)  // 사용할 암호화 알고리즘과
                // signature 에 들어갈 secret값 세팅
                .compact();
    }

    public Authentication getAuthentication(String token) {
        Claims claims = Jwts
        .parserBuilder()
        .setSigningKey(key)
        .build()
        .parseClaimsJws(token)
        .getBody();

        // 디비를 거치지 않고 토큰에서 값을 꺼내 바로 시큐리티 유저 객체를 만들어 Authentication을 만들어 반환하기에 유저네임, 권한 외 정보는 알 수 없다.
        User user = User.builder()
                        .email(claims.getSubject())
                        .build();

        return new UsernamePasswordAuthenticationToken(user, token, null);
    }

    public boolean validateToken(String token) {
        try {
            Jwts.parserBuilder()
                .setSigningKey(key)
                .build()
                .parseClaimsJws(token)
                .getBody();
            return true;
        } catch (io.jsonwebtoken.security.SecurityException | MalformedJwtException e) {
            log.info("잘못된 JWT 서명입니다.");
        } catch (ExpiredJwtException e) {
            log.info("만료된 JWT 토큰입니다.");
        } catch (UnsupportedJwtException e) {
            log.info("지원되지 않는 JWT 토큰입니다.");
        } catch (IllegalArgumentException e) {
            log.info("JWT 토큰이 잘못되었습니다.");
        }
        return false;
    }
}

```

### JWTAuthenticationFilter 작성

 - UsernamePasswordAuthenticationFilter 전에 수행 되며 jwt 검증 및 Authentication 등록해주는 역할 
 - SecurityFilterChain 옵션을 통해 UsernamePasswordAuthenticationFilter.class 앞에 추가 
   - .addFilterBefore(new JWTAuthenticationFilter(jwtProvider), UsernamePasswordAuthenticationFilter.class)

```java
@Slf4j
@RequiredArgsConstructor
public class JWTAuthenticationFilter extends GenericFilterBean {

    private final JWTProvider jwtProvider;

    public static final String AUTHORIZATION_HEADER = "Authorization";

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        String token = resolveToken((HttpServletRequest)request);

        // 토큰에 이상이 없으면 
        // UsernamePasswordAuthenticationToken 을 생성해서 SecurityContextHolder 에 등록 
        // UsernamePasswordAuthenticationToken AbstractAuthenticationToken 상속 받고 Authentication 구현 
        if ( token != null && jwtProvider.validateToken(token)) {
            Authentication authentication = jwtProvider.getAuthentication(token);

            SecurityContextHolder.getContext().setAuthentication(authentication);
        }

        chain.doFilter(request, response);
    }

    private String resolveToken(HttpServletRequest request) {
        return request.getHeader(AUTHORIZATION_HEADER);
    }
    
}
```

### CorsFilter 작성 및 등록 

 - cors 정책 등록
 - SecurityFilterChain 옵션을 통해 등록
   - .addFilter(corsFilter)

```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsFilter corsFilter() {
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        
        CorsConfiguration config = new CorsConfiguration();
        
        config.setAllowCredentials(true);
        config.addAllowedOrigin("*");
        config.addAllowedHeader("*");
        config.addAllowedMethod("*");

        source.registerCorsConfiguration("/api/**", config);
        return new CorsFilter(source);
    }
}
```

### createToken method 작성 

 - UserServiceImpl, service layer에 작성 

```
 1. controller에서 넘겨 받은 username, password를 사용해 UsernamePasswordAuthenticationToken 생성
 2. authenticationManager를 통해 인증과정(loadUserByUsername) 진행 후 authentication 생성
 3. 권한 문제 없으면 SecurityContextHolder에 등록 
```

```java
    public String createToken(ReqUserDto reqUserDto) {
        
        loadUserByUsername(reqUserDto.getEmail());

        UsernamePasswordAuthenticationToken authenticationToken =
                new UsernamePasswordAuthenticationToken(reqUserDto.getEmail(), reqUserDto.getPwd());

        // 인증매니저를 빌드한 후 인증 진행
        // authenticate 수행 시 loadUserByUsername 실행 
        // authenticationToken 의 user/password 정보로 인증을 진행 문제 없으면 authentication 을 반환 
        Authentication authentication = authenticationManagerBuilder.getObject().authenticate(authenticationToken);

        return jwtProvider.createToken(authentication);

    }
```

### UserController 작성 

```java
@RequiredArgsConstructor
@RestController
@RequestMapping("/api/v1/auth")
public class UserController {
 
    private final UserServiceImpl userServiceImpl;

    @PostMapping("/join")
    public ResponseEntity<?> join(@RequestBody ReqUserDto reqUserDto) {
        
        userServiceImpl.joinUser(reqUserDto);

        return new ResponseEntity<>("SUCCESS", HttpStatus.OK); 
    }

    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody ReqUserDto reqUserDto) {

        return new ResponseEntity<>(userServiceImpl.createToken(reqUserDto), HttpStatus.OK); 
    }
}
```

### login 및 인증 처리

- login 

![image](https://user-images.githubusercontent.com/49774897/230772099-6835482f-2a3f-4914-a7ef-1eaa7938f8ce.png)

- 인증 처리 

![image](https://user-images.githubusercontent.com/49774897/230772175-2ddd3342-bd99-4f5c-9093-1e68e56788a0.png)


### Refresh Token 적용 후 login 및 인증 처리

- login 

![image](https://user-images.githubusercontent.com/49774897/231060565-fa5617d2-1548-4d4e-99dc-2afe7f83ce12.png)

- 인증 처리

![image](https://user-images.githubusercontent.com/49774897/231060916-ac8d94d4-01ba-426d-85cc-d9f39d3a8437.png)


