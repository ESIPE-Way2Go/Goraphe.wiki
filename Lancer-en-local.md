Lancer le script en local consiste à : 
- Lancer la BDD (avec docker ou sans docker, modification à faire est indiquée plus bas)
- Lancer le Back avec le main de Way2GoApplication (forcément avant le back pour avoir le port 8080)
- Lancer le Front avec `npm run serve` dans le dossier frontend (si sur windows, à faire sur powershell)

Il y a 2 fichiers à modifier : 
Dans vue.config.js 
```js
devServer: {
        proxy: {
            '/api': {
                // this configuration needs to correspond to the Spring Boot backends' application.properties server.port
                target: 'http://localhost:8080', // localhost app comp 
                // target: 'http://localhost', // full docker config
                ws: true,
                changeOrigin: true
            }
        }
    },
```

Commenter et décommenter le "target" en fonction de si l'application tourne sur le docker ou en local, comme indiqué en commentaire

Dans application.properties : 
```properties
#spring.datasource.url=${SPRING_DATASOURCE_URL}
#spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
#spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
#spring.datasource.hikari.data-source-properties.useSSL=${SPRING_DATASOURCE_SSL}
#spring.jpa.hibernate.ddl-auto=update
#server.port=8080
#secret=${SPRING_SECURITY_SECRET}
#expirationMs=${SPRING_SECURITY_EXPIRATION_MS}
#spring.mvc.pathmatch.matching-strategy=ant_path_matcher



spring.datasource.url=jdbc:postgresql://localhost:5432/goraphe
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.datasource.hikari.data-source-properties.useSSL=false
spring.jpa.hibernate.ddl-auto=update
server.port=8080
secret=secret
expirationMs=86400000
spring.mvc.pathmatch.matching-strategy=ant_path_matcher
```

Version commentée en haut : entièrement docker
Version en bas : front et back en local
Pour utiliser une BDD locale et non docker : utiliser le port de la BDD locale au lieu du "5432" sur la première ligne