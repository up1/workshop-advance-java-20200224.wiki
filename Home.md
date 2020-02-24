# Workshop :: TDD with Spring Boot

## Step 1 :: Create Spring boot project
Create from [Spring Initializr](https://start.spring.io/) with some dependencies
* Web
* Spring Data JPA
* H2
* Lombok

## Step 2 :: Let's start with Spring Boot
* [Spring Boot Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/html/)
* [Structuring Your Code](https://docs.spring.io/spring-boot/docs/current/reference/html/using-spring-boot.html#using-boot-structuring-your-code)
* [Testing](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-testing)

## Step 3 :: Controller Testing with @SpringBootTest + TestRestTemplate
* MOCK
* RANDOM_PORT
* DEFINED_PORT
* NONE

Create new controller = UserController.java
```
@RestController
public class UserController {

    @GetMapping("/user/{id}")
    public UserResponse getUserById(@PathVariable String id) {
        UserResponse userResponse = new UserResponse();
        userResponse.setId(Integer.parseInt(id));
        userResponse.setName("Demo name");
        return userResponse;
    }

}
```

**Test your RESTful API with Spring boot**
```
$gradlew bootRun
```
Open url=http://localhost:8080/user/1 in browser
```
{
  "id": 1,
  "name": "Demo name"
}
```

**Create Test case for Controller Testing**
```
class UserControllerTest {

    @Test
    void getUserById(@Autowired TestRestTemplate restTemplate) {
        UserResponse result = restTemplate.getForObject("/user/1", UserResponse.class);
        assertEquals(1, result.getId());
        assertEquals("Demo name", result.getName());
    }
}
```

**Run all test in command line**
```
$gradlew test
```
And see test result in file `build/reports/tests/test/index.html`

## Step 4 :: Controller Testing with @MockWebMVC


## Step 5 :: Service Testing with Junit and Mockito


## Step 6 :: Repository Testing with @DataJPA testing


## Step 7 :: Gateway Testing with [WireMock](http://wiremock.org/)
