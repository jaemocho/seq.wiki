### @Profile

- @Profile("dev") 형태로 사용, @Profile("local") 형태로 사용  

```java
@Slf4j
@Profile("dev")
@Configuration
public class DevConfiguration implements EnvConfiguration {
    
    @Value("${common.loading.message}")
    private String message;

    @Override
    @Bean
    public String getMessage() {
        log.info("[DevConfiguration]");
        return message;
    }
    
}
```

```java
@Slf4j
@Profile("local")
@Configuration
public class LocalConfiguration implements EnvConfiguration {
    
    @Value("${common.loading.message}")
    private String message;

    @Override
    @Bean
    public String getMessage() {
        log.info("[LocalConfiguration]");
        return message;
    }
    
}
```
- application-dev.properties, application-local.properties 와 각각 매핑 

![image](https://user-images.githubusercontent.com/49774897/230382845-a28823e8-e8f4-428e-a84f-9b4601cb2540.png)

### profile 지정 

- application.properties에 spring.profiles.active=dev 지정

- -Dspring.profiles.active=dev option 사용

### env 확인 

- Environment 객체를 통해 확인

```java
public class ProfileManager {
    
    private final Environment environment;

    public void getActiveProfiles() {
        for (String profileName : environment.getActiveProfiles()) {
            log.info("Currently active profile - {} ", profileName);
        }
    }
}

```

- app start 시 logging 

```java
@SpringBootApplication
public class SeqApplication {

	@Autowired
	public SeqApplication(EnvConfiguration envConfiguration, ProfileManager profileManager) {
		log.info(envConfiguration.getMessage());
		profileManager.getActiveProfiles();
	}

	public static void main(String[] args) {
		SpringApplication.run(SeqApplication.class, args);
	}
}
```

![image](https://user-images.githubusercontent.com/49774897/230384067-bd8d9ea8-a44a-40cb-9831-a59d3e253f11.png)
