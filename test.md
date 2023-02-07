# Test

Afin de ne pas effectuer des tests sur la même base de données qu'en production, on crée une base de données h2. 

# 0 Fichier de configuration
Pour prendre en compte, cette base de données, on crée un nouveau fichier de configuration permettant de se connecter à la base de données h2.
Le fichier de configuration se trouve dans le répertoire **test/ressources**, voici le contenu :
```bash
spring.datasource.url=jdbc:h2:mem:compte;DB_CLOSE_DELAY=-1;MODE=MySQL;NON_KEYWORDS=USER
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.H2Dialect
```
## Remarque
- Dans l'exemple, on utilise la table user or le mot user est un mot clé de la base de données h2.  A cause de cela, on obtient l'erreur **h2 error ddl**.On rajoute le mot MODE=Mysql et NON_KEYWORDS afin que le mot user ne soit pas utilisé par le moteur h2. 
- Rajoutez les dépendances dans le pom.xml
```bash
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

##  I Création d'une classe de test
Pour créer une classe de test sur spring, reprenez le code ci-dessous : 
```java
@SpringBootTest (
        classes = Way2GoApplication.class,
        webEnvironment = SpringBootTest.WebEnvironment.MOCK
)
@AutoConfigureMockMvc
@TestPropertySource(
        locations = "classpath:application-test.properties"
)
class AuthenticationControllerTest2 {
    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @Test
    public void test1() throws Exception {
        assertEquals(Optional.empty(), userRepository.findByUsername("maks"));
    }
    
    @Test
    @WithMockUser
    public void test2() throws Exception {
        var response = mockMvc.perform(get("/api/auth/hello")).andDo(print()).andExpect(status().isOk()).andExpect(content().string(containsString("Hello")));
    }
}
```
## Remarques
- @SpringBootTest: ce paramètre permet de lancer les tests de l'application indépendamment de toutes l'application
- @TestPropertySource : ce paramètre permet de définir le chemin de fichier de configuration que doit prendre spring afin de se lancer
- @AutoConfigureMockMvc : ce paramètre permet de lancer des requêtes https afin de tester les controller et les résultats qu'ils retournent
- @WithMockUser : Lorsque l'on appelle certaines routes api, on doit être identifié afin de les utilisé.Ce paramètre permet  de définir un utilisateur pour effectuer ce test. Cet utilisateur sera écrit en dur.
```java
@Test
@WithMockUser(username = "user", password = "password", roles = "USER")
public void testMethod() {
    // Test code here
}
```


# II Source
[source](https://www.baeldung.com/spring-boot-testing)

