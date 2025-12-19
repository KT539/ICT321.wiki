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
## Route : Récupérer une pizza spécifique

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas/id` |
| Paramètres    | id |
| Code          | 200 |
| Description   | Récupère la pizza correspondant à un id spécifique |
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
      "updated_at": "2025-12-18 07:57:27"
  }
]
```
---
## Route : Récupérer une pizza spécifique avec ses ingrédients

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/pizzas/id/ingredients` |
| Paramètres    | id |
| Code          | 200 |
| Description   | Récupère la pizza correspondant à un id spécifique et sa liste d'ingrédients |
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
}
]
```
---
## Route : Lister tous les ingrédients

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/ingredients` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Récupère la liste de tous les ingrédients |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)
```json
[
  {
        "id": 5,
        "name": "Basilic"
    },
    {
        "id": 4,
        "name": "Champignons"
    },
    {
        "id": 3,
        "name": "Jambon"
    },
    {
        "id": 2,
        "name": "Mozzarella"
    },
    {
        "id": 1,
        "name": "Tomate"
    }
]
```
---
## Route : Récupérer un ingrédient spécifique

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/ingredients/id` |
| Paramètres    | id |
| Code          | 200 |
| Description   | Récupère l'ingrédient correspondant à un id spécifique |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)
```json
[
  {
    "id": 7,
    "name": "Miel"
}
]
```
---
## Route : Lister toutes les promotions

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/promotions` |
| Paramètres    | Aucun |
| Code          | 200 |
| Description   | Récupère la liste de toutes les promotions |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)
```json
[
  {
        "id": 3,
        "pizza_id": 4,
        "percentage": 15,
        "starting_date": "2024-01-01",
        "end_date": "2026-01-01"
    },
    {
        "id": 2,
        "pizza_id": 3,
        "percentage": 25,
        "starting_date": "2024-06-01",
        "end_date": "2024-12-31"
    },
    {
        "id": 1,
        "pizza_id": 1,
        "percentage": 10,
        "starting_date": "2024-01-01",
        "end_date": "2025-12-31"
    }
]
```
---
## Route : Récupérer une promotion spécifique

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | GET |
| Chemin        | `/promotions/id` |
| Paramètres    | id |
| Code          | 200 |
| Description   | Récupère la promotion correspondant à un id spécifique |
| Media type    | `application/json` |

### Exemple de réponse (200 OK)
```json
[
  {
    "id": 3,
    "pizza_id": 4,
    "percentage": 15,
    "starting_date": "2024-01-01",
    "end_date": "2026-01-01"
}
]
```
---
## Route : Créer une nouvelle pizza

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | POST |
| Chemin        | `/pizzas` |
| Paramètres    | Body |
| Code          | 201 |
| Description   | Crée une nouvelle pizza avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "name": "Margherita",
    "description": "Un classique indémodable",
    "imageUrl": "/images/margherita.jpg",
    "price": 11,
    "ingredientIds": [1, 2, 5]
}
]
```
### Exemple de réponse (201 Created)
```json
[
  {
    "id": 10,
    "name": "Margherita",
    "description": "Un classique indémodable",
    "imageUrl": "/images/margherita.jpg",
    "price": 11,
    "created_at": "2025-12-19 14:08:37",
    "updated_at": "2025-12-19 14:08:37",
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
}
]
```
---
## Route : Créer un nouvel ingrédient

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | POST |
| Chemin        | `/ingredients` |
| Paramètres    | Body |
| Code          | 201 |
| Description   | Crée un nouvel ingrédient avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "name": "Thon"
}
]
```
### Exemple de réponse (201 Created)
```json
[
{
  "id": 13,
  "name": "Thon"
}
]
```
---
## Route : Créer une nouvelle promotion

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | POST |
| Chemin        | `/promotions` |
| Paramètres    | Body |
| Code          | 201 |
| Description   | Crée une nouvelle promotion avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "pizza_id": 2,
    "percentage": 10,
    "starting_date": "2025-12-12",
    "end_date": "2026-12-01"
}
]
```
### Exemple de réponse (201 Created)
```json
[
{
    "id": 6,
    "pizza_id": 2,
    "percentage": 10,
    "starting_date": "2025-12-12",
    "end_date": "2026-12-01"
}
]
```
---
## Route : Modifier une pizza

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | PUT |
| Chemin        | `/pizzas/id` |
| Paramètres    | id, Body |
| Code          | 200 |
| Description   | Modifie la pizza correspondant à un id spécifique avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "name": "4 saisons",
    "price": 14
}
]
```
### Exemple de réponse (200 OK)
```json
[
{
    "id": 10,
    "name": "4 saisons",
    "description": "Un classique indémodable",
    "imageUrl": null,
    "price": 14,
    "created_at": "2025-12-19 14:08:37",
    "updated_at": "2025-12-19 14:19:09"
}
]
```
---
## Route : Modifier un ingrédient

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | PUT |
| Chemin        | `/ingredients/id` |
| Paramètres    | id, Body |
| Code          | 200 |
| Description   | Modifie l'ingrédient correspondant à un id spécifique avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "name": "Aubergine"
}
]
```
### Exemple de réponse (200 OK)
```json
[
{
    "id": 13,
    "name": "Aubergine"
}
]
```
---
## Route : Modifier une promotion

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | PUT |
| Chemin        | `/promotions/id` |
| Paramètres    | id, Body |
| Code          | 200 |
| Description   | Modifie la promotion correspondant à un id spécifique avec les informations contenues dans le Body |
| Media type    | `application/json` |

### Exemple de Body (json)
```json
[
{
    "pizza_id": "3"
}
]
```
### Exemple de réponse (200 OK)
```json
[
{
    "id": 6,
    "pizza_id": 3,
    "percentage": 10,
    "starting_date": "2025-12-12",
    "end_date": "2026-12-01"
}
]
```
---
## Route : Supprimer une pizza

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | DELETE |
| Chemin        | `/pizzas/id` |
| Paramètres    | id |
| Code          | 204 |
| Description   | Supprime définitivement la pizza correspondant à un id spécifique |
| Media type    | Aucun |

### Exemple de réponse (204 No Content)
```json
[
{
    1
}
]
```
---
## Route : Supprimer un ingrédient

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | DELETE |
| Chemin        | `/ingredients/id` |
| Paramètres    | id |
| Code          | 204 |
| Description   | Supprime définitivement l'ingrédient correspondant à un id spécifique |
| Media type    | Aucun |

### Exemple de réponse (204 No Content)
```json
[
{
    1
}
]
```
---
## Route : Supprimer une promotion

| Critère        | Valeur |
|---------------|--------|
| Verbe HTTP    | DELETE |
| Chemin        | `/promotions/id` |
| Paramètres    | id |
| Code          | 204 |
| Description   | Supprime définitivement la promotion correspondant à un id spécifique |
| Media type    | Aucun |

### Exemple de réponse (204 No Content)
```json
[
{
    1
}
]
```
---