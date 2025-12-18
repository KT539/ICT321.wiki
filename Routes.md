# Documentation des Routes – API Foodtruck-pizzeria

Ce document décrit les routes Express à documenter pour les ressources de notre projet Foodtruck, conforme au format attendu.  
Il présente les éléments clés : verbe HTTP, chemin, paramètres, code de réponse, type de média et exemple de réponse.

---

## Route : Lister toutes les pizzas

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Liste complète des pizzas disponibles |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)

```json
[
  {
    "id": 2,
    "name": "4 Seasons",
    "imageURL": null,
    "price": "17.00",
    "created_at": "2025-12-18 08:25:58",
    "updated_at": "2025-12-18 08:25:58"
  },
  {
    "id": 1,
    "name": "Margherita",
    "imageURL": "/images/Margherita.jpg",",
    "price": "12.00",
    "created_at": "2025-12-18 08:25:58",
    "updated_at": "2025-12-18 08:25:58"
  }
]```

---

## Route : Lister toutes les pizzas avec leurs ingrédients

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas/full` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Liste complète des pizzas disponibles avec leur liste d'ingrédients |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)

```json
[
      {
        "id": 5,
        "name": "Végétarienne",
        "description": "Le jardin potager sur une pâte croustillante.",
        "imageUrl": "/images/vegetarienne.jpg",
        "price": 12.5,
        "created_at": "2025-12-18 07:57:27",
        "updated_at": "2025-12-18 07:57:27",
        "ingredients": [
            {
                "id": 1,
                "name": "Tomate"
            },
            {
                "id": 4,
                "name": "Champignons"
            },
            {
                "id": 5,
                "name": "Basilic"
            },
            {
                "id": 9,
                "name": "Olives"
            },
            {
                "id": 10,
                "name": "Roquette"
            }
        ]
    },
    {
        "id": 4,
        "name": "Biquette",
        "description": "Le mélange sucré-salé parfait chèvre et miel.",
        "imageUrl": "/images/biquette.jpg",
        "price": 15,
        "created_at": "2025-12-18 07:57:27",
        "updated_at": "2025-12-18 07:57:27",
        "ingredients": [
            {
                "id": 2,
                "name": "Mozzarella"
            },
            {
                "id": 6,
                "name": "Chèvre"
            },
            {
                "id": 7,
                "name": "Miel"
            },
            {
                "id": 10,
                "name": "Roquette"
            }
        ]
    }
]```