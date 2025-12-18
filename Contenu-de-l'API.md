## **Note: une documentation Swagger est disponible après lancement du serveur sur localhost:3000/api-docs**
---
---
### Résumé du contenu de l'API
- GET /pizzas --> Liste toutes les pizzas.

- GET /pizzas/full --> Liste toutes les pizzas avec leur liste d'ingrédients.

- GET /pizzas/promotions --> Liste les pizzas en promotion (pizza du jour, du mois, autre...)

- GET /pizzas/id --> Récupère une pizza spécifique.

- GET /pizzas/id/ingredients --> Récupère une pizzas spécifique avec sa liste d'ingrédients.

- GET /ingredients --> Liste tous les ingrédients.

- GET /ingredients/id --> Récupère un ingrédient spécifique.

- GET /promotions --> Liste toutes les promotions.

- GET /promotions/id --> Récupère une promotion spécifique.

- POST /pizzas --> Ajoute une nouvelle pizza.

- POST /ingredients --> Ajoute un nouvel ingrédient.

- POST /promotions --> Ajoute une nouvelle promotion.

- PUT /pizzas/id --> Modifie une pizza existante.

- PUT /ingredients/id --> Modifie un ingrédient existant.

- PUT /promotions/id --> Modifie une promotion existante.

- DELETE/pizzas/id --> Supprime une pizza.

- DELETE /ingredients/id --> Supprime un ingrédient.

- DELETE /promotions/id --> Supprime une promotion.
---

Dans ce projet, un PATCH aurait probablement été plus adapté qu'un PUT (car on veut pouvoir faire une modification partielle d'un objet potentiellement complexe, pas un remplacement complet). Toutefois, le code actuel du projet permet de supporter les deux philosophies: un remplacement total avec PUT si tout l'objet est fourni, ou une modification partielle "PATCH-like" grâce au COALESCE.