I transcribed some of the notes I made while working on the JWT proof of concept. Accuracy not guaranteed.

# Spring Security Overview
>This basic overview draws heavily from this [comprehensive reference](https://docs.spring.io/spring-security/site/docs/5.0.0.RELEASE/reference/html5/) and this [architecture overview](https://spring.io/guides/topicals/spring-security-architecture/)

## Core Components

### AuthenticationManager
`AuthenticationManager` is the main strategy interface for authentication. It declares a single method:
`Authentication authenticate(Authentication authentication) throws AuthenticationException`
with three possible outcomes:
1. If the input represents a valid principal, return an `Authentication`
2. If the input does NOT represent a valid principal, throw an `AuthenticationException`
3. Return null if it can't decide

>Principal: The application or user that is trying to log into the application

### ProviderManager

`AuthenticationManager` is commonly implemented by a `ProviderManager` which delegates to a chain of `AuthenticationProvider`. Each provider overrides `boolean supports(Class<?> c)` where it defines the `Authentication` types it supports. For example, you may configure one `AuthenticationProvider` to handle authentication with username and password and another to handle tokens.

### SecurityContextHolder/SecurityContext
`SecurityContextHolder` is "the most fundamental object". Stores details of the present security context of the application, including details of the principal currently using the application. `SecurityContextHolder` is available to all methods in the current thread.

## Spring Security Filters

Spring security is based on Servlet Filters. In the contexts of Servlets, filters are objects that intercept requests and responses to transform or use the information within. When the client sends a request to the server, the Servlet container applies one or more filters in a chain based on the requested URI.

### DelegatingFilterProxy

Spring security exists as a single filter in this chain. More specifically, it exists as a `DelegatingFilterProxy`. This proxy bridges the servlet container (e.g. Tomcat) and the Spring IOC container (the container that manages beans, dependency injection, etc.). `DelegatingFilterProxy` is added to *web.xml* and finds a real filter implementation at runtime. This abstraction allows the implementation to be managed by the Spring container where it can leverage nice spring features such as dependency injection.

>While you can technically add filters directly to the servlet container via web.xml, using DelegatingFilterProxy as a single entry point will make your life easier by allowing you to manage your security beans exclusively from within your application context.

### FilterChainProxy

The `DelegatingFilterProxy` delegates to a `FilterChainProxy` which lives within the spring container. `FilterChainProxy` contains a list of filter chains which correspond ant matchers for the requested uri. You manually configure these matchers in your application. Be advised that FilterChainProxy will only match one filter chain, so it is important to order your matchers by specificity with the most specific matchers placed first.

>Note: Standard filter lifecycle methods are not invoked on filter chain filters. Instead, use the app context lifecycle interface.

### Filter Chains
Each filter chain may include as many as ten different filters which can be adapted to suit the security needs of your application. Be aware that there is a delicate ordering to these filters which ensures that each filter's dependencies are in place before they are applied. This generally shouldn't be a problem as spring will automatically place your filters in the correct position when you override one of the provided classes. More information about available filters and their ordering requirements can be found [in the reference document](https://docs.spring.io/spring-security/site/docs/5.0.0.RELEASE/reference/htmlsingle/#filter-ordering). Fortunately, not every filter is required in every filter chain, and spring provides sensible defaults for the filters that are, so you won't need to provide a custom implementation for every possible filter.

### UsernamePasswordAuthenticationFilter
`UsernamePasswordAuthenticationFilter` is the most commonly used of the possible authentication processing mechanisms (others include [CasAuthenticationFilter](https://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/apidocs/org/springframework/security/cas/web/CasAuthenticationFilter.html), [BasicAuthenticationFilter](https://docs.spring.io/spring-security/site/docs/4.1.0.RELEASE/apidocs/org/springframework/security/web/authentication/www/BasicAuthenticationFilter.html), etc). This filter calls a configured `AuthenticationManager` to process each request. If the authentication succeeds, the `authenticate()` call will return an `Authentication` object that contains a token representing the newly-authenticated principal. This `Authentication` is then passed into the `SecurityContext`. **This step is important**.


Following the authentication attempt, the filter redirects to a new destination using one of two strategy interfaces:
1. `AuthenticationSuccessHandler`: called on successful authentication. The default implementation for this strategy is `SavedRequestAwareAuthenticationSuccessHandler` which redirects to the original destination the user requested

2. `AuthenticationFailureHandler`: invoked if authentication fails


## Code Examples

#### Creating a custom UsernamePasswordAuthenticationFilter
```Java
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.security.core.context.SecurityContextHolder;
public class CustomAuthenticationFilter extends UsernamePasswordAuthenticationFilter {

	@Autowired
    private AuthenticationManager authManager;

    @Override
    public Authentication attemptAuthentication(HttpServletRequest req, HttpServletResponse res)
    		throws AuthenticationException {
        // Extract username and password from the request
        // Assume user entity is defined elsewhere. Perhaps this is a JPA entity.
        UserEntity user = new ObjectMapper().readValue(req.getInputStream(), UserEntity.class);

        return authManager.authenticate(
        	new UsernamePasswordAuthenticationToken(
            	user.getUsername(),
                user.getPassword()
            )
        )

	@Override
    protected void successfulAuthentication(HttpServletRequest request,
    										HttpServletResponse response,
                                            FilterChain chain, Authentication authResult)
                                            throws IOException, ServletException {
		SecurityContextHolder.getContext().setAuthentication(authResult);
	}

}
```
#### Configuring a filter chain
```Java
import org.springframework.security.config.annotation.web.configuration.*;
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers("/public").permitAll()  // All requests to URIs matching /public are permitted
                .anyRequest().authenticated();       // All other requests require authentication
                .and()
                .addFilter(new CustomAuthenticationFilter());
    }
}
```
