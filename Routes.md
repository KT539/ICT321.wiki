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
    "imageURL": "/images/Margherita.jpg",
    "price": "12.00",
    "created_at": "2025-12-18 08:25:58",
    "updated_at": "2025-12-18 08:25:58"
  }
]
```
---
## Route : Lister toutes les pizzas avec leurs ingrédients

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas/full` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Liste complète des pizzas disponibles avec leurs ingrédients |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)

```json
[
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
  },
  {
    "id": 3,
    "name": "Diavola",
    "description": "Pour les amateurs de piquant avec son salami calabrais.",
    "imageUrl": "/images/diavola.jpg",
    "price": 14.5,
    "created_at": "2025-12-18 07:57:26",
    "updated_at": "2025-12-18 07:57:26",
    "ingredients": [
		     {
		       "id": 1,
		       "name": "Tomate"
		     },
		     {
		       "id": 2,
		       "name": "Mozzarella"
		     },
		     {
		       "id": 8,
		       "name": "Salami Piquant"
		     },
		     {
		       "id": 9,
		       "name": "Olives"
		     }
		   ]
  }
]
```
---
## Route : Lister toutes les pizzas en promotion avec leurs ingrédients

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas/promotions` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Liste complète des pizzas en promotion avec leurs ingrédients |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)
```json
[
  {
        "id": 1,
        "name": "Margherita",
        "description": "La classique : tomate, mozzarella et basilic frais.",
        "imageUrl": "/images/margherita.jpg",
        "price": 11,
        "created_at": "2025-12-18 07:57:26",
        "updated_at": "2025-12-18 07:57:26",
        "percentage": 10,
        "starting_date": "2024-01-01",
        "end_date": "2025-12-31",
        "promotion_id": 1,
        "ingredients": [
            {
                "id": 1,
                "name": "Tomate"
            },
            {
                "id": 2,
                "name": "Mozzarella"
            },
            {
                "id": 5,
                "name": "Basilic"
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
        "percentage": 15,
        "starting_date": "2024-01-01",
        "end_date": "2026-01-01",
        "promotion_id": 3,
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
```
---
