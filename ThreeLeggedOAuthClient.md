# Configuration
```java
@Configuration
public class ApplicationConfig {
    public static final String INDEED_SECURE_HOST_NAME = "https://secure.indeed.com";
    @Bean
    ThreeLeggedOAuthClient threeLeggedOAuthClient() throws IOException, GeneralException {
        return create3LeggedOAuth2Client(
                clientId,
                clientSecret,
                INDEED_SECURE_HOST_NAME);
    }
}
```

# Examples

## Get *Request an Authorization Code Link*
```java
public class Example {
    @Autowired
    ThreeLeggedOAuthClient threeLeggedOAuthClient;

    URI get3LeggedOAuthCodeUrl(final String state) throws URISyntaxException {
        return new ResponseEntity<>(
                threeLeggedOAuthClient.getAuthorizeUrl(
                        state,
                        new String[]{EMAIL, OFFLINE_ACCESS, EMPLOYER_ACCESS},
                        null,
                        clientRedirectUrl),
                HttpStatus.OK);
    }
}
```

## Request Access Token
```java
public class Example {
    @Autowired
    ThreeLeggedOAuthClient threeLeggedOAuthClient;
    @Autowired
    TwoLeggedOAuthClient twoLeggedOAuthClient;

    OIDCTokens get3LeggedAccessToken(final String code) throws IOException, URISyntaxException, ParseException {
        return threeLeggedOAuthClient.getUserOAuthCredentials(code, clientRedirectUrl);
    }

    OIDCTokens get2LeggedAccessToken() throws IOException, ParseException {
        return twoLeggedOAuthClient.getAppOAuthCredentials(new String[] {EMPLOYER_ACCESS});
    }
}
```

## Represent Employer (Get Employer Access Token)
```java
public class Example {
    @Autowired
    ThreeLeggedOAuthClient threeLeggedOAuthClient;

    OIDCTokens get3LeggedEmployerToken(final String code, final String employerId) throws URISyntaxException, IOException, ParseException {
        return threeLeggedOAuthClient.getEmployerOAuthCredentials(code, clientRedirectUrl, employerId);
    }
}
```

## Refresh Access Token
```java
public class Example {
    @Autowired
    ThreeLeggedOAuthClient threeLeggedOAuthClient;

    OIDCTokens refresh3LAccessToken(final String refreshToken) throws IOException, ParseException {
        return threeLeggedOAuthClient.refreshOAuthCredentials(refreshToken);
    }
}
```