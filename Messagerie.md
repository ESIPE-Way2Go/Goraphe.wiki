## Java
Pour envoyer un mail, il faut utiliser le package **JavaMailSender**.
Pour qu'elle soit créer au lancement de l'application spring, il faut faire les choses suivantes.

## Pom.xml
Pour envoyer des mails via spring, il faut ajouter la dépendance suivante dans le **pom.xml**: 
```bash
<!-- https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-mail -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```
## Ajouter les variables dans le fichier properties
```bash
# smtp
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username={{ MAIL }}
spring.mail.password={{ password }}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

## Config
Créer la classe **EmailConfig** 
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.mail.javamail.JavaMailSenderImpl;
import java.util.Properties;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.context.properties.ConfigurationProperties;

@Configuration
@ConfigurationProperties
public class EmailConfig {
    @Value("${spring.mail.host}")
    private String host;

    @Value("${spring.mail.username}")
    private String username;

    @Value("${spring.mail.password}")
    private String password;

    @Value("${spring.mail.port}")
    private int port;

    @Value("${spring.mail.properties.mail.smtp.auth}")
    private boolean auth;
    @Value("${spring.mail.properties.mail.smtp.starttls.enable}")
    private boolean starttls;

    @Bean
    public JavaMailSender getJavaMailSender() {
        JavaMailSenderImpl mailSender = new JavaMailSenderImpl();
        // Set up Gmail config
        mailSender.setHost(host);
        mailSender.setPort(port);

        // Set up mail config (using spring mail)
        mailSender.setUsername(username);
        mailSender.setPassword(password);

        Properties props = mailSender.getJavaMailProperties();
        props.put("mail.transport.protocol", "smtp");
        props.put("mail.smtp.auth", auth);
        props.put("mail.smtp.starttls.enable", starttls);

        return mailSender;
    }
}
```
## Service
```java
package fr.esipe.way2go.service.impl;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.mail.SimpleMailMessage;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.stereotype.Service;

@Service
public class EmailServiceImpl {
    @Autowired
    private JavaMailSender mailSender;

    @Value("${spring.mail.username}")
    private String sender;

    public void sendEmail() {
        var message = new SimpleMailMessage();
        message.setFrom(sender);
        message.setTo("jeremy.valade@edu.univ-eiffel.fr");
        message.setText("this is message");
        message.setSubject("TEST");
        mailSender.send(message);
    }
}

```
## Controller
```java 

@Controller
public class SimpleEmailExampleController {

    @Autowired
    private EmailServiceImpl emailSenderService;

    @PermitAll
    @ResponseBody
    @GetMapping("/sendSimpleEmail")
    public String sendSimpleEmail() {
        emailSenderService.sendMail();
        return "Email Sent!";
    }

}
```

## Gmail
Pour envoyer des mails via gmails, il faut suivre les étapes suivantes :
1. Connecter-vous à votre compte google 
2. Rendez-vous sur votre compte [https://myaccount.google.com/?tab=kk]()
3. Aller dans l'onglet **Sécurité** et descender sur connexion google 
![image](https://user-images.githubusercontent.com/58255353/219425060-43d12d79-600c-4559-8c1d-9f78a11b162f.png)

3.1 :warning: pour utiliser cette fonctionnalité, il faut avoir la double authentification sur le compte google. 
![image](https://user-images.githubusercontent.com/58255353/219425953-60cd8087-dbe1-4e40-877d-faa81dd77066.png)

4. Aller dans l'onglet **Mot de passe des applications**
5. Saisir votre mot de passe gmail
6. Sélectionner une autre application 
7. Appuyer sur générer, la fenêtre suivante s'affiche
![image](https://user-images.githubusercontent.com/58255353/219426477-fd958609-5e6b-4550-abb4-5cb80aded534.png)
8. Copier le token et sauvegarder  :warning: si vous le perdez, vous devrez en créer un autre
9. Dans le fichier de configuration ci-dessus, mettez le **token** a la place dans **spring.mail.password**
