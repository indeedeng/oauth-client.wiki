# Configuration

## Config Validator
```java
@Configuration
public class ApplicationConfig {

    @Bean
    IndeedAccessTokenValidator indeedAccessTokenValidator() {
        return IndeedAccessTokenValidator.create(clientId);
    }
}
```

## Config AccessToken
`final IndeedAccessToken accessToken = new IndeedAccessToken(rawAccessToken)`

# Examples

## Validate Access Token
```java
public class Example {
    @Autowired
    IndeedAccessTokenValidator indeedAccessTokenValidator;

    IndeedAccessTokenClaimsSet validate(final IndeedAccessToken accessToken, new String[] {"email", "offline_access"}) throws BadIndeedAccessTokenException {
        return this.indeedAccessTokenValidator.validate(accessToken)
    }
}
```