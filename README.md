## Guide pour lancer le projet

Ce projet contient **deux petits services Flask** qui communiquent entre eux, et qui sont lancés avec **Docker Compose**.

### 1. Lancer les services avec Docker Compose

Dans le dossier du projet :

```bash
docker compose up --build
```

- Cette commande **construit les images Docker** à partir des `Dockerfile`
- Puis elle **lance les deux services** :
  - `service-user` sur `http://localhost:5001/users`
  - `service-order` sur `http://localhost:5002/orders`

### 2. Tester l'API avec `curl`

Une fois les conteneurs démarrés, les endpoints sont testables dans un terminal avec `curl` :

```bash
curl http://localhost:5001/users
curl http://localhost:5002/orders
```

Cela doit afficher :

- Pour `/users` → Liste d'utilisateurs  
- Pour `/orders` → Liste de commandes qui utilisent ces utilisateurs

![Exemple de résultat des appels curl](result.png)

