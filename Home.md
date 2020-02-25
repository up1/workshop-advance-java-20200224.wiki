# Workshop :: TDD with Spring Boot

## Step 1 :: Create Spring boot project
Create from [Spring Initializr](https://start.spring.io/) with some dependencies
* Web
* Spring Data JPA
* H2
* spring-cloud-starter-contract-stub-runner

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
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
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

## Step 4 :: Controller Testing with [@WebMvcTest](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-testing-spring-boot-applications-testing-autoconfigured-mvc-tests)

**Create Test case for Controller Testing with WebMvcTest**
```
@WebMvcTest(UserController.class)
class UserControllerWebMvcTest {

    @Autowired
    private MockMvc mvc;

    @Test
    void getUserById() throws Exception {
        MvcResult mvcResult = this.mvc.perform(get("/user/1")
                .accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andReturn();

        String result = mvcResult.getResponse().getContentAsString();

        JsonMapper mapper = new JsonMapper();
        UserResponse userResponse = mapper.readValue(result, UserResponse.class);
        assertEquals(1, userResponse.getId());
        assertEquals("Demo name", userResponse.getName());
    }
}
```

**Run all test in command line**
```
$gradlew test
```
And see test result in file `build/reports/tests/test/index.html`

## Step 5 :: Service Testing with Junit and Mockito
* Move business logic from Controller to Service layer
* Create new service class = UserService.java

```
@Service
public class UserService {

    public UserResponse getUserById(int id) {
        UserResponse userResponse = new UserResponse();
        userResponse.setId(id);
        userResponse.setName("Demo name");
        return userResponse;
    }

}
```

**Create new test case = UserServiceTest.java**
```
class UserServiceTest {

    @Test
    void getUserById() {
        UserService userService = new UserService();
        UserResponse result = userService.getUserById(1);
        assertEquals(1, result.getId());
        assertEquals("Demo name", result.getName());
    }
}
```

**Run all test in command line Again !!**
```
$gradlew test
```

**Update UserController.java to call to UserService**
```
@RestController
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/user/{id}")
    public UserResponse getUserById(@PathVariable String id) {
        return userService.getUserById(Integer.parseInt(id));
    }

}
```
**Run all test in command line Again !!**
```
$gradlew test
```

> Your task = Make all tests pass !!!

### Try to fix your test !!!
```
@WebMvcTest(UserController.class)
class UserControllerWebMvcTest {

    @Autowired
    private MockMvc mvc;

    @MockBean
    private UserService userService;

    @Test
    void getUserById() throws Exception {
        UserResponse stubUserResponse = new UserResponse();
        stubUserResponse.setId(1);
        stubUserResponse.setName("Demo name");
        given(userService.getUserById(1))
                .willReturn(stubUserResponse);

       ...
    }
}
```

## Step 6 :: Repository Testing with [@DataJpaTest](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-testing-spring-boot-applications-testing-autoconfigured-jpa-test)
Working with Database in Spring Boot Application by using [Spring Data JPA](https://spring.io/projects/spring-data-jpa)

**1. Create Entity class = User.java**
```
@Entity
public class User {

    @Id
    @GeneratedValue
    private int id;
    private String name;

    // Setter and getter methods
}
```

**2. Create Repository class = UserRepository.java**
```
public interface UserRepository extends CrudRepository<User, Integer> {
}
```

**3. Create repository test with @DataJpaTest**
```
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private UserRepository repository;

    @Test
    public void getUserById1() {
        User newUser = new User();
        newUser.setName("Demo");
        this.entityManager.persist(newUser);

        Optional<User> user = this.repository.findById(1);
        assertEquals(1, user.get().getId());
        assertEquals("Demo", user.get().getName());
    }

}
```
**Run all test in command line Again !!**
```
$gradlew test
```

## Step 7 :: Call Repository class from Service layer
```
@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;

    public UserResponse getUserById(int id) {
        Optional<User> user = userRepository.findById(id);
        if(user.isPresent()) {
            UserResponse userResponse = new UserResponse();
            userResponse.setId(id);
            userResponse.setName(user.get().getName());
            return  userResponse;
        }
        throw new RuntimeException(String.format("User %d not found", id));
    }

}
```

**Run all test in command line Again !!**
```
$gradlew test
```
List of failure test cases
* UserControllerTest
* UserServiceTest

**Try to fix test case !!**

UserControllerTest :: working with Service layer
```
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class UserControllerTest {

    @MockBean
    private UserService userService;

    @Test
    void getUserById(@Autowired TestRestTemplate restTemplate) {
        UserResponse stubUserResponse = new UserResponse();
        stubUserResponse.setId(1);
        stubUserResponse.setName("Demo name");
        given(userService.getUserById(1))
                .willReturn(stubUserResponse);

        UserResponse result = restTemplate.getForObject("/user/1", UserResponse.class);
        assertEquals(1, result.getId());
        assertEquals("Demo name", result.getName());
    }
}
```


UserServiceTest :: working with Repository layer
```
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @Test
    void getUserById() {
        User stubUser = new User();
        stubUser.setId(1);
        stubUser.setName("Demo name");
        given(userRepository.findById(1))
                .willReturn(Optional.of(stubUser));

        UserService userService = new UserService(userRepository);
        UserResponse result = userService.getUserById(1);
        assertEquals(1, result.getId());
        assertEquals("Demo name", result.getName());
    }
    
}
```

**Run all test in command line Again !!**
```
$gradlew test
```

## Step 8 :: Gateway Testing with [WireMock](http://wiremock.org/)
Read document at [Spring Cloud Contract + WireMock](https://cloud.spring.io/spring-cloud-contract/reference/html/project-features.html#features-wiremock)

**Add dependency in build.gradle file**
```
dependencies {
	...
	testImplementation 'org.springframework.cloud:spring-cloud-starter-contract-stub-runner'

}
```

**Create file PostGateway.java**
```
@Component
public class PostGateway {

    private final RestTemplate restTemplate;
    private final String postApiUrl;

    @Autowired
    public PostGateway(final RestTemplate restTemplate,
                       @Value("${post.api.url}") final String postApiUrl) {
        this.restTemplate = restTemplate;
        this.postApiUrl = postApiUrl;
    }

    public Optional<PostResponse> getPostById(int id) {
        String url = String.format("%s/posts/%d", postApiUrl, id);

        try {
            return Optional.ofNullable(restTemplate.getForObject(url, PostResponse.class));
        } catch (RestClientException e) {
            return Optional.empty();
        }
    }

}
```

**Modify file /resources/application.properties**
```
post.api.url=https://jsonplaceholder.typicode.com

```

**Create RestTemplate bean in Day2Application.java**
```
@SpringBootApplication
public class Day2Application {
	...
	@Bean
	public RestTemplate restTemplate() {
		return new RestTemplateBuilder().build();
	}

}
```

**Create Gateway testing :: Integration testing**
```
@SpringBootTest
class PostGatewayTest {

    @Autowired
    private RestTemplate restTemplate;

    @Test
    void getPostById() {
        PostResponse postResponse = restTemplate.getForObject("https://jsonplaceholder.typicode.com/posts/1", PostResponse.class);
        assertEquals(1, postResponse.getId());
        assertEquals(1, postResponse.getUserId());
    }
}
```

### Gateway testing :: Component testing

Modify file `/test/resources/application.properties`
```
post.api.url=http://localhost:9999

```

**Create Component testing**
```
import static com.github.tomakehurst.wiremock.client.WireMock.aResponse;
import static com.github.tomakehurst.wiremock.client.WireMock.get;
import static com.github.tomakehurst.wiremock.client.WireMock.urlPathEqualTo;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.springframework.http.HttpHeaders.CONTENT_TYPE;

import static com.github.tomakehurst.wiremock.client.WireMock.stubFor;

@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@AutoConfigureWireMock(port = 9999)
class PostGatewayComponentTest {

    @Autowired
    private PostGateway postGateway;

    @Test
    void getPostById() throws IOException {
        stubFor(get(urlPathEqualTo("/posts/1"))
                .willReturn(aResponse()
                        .withBody(FileLoader.read("classpath:postApiResponse.json"))
                        .withHeader(CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                        .withStatus(200)));

        Optional<PostResponse> postResponse = postGateway.getPostById(1);
        assertEquals(11, postResponse.get().getId());
        assertEquals(11, postResponse.get().getUserId());
        assertEquals("Test Title", postResponse.get().getTitle());
        assertEquals("Test Body", postResponse.get().getBody());
    }
}
```
**Run all test in command line Again !!**
```
$gradlew test
```