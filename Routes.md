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
]