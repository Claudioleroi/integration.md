# 📱 Swagger Mobile API - Baoubab

## 🎯 Objectif

Cette documentation Swagger Mobile regroupe **TOUTES les routes API utilisées dans le frontend React** de Baoubab. Elle sert de référence complète pour l'implémentation de l'application mobile.

## 🔗 Accès à la Documentation

### Production
```
https://api.baoubab.space/swagger/mobile
```

### Développement Local
```
http://localhost:3001/swagger/mobile
```

### JSON Spec
```
https://api.baoubab.space/swagger-mobile.json
```

---

## 📋 Routes Documentées

### 🔐 Authentification (4 routes)
Routes utilisées dans `Authpage.jsx` et `authSlice.js`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/user/login` | POST | Envoi OTP par email | `Authpage.jsx` |
| `/api/user/verify-otp` | POST | Vérification OTP + tokens JWT | `Authpage.jsx` |
| `/api/user/refresh-token` | POST | Rafraîchir access token | `HomePage.jsx`, `api.js` |
| `/api/user/logout` | POST | Déconnexion | `authSlice.js` |

### 👶 Enfants - Kids (5 routes)
Routes utilisées dans `KidProfilePage.jsx`, `ProfilingFlow.jsx`, `profils.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/kids` | GET | Liste des enfants | `KidProfilePage.jsx`, `profils.jsx` |
| `/api/kids` | POST | Créer un enfant | `SignUpChild.jsx` |
| `/api/kids/:id` | GET | Détails d'un enfant | `KidProfilePage.jsx` |
| `/api/kids/:id` | PUT | Mettre à jour enfant | `AgeSelectionStep.jsx`, `QuestionStep.jsx` |
| `/api/kids/:id` | DELETE | Supprimer enfant | `kidSlice.js` |

### 📊 Profils & Âges (2 routes)
Routes utilisées dans `AgeSelectionStep.jsx`, `SignUpChild.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/ages_sections` | GET | Tranches d'âge | `AgeSelectionStep.jsx` |
| `/api/profil_type` | GET | Types de profil | `api.js` |

### 🛍️ Produits - Public (3 routes)
Routes utilisées dans `ArticleList.jsx`, `ArticleDetails.jsx`, `KidProfilePage.jsx`, `shop.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/public/products/active` | GET | Produits actifs | `ArticleList.jsx`, `shop.jsx` |
| `/api/public/products/profil/:profilTypeId/age/:agesSectionId` | GET | Produits personnalisés | `KidProfilePage.jsx` |
| `/api/public/products/:id` | GET | Détails produit | `ArticleDetails.jsx` |

### 🎬 Vidéos - Public (2 routes)
Routes utilisées dans `VideoDetails.jsx`, `KidProfilePage.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/public/videos/profil/:profilTypeId/age/:agesSectionId` | GET | Vidéos personnalisées | `KidProfilePage.jsx` |
| `/api/public/videos/:id` | GET | Détails vidéo | `VideoDetails.jsx` |

### ❓ Questions & Profiling (3 routes)
Routes utilisées dans `QuestionStep.jsx`, `ProfilingFlow.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/questions/age-section/:ageSectionId` | GET | Questions par âge | `QuestionStep.jsx` |
| `/api/answers` | GET | Réponses possibles | `QuestionStep.jsx` |
| `/api/profiling/analyze` | POST | Analyser profil | `QuestionStep.jsx` |

### 📦 Commandes - Public (2 routes)
Routes utilisées dans `MyOrders.jsx`, `Cart.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/public/orders/my-orders` | GET | Mes commandes | `MyOrders.jsx` |
| `/api/public/orders` | POST | Créer commande | `Cart.jsx` |

### 🖼️ Avatars (1 route)
Routes utilisées dans `SignUpChild.jsx`

| Route | Méthode | Description | Composant Frontend |
|-------|---------|-------------|-------------------|
| `/api/avatars` | GET | Liste avatars | `SignUpChild.jsx` |

---

## 📊 Statistiques

- **Total Routes:** 22 routes API
- **Routes Authentification:** 4
- **Routes Protégées:** 18 (nécessitent Bearer token)
- **Routes Publiques:** 4 (prefix `/public/`)
- **Méthodes GET:** 15
- **Méthodes POST:** 5
- **Méthodes PUT:** 1
- **Méthodes DELETE:** 1

---

## 🔑 Authentification

Toutes les routes (sauf `/user/login` et `/user/verify-otp`) nécessitent un token JWT dans le header :

```http
Authorization: Bearer <access_token>
```

### Flux d'authentification

1. **Login** : `POST /api/user/login` → Envoi OTP
2. **Vérification** : `POST /api/user/verify-otp` → Récupération tokens
3. **Utilisation** : Ajouter `Authorization: Bearer <token>` à chaque requête
4. **Refresh** : `POST /api/user/refresh-token` → Nouveau access token (automatique)

---

## 📱 Implémentation Mobile

### Configuration API (React Native)

```javascript
import axios from 'axios';
import * as SecureStore from 'expo-secure-store';

const api = axios.create({
  baseURL: 'https://api.baoubab.space/api',
  headers: {
    'Content-Type': 'application/json',
  },
});

// Intercepteur pour ajouter le token
api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Intercepteur pour gérer le refresh automatique
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      const refreshToken = await SecureStore.getItemAsync('refresh_token');
      if (refreshToken) {
        try {
          const { data } = await axios.post(
            'https://api.baoubab.space/api/user/refresh-token',
            { refreshToken }
          );
          await SecureStore.setItemAsync('access_token', data.tokens.accessToken);
          // Retry la requête originale
          error.config.headers.Authorization = `Bearer ${data.tokens.accessToken}`;
          return axios(error.config);
        } catch (refreshError) {
          // Déconnexion
          await SecureStore.deleteItemAsync('access_token');
          await SecureStore.deleteItemAsync('refresh_token');
        }
      }
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Services Recommandés

```javascript
// authService.js
export const authService = {
  login: (email) => api.post('/user/login', { email }),
  verifyOtp: (email, otp) => api.post('/user/verify-otp', { email, otp }),
  logout: () => api.post('/user/logout', { refreshToken }),
};

// kidService.js
export const kidService = {
  getAll: () => api.get('/kids'),
  create: (kidData) => api.post('/kids', kidData),
  update: (id, kidData) => api.put(`/kids/${id}`, kidData),
};

// productService.js
export const productService = {
  getActive: () => api.get('/public/products/active'),
  getByProfile: (profilTypeId, agesSectionId) => 
    api.get(`/public/products/profil/${profilTypeId}/age/${agesSectionId}`),
};
```

---

## 🎯 Priorités d'Implémentation Mobile

### Phase 1 - Essentiel (MVP)
1. ✅ Authentification OTP
2. ✅ Gestion des enfants (CRUD)
3. ✅ Profiling (questions + analyse)
4. ✅ Contenus personnalisés (produits/vidéos)

### Phase 2 - Important
5. ✅ Tranches d'âge et profils
6. ✅ Avatars
7. ✅ Produits actifs (boutique)

### Phase 3 - Optionnel
8. ⚪ Commandes
9. ⚪ Gestion panier

---



### Frontend (Référence)
Composants qui consomment ces routes :
- `Authpage.jsx`
- `HomePage.jsx`
- `KidProfilePage.jsx`
- `ProfilingFlow.jsx`
- `SignUpChild.jsx`
- `AgeSelectionStep.jsx`
- `QuestionStep.jsx`
- `ArticleList.jsx`
- `ArticleDetails.jsx`
- `VideoDetails.jsx`
- `MyOrders.jsx`
- `Cart.jsx`
- `shop.jsx`
- `profils.jsx`

---
s requêtes depuis l'app mobile

---

---

**Dernière mise à jour :** Avril 2026  
**Version API :** 1.0.0  
**Statut :** ✅ Production Ready
