## Etape pour mise en production sur DigitalOcean

1. vérifier que tous fonctionner et que ce soit stable sur la branche main (dev).
2. faire une pull-request sur la branche production.
3. si le workflow est validé une image sera mis a jour sur docker-hub ([ici](https://hub.docker.com/layers/mixema/goraphe/production/images/sha256-e1612f52ab535b0f0e7b9d5c444f7bcb36d38d3974b3775c6d9cf3c71d3b9c2c?context=repo).
4. :warning: Si la BDD a été modifier et que de nouvelle donnée au démarrage est nécessaire, il faut faire alors un dump pour mettre a jours en production. (voir plu-tard pour un tuto connexion sur la bdd)
5. si toutes les étapes précédentes sont faites alors il suffit de lancer le déploiement depuis l'interface de DigitalOcean. On peut lancer le deploiement depuis l'interface de l'application sur DigitalOcean comme present sur cette photo. 
  

<img src="https://user-images.githubusercontent.com/44499833/219414887-fb977c4d-8134-4c0d-b49a-49277fa04713.png" alt= “deploiement button on DigitalOcean” width="auto" height="350">