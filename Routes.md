# Documentation des Routes – API Pizzas

Ce document décrit les routes Express à documenter pour la ressource **pizzas**, conforme au format attendu.  
Il présente les éléments clés : verbe HTTP, chemin, paramètres, code de réponse, type de média et exemple de réponse.

---

## Route : Lister les pizzas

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
    "imageURL": "",
    "price": "17.00",
    "created_at": "2025-11-20T10:57:33.000Z",
    "updated_at": "2025-11-20T10:57:33.000Z",
    "ingredients": "Artichokes, Fresh mushrooms, Ham, Mozzarella, Pepper bells"
  },
  {
    "id": 1,
    "name": "Margherita",
    "imageURL": "",
    "price": "12.00",
    "created_at": "2025-11-20T10:57:33.000Z",
    "updated_at": "2025-11-20T10:57:33.000Z",
    "ingredients": "Basilic, Mozzarella, Tomatoes"
  }
]