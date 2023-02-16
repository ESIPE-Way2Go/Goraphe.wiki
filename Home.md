## Hibernate
On peut mettre à jour la base de données à partir des informations. Mais il faut créer au moins la base de données. 
## Production
https://goraphe.systems/login


- [Explication pour mise en production](https://github.com/ESIPE-Way2Go/Goraphe/wiki/Mise-en-production)

## Dev
Ip du serveur : [3.127.253.224](3.127.253.224)
```bash
ssh -i aws.pem ubuntu@3.127.253.224
```
### Déploiement
1. Connecter-vous au serveur avec la commande ci-dessus
2. Aller dans le répertoire home de l'utilisateur d'ubuntu
3. Exécuter le script ./loadProject.sh

### Script loadProject.sh
```bash
#!/bin/bash

projectDirectory=Goraphe
urlProjectGit=https://github.com/ESIPE-Way2Go/Goraphe.git

if [[ ! -d $projectDirectory ]]; then
    git clone $urlProjectGit
fi

cd $projectDirectory
git pull origin main

cp ../.env .env

# Docker

commandDocker=$(docker ps -aq)
if [[ $commandDocker != "" ]]; then
    docker-compose down
    docker-compose stop

    # Récupère la liste de toutes les images Docker et stocke les Image ID dans une variable
    image_ids=$(docker images -q)

    # Boucle sur tous les Image ID et supprime chaque image Docker
    for id in $image_ids; do
        docker rmi -f $id
    done
fi

# Docker
docker-compose up -d

```

## Lancer le front
```
npm install
npm run serve
```

## Log
- [Gestion de log python](logPython)

## Thread
```java
  t.setName("myThread");
        t.start();
        Thread.sleep(1000);
        t.interrupt();
```

## Test
- [Tutorial test backend](test)
