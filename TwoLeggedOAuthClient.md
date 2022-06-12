# Configuration
```java
@Configuration
public class ApplicationConfig {
    public static final String INDEED_SECURE_HOST_NAME = "https://secure.indeed.com";

    @Bean
    TwoLeggedOAuthClient twoLeggedOAuthClient() throws IOException, GeneralException {
        return create2LeggedOAuth2Client(
                clientId,
                clientSecret,
                INDEED_SECURE_HOST_NAME);
    }
}
```

# Examples

## Request Access Token
```java
public class Example {
    @Autowired
    TwoLeggedOAuthClient twoLeggedOAuthClient;

    OIDCTokens get2LeggedAccessToken() throws IOException, ParseException {
        return twoLeggedOAuthClient.getAppOAuthCredentials(new String[] {EMPLOYER_ACCESS});
    }
}
```

## Represent Employer (Get Employer Access Token)
```java
public class Example {
    @Autowired
    TwoLeggedOAuthClient twoLeggedOAuthClient;

    OIDCTokens get2LeggedEmployerToken(final String employerId) throws IOException, ParseException {
        return twoLeggedOAuthClient.getEmployerOAuthCredentials(employerId, new String[] {EMPLOYER_ACCESS});
    }
}
```