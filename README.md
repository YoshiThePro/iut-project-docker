# Projet Docker BUT R&T – R409

## Présentation

Dans ce projet, le but était globalement de prendre une application existante et de la rendre fonctionnelle dans un environnement Docker et le tout en intégrant plusieurs fonctionnalités qui avaient été développées séparément.

Au début, j’ai récupéré le dépôt, puis j’ai intégré les différentes branches qui contenaient les features (Username et Redis). 
Il y a eu un conflit à résoudre, ce qui était un peu attendu, et j’ai donc combiné les deux comportements dans "un seul code" pour obtenir un résultat cohérent qui fonctionne

---

## Fonctionnement de l’application

L’application est une API très simple accessible sur :

http://localhost:8080

Quand on accède à cette URL, elle affiche un message du type :

> Hello Yoshi!, j’ai été visité X fois.

Ce message dépend de deux éléments :

* Une variable d’environnement (`APP_USER`) qui permet de changer le nom affiché
* Un compteur stocké dans Redis, qui s’incrémente à chaque visite

Donc en gros, à chaque fois que la page est rechargée, le nombre augmente, ce qui permet de vérifier que Redis fonctionne correctement.

## Dockerfile

J’ai utilisé un Dockerfile en deux étapes (multi-stage), ce qui permet de faire un build propre sans garder tous les outils inutiles dans l’image finale.

* Une première image avec un JDK pour compiler le projet avec Gradle
* Une deuxième image avec seulement un JRE pour exécuter l’application

L’idée derrière ça c’est d’avoir une image plus légère et plus adaptée à l’exécution dans un contexte de virtualisation légère.

## Docker Compose

J’ai utilisé Docker Compose pour lancer plusieurs services en même temps, ce qui est nécessaire ici puisqu’on a :

* l’application (`app`)
* Redis (`redis`)

Le fichier `docker-compose.yaml` permet donc de :

* build l’application
* lancer Redis
* connecter les deux automatiquement (via le réseau Docker)
* exposer le port 8080
* définir une variable d’environnement (`APP_USER`)

## Redis et persistance

Redis est utilisé ici pour stocker le compteur de visites.

Pour éviter de perdre les données à chaque redémarrage, j’ai ajouté un simple volume :

* `redis_data`

Ce volume permet de conserver les données même si le conteneur est recréé, ce qui rend le comportement plus réaliste a ce qui se fait dans la vrai vie

## Commande de lancement

Pour lancer le projet, il suffit de faire :

```bash
docker compose up --build
```

Ensuite, on peut accéder à l’application sur :

http://localhost:8080

## Schéma simple

Voici une représentation simplifiée de l’architecture :

Navigateur → App (Spring Boot) → Redis

Plus concrètement :

* le navigateur envoie une requête sur le port 8080
* l’application traite la requête
* elle contacte Redis pour récupérer / incrémenter le compteur
* elle renvoie la réponse

## Conclusion

Globalement, ce projet m’a permis de mieux comprendre comment :

* utiliser Git avec plusieurs branches et gérer des conflits
* construire une image Docker adaptée à une application Java
* utiliser Docker Compose pour orchestrer plusieurs services
* connecter une application à un service externe comme Redis

Même si au début c’était vraiment confus, le fait de tout assembler progressivement permet de bien voir comment les différents outils vu en TP fonctionnent ensemble.