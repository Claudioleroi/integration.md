# 📱 Baoubab – Guide de conception App Mobile (Flutter/Dart)

> Ce document regroupe l'ensemble des routes, pages, services API, composants et Redux slices du frontend React (`baoubab_react_app`) afin de servir de référence pour la conception de l'application mobile Flutter/Dart avec les mêmes fonctionnalités.

**API Base URL :** `https://api.baoubab.space/api`  
**Site web :** `https://baoubab.space`

---

## 1. Routes & Pages

### 1.1 Routes publiques (sans authentification)

- `/` → AppRouter → HomePage ou Onboarding (`src/App.jsx`)
  - Redirige vers `/onboarding` si première visite, sinon affiche `HomePage`
  - Vérifie localStorage "baoubab-visited"

- `/onboarding` → Onboarding (`src/pages/Onboarding.jsx`)
  - Écrans de bienvenue (splash screens) pour les nouveaux utilisateurs
  - Mobile-first : animations full-screen, swipe navigation

- `/HomePage` → HomePage (`src/pages/HomePage.jsx`)
  - Page d'accueil avec hero section, profils enfants, boutique
  - Mobile-first : hero compact, scroll vertical, cards horizontales

- `/contact` → Contact (`src/pages/Contact.jsx`)
  - Page de contact simple

- `/auth` → Authpage (`src/pages/Authpage.jsx`)
  - Authentification par email + OTP
  - Mobile-first : formulaire simple, clavier adapté

- `/articles` → ArticleList (`src/pages/ArticleList.jsx`)
  - Catalogue de tous les produits (physiques + virtuels)
  - Mobile-first : grille 2 colonnes, filtres scrollables

- `/article/:id` → ArticleDetails (`src/pages/ArticleDetails.jsx`)
  - Détail d'un produit (image, description, prix, ajout panier, commande WhatsApp)
  - Mobile-first : image hero, swipe gallery, sticky CTA

- `/404` → NotFound (`src/pages/NotFound.jsx`)
  - Page 404

### 1.2 Routes protégées (authentification requise)

- `/Profilling` → Profilling (`src/pages/Profilling.jsx`)
  - Flux de profilage pédagogique (création enfant + questions)
  - Mobile-first : stepper bottom, swipe entre étapes

- `/Profilling/:kidId` → Profilling (`src/pages/Profilling.jsx`)
  - Profilage pour un enfant existant

- `/Thanks` → ThankPage (`src/pages/ThankPage.jsx`)
  - Page de remerciement après profilage
  - Mobile-first : animation de succès, bouton central

- `/profile/:kidId` → KidProfilePage (`src/pages/KidProfilePage.jsx`)
  - Profil détaillé d'un enfant + activités recommandées
  - Mobile-first : avatar hero, tabs scrollables, carrousel horizontal

- `/video/:videoId` → VideoDetails (`src/pages/VideoDetails.jsx`)
  - Lecture d'une vidéo éducative (contenu premium)
  - Mobile-first : lecteur plein écran, contrôles natifs

- `/pdf/:productId` → PDFViewer (`src/pages/PDFViewer.jsx`)
  - Visualisation d'un PDF éducatif (contenu premium)
  - Mobile-first : lecteur PDF natif, zoom/pinch

- `/cart` → Cart (`src/pages/Cart.jsx`)
  - Panier d'achat (ValEd)
  - Mobile-first : swipe-to-delete, total sticky

- `/orders` → MyOrders (`src/pages/MyOrders.jsx`)
  - Historique des commandes de l'utilisateur
  - Mobile-first : cards expandables, status badges

### 1.3 Protection des routes

- Composant `ProtectedRoute` (`src/components/ProtectedRoute.jsx`)
- Vérifie `isAuthenticated` dans Redux
- Tente un `refreshToken` si un token existe en localStorage mais pas en Redux
- Redirige vers `/auth` si non authentifié (sauvegarde l'URL de retour)
- Mobile-first : loader centré, message clair

---

## 2. Services API

### 2.1 Configuration centralisée – `src/services/api.js`

- Base URL : `VITE_API_URL || https://api.baoubab.space` + `/api`
- Intercepteur requête : ajoute `Authorization: Bearer <token>` sauf routes publiques
- Intercepteur erreur 401 : refresh token automatique, file d'attente des requêtes, déconnexion si échec
- Routes publiques (sans token) : `/public/products`, `/settings/public`
- Mobile-first : timeout 30s, retry 3x, offline handling

### 2.2 authService (dans `api.js`)

- `login(email)` → `POST /api/user/login` – Envoi OTP par email
- `verifyOtp(email, otp)` → `POST /api/user/verify-otp` – Vérification OTP → retourne tokens JWT
- `refreshToken()` → `POST /api/user/refresh-token` – Rafraîchir access token
- `logout()` → `POST /api/user/logout` – Déconnexion (invalide refresh token)
- `isAuthenticated()` – Vérifie présence access_token en localStorage
- Mobile-first : stocker tokens dans flutter_secure_storage

### 2.3 kidService (dans `api.js`)

- `getAll()` → `GET /api/kids` – Liste des enfants de l'utilisateur
- `getById(id)` → `GET /api/kids/:id` – Détail d'un enfant
- `create(kidData)` → `POST /api/kids` – Créer un enfant
- `update(id, kidData)` → `PUT /api/kids/:id` – Modifier un enfant
- `delete(id)` → `DELETE /api/kids/:id` – Supprimer un enfant
- Mobile-first : cache local, sync automatique

### 2.4 productsService – `src/services/products.service.js`

- `getActiveProducts()` → `GET /api/public/products/active` – Tous les produits actifs
- `getProductsByProfilAndAge(profilTypeId, agesSectionId)` → `GET /api/public/products/profil/:profilTypeId/age/:agesSectionId` – Produits filtrés par profil + âge (inclut "Tous profils" / "Tous les âges")
- `getProductsByType(productType)` → `GET /api/public/products/type/:type` – Produits par type (physical/virtual)
- `getProductById(id)` → `GET /api/public/products/:id` – Détail d'un produit
- `getFreeOrPaidProducts(isFree)` → `GET /api/public/products/free/:isFree` – Produits gratuits ou payants
- `checkVirtualContentAccess(productId, token)` → `GET /api/public/products/:id/check-access` – Vérifier accès contenu premium
- Mobile-first : infinite scroll, image lazy loading

### 2.5 ordersService – `src/services/orders.service.js`

- `createOrder(orderData)` → `POST /api/public/orders` – Créer une commande
- `getMyOrders()` → `GET /api/public/orders/my-orders` – Commandes de l'utilisateur
- `cancelOrder(orderId)` → `PATCH /api/public/orders/:orderId/cancel` – Annuler une commande
- Mobile-first : notifications push pour status updates

### 2.6 questionService (dans `api.js`)

- `getAll()` → `GET /api/questions` – Toutes les questions
- `getByAgeSection(ageSectionId)` → `GET /api/questions/age-section/:ageSectionId` – Questions par tranche d'âge
- `getById(id)` → `GET /api/questions/:id` – Détail d'une question
- Mobile-first : cache par tranche d'âge

### 2.7 answerService (dans `api.js`)

- `getAll()` → `GET /api/answers` – Toutes les réponses
- `getById(id)` → `GET /api/answers/:id` – Détail d'une réponse
- `create(answerData)` → `POST /api/answers` – Créer une réponse
- Mobile-first : sauvegarde locale avant envoi

### 2.8 profilingService (dans `api.js`)

- `analyze(kidId, answers, ageSectionId)` → `POST /api/profiling/analyze` – Analyser le profil pédagogique d'un enfant
- `sendResults(kidId, userId)` → `POST /api/profiling/send-results` – Envoyer les résultats par email
- Mobile-first : analyse locale possible, sync en arrière-plan

### 2.9 videoService (dans `api.js`)

- `getActiveVideos()` → `GET /api/public/videos/active` – Vidéos actives
- `getVideosByProfilAndAge(profilTypeId, agesSectionId)` → `GET /api/public/videos/profil/:profilTypeId/age/:agesSectionId` – Vidéos filtrées
- `getVideoById(id)` → `GET /api/public/videos/:id` – Détail d'une vidéo
- Mobile-first : streaming adaptatif, préchargement

### 2.10 Autres services (dans `api.js`)

- `ageSectionService` → `GET/POST/PUT/DELETE /api/ages_sections`
- `profilTypeService` → `GET/POST/PUT/DELETE /api/profil_type`
- `avatarService` → `GET/POST/PUT/DELETE /api/avatars`
- `userService` → `GET/POST/PUT/DELETE /api/user`

### 2.11 whatsappService – `src/services/whatsapp.service.js`

- `fetchWhatsAppNumber()` → Récupère le numéro WhatsApp depuis `GET /api/settings/public/whatsapp-number` (cache 5 min)
- `sendOrderMessage(product, quantity, user)` → Ouvre WhatsApp avec message de commande pré-rempli
- `sendCartMessage(cartItems, user)` → Ouvre WhatsApp avec le contenu du panier
- Mobile-first : url_launcher pour WhatsApp, deep linking

---

## 3. State Management (Redux Toolkit + Persist)

### 3.1 Store – `src/store/store.js`

- Persistance : `redux-persist` avec localStorage (via `PersistGate` dans `main.jsx`)
- Mobile-first : utiliser hive ou shared_preferences dans Flutter

### 3.2 Slices

- **auth** – `store/slices/authSlice.js`
  - État : `isAuthenticated`, `user`, `userType`, `tokens`, `otpSent`
  - Actions : `loginUser`, `verifyOtp`, `refreshToken`, `logout`, `updateUserType`
  - Mobile-first : auto-refresh tokens, biometric auth possible

- **kid** – `store/slices/kidSlice.js`
  - État : `kids[]`, `currentKid`, `total`
  - Actions : `fetchKids`, `fetchKidById`, `createKid`, `updateKid`, `deleteKid`
  - Mobile-first : cache local, sync automatique

- **products** – `store/productsSlice.js`
  - État : `items[]`, `kidProfileProducts[]`, `currentProduct`
  - Actions : `fetchActiveProducts`, `fetchProductById`, `fetchProductsByProfilAndAge`, `fetchProductsByType`
  - Mobile-first : pagination, favoris locaux

- **cart** – `store/cartSlice.js`
  - État : `items[]`, `totalItems`, `totalPrice`
  - Actions : `addToCart`, `removeFromCart`, `updateQuantity`, `clearCart`
  - Mobile-first : persistance locale, notifications

- **popup** – `store/slices/popupSlice.js`
  - État : `currentPopup`, `displayedPopups[]`, `lastDisplayTime`
  - Actions : `fetchRandomPopup`, `recordPopupClick`, `closePopup`
  - Mobile-first : cooldown intelligent, analytics

- **profiling** – `store/slices/profilingSlice.js`
  - État du flux de profilage
  - Actions de profilage
  - Mobile-first : sauvegarde progression

- **question** – `store/slices/questionSlice.js`
  - État : `questions[]`
  - Actions : `fetchQuestions`, `fetchByAgeSection`

- **answer** – `store/slices/answerSlice.js`
  - État : `answers[]`
  - Actions : `fetchAnswers`, `createAnswer`

- **ageSection** – `store/slices/ageSectionSlice.js`
  - État : `ageSections[]`
  - Actions : `fetchAgeSections`

- **profilType** – `store/slices/profilTypeSlice.js`
  - État : `profilTypes[]`
  - Actions : `fetchProfilTypes`

- **avatar** – `store/slices/avatarSlice.js`
  - État : `avatars[]`
  - Actions : `fetchAvatars`

- **video** – `store/slices/videoSlice.js`
  - État : `videos[]`
  - Actions : `fetchVideos`

- **user** – `store/slices/userSlice.js`
  - État : `users[]`
  - Actions : `fetchUsers`

- **ui** – `store/slices/uiSlice.js`
  - État UI global
  - Actions UI
  - Mobile-first : theme system, animations

---

## 4. Composants réutilisables

### 4.1 Common

- **Header** – `components/common/Header.jsx`
  - Barre de navigation (logo, avatar utilisateur, panier ValEd, profil dialog avec dropdown user_type)
  - Mobile-first : hamburger menu, sticky header

- **Logo** – `components/common/Logo.jsx`
  - Logo Baoubab
  - Mobile-first : taille responsive, tap animation

- **ValEdIcon** – `components/common/ValEdIcon.jsx`
  - Icône SVG custom pour le panier "ValEd"
  - Mobile-first : badge de notification

### 4.2 Home

- **HeroSection** – `components/home/HeroSection.jsx`
  - Section héro avec animations Lottie, texte d'accroche, CTA
  - Mobile-first : height 60vh, swipe indicators, parallax minimal

- **Card** – `components/home/card.jsx`
  - Carte mobile avec image de fond et texte stylisé
  - Mobile-first : full-width, tap feedback, elevation

- **Profils** – `components/home/profils.jsx`
  - Liste des profils enfants (cartes avatar, bouton ajouter, supprimer)
  - Mobile-first : horizontal scroll, snap points, floating action button

- **Shop** – `components/home/shop.jsx`
  - Section boutique sur la page d'accueil
  - Mobile-first : grid 2x, infinite scroll

### 4.3 Onboarding

- **SplashScreen** – `components/onboarding/SplachScreen.jsx`
  - Écran de démarrage animé
  - Mobile-first : full-screen, transition smooth

- **OnFooter** – `components/onboarding/onFooter.jsx`
  - Footer de l'onboarding
  - Mobile-first : sticky bottom, skip option

### 4.4 Profiling (flux de profilage pédagogique)

- **ProfilingFlow** – `components/profiling/ProfilingFlow.jsx`
  - Orchestrateur du flux (étapes séquentielles)
  - Mobile-first : pageview, swipe navigation, progress indicator

- **SignUpChild** – `components/profiling/SignUpChild.jsx`
  - Formulaire d'inscription enfant (nom, prénom)
  - Mobile-first : autofocus, keyboard type, validation instant

- **AgeSelectionStep** – `components/profiling/AgeSelectionStep.jsx`
  - Sélection de la tranche d'âge (cartes cliquables, filtre digits)
  - Mobile-first : cards 3x, tap animation, haptic feedback

- **QuestionStep** – `components/profiling/QuestionStep.jsx`
  - Affichage des questions + choix de réponses
  - Mobile-first : cards swipeable, radio buttons, timer optionnel

### 4.5 Popup

- **PopupAdvertisement** – `components/popup/PopupAdvertisement.jsx`
  - Popup publicitaire (Dialog MUI, image, titre, description, CTA, bouton X)
  - Mobile-first : bottom sheet, swipe-to-dismiss, safe areas

### 4.6 Video / Produits

- **ListVideo (ProductCarousel)** – `components/video/ListVideo.jsx`
  - Carrousel horizontal de produits (scroll, cartes avec image, badges gratuit/premium/physique/virtuel)
  - Mobile-first : full-width cards, snap scrolling, infinite loading

### 4.7 Thanks

- **HeaderThank** – `components/Thanks/HeaderThank.jsx`
  - Header de la page de remerciement
  - Mobile-first : centered, animation

### 4.8 Auth

- **ProtectedRoute** – `components/ProtectedRoute.jsx`
  - HOC de protection des routes authentifiées
  - Mobile-first : loading skeleton, retry button

---

## 5. 
---

## 7. Stack technique frontend

| Technologie | Usage |
|-------------|-------|
| **React 18** | Framework UI |
| **Vite** | Build tool |
| **React Router v6** | Routing (BrowserRouter) |
| **Redux Toolkit** | State management |
| **redux-persist** | Persistance localStorage |
| **Material UI (MUI)** | Composants UI |
| **Axios** | Client HTTP |
| **react-toastify** | Notifications toast |
| **Lottie (lottie-react)** | Animations |
| **Custom CSS + MUI sx** | Styling |

---

## 8. Variables d'environnement

```env
VITE_API_URL=https://api.baoubab.space
VITE_WHATSAPP_NUMBER=+22500000000
```

---

## 9. Mobile-First Design Guidelines

### 9.1 HeroSection Mobile

- Height : 60vh sur mobile (vs 80vh desktop)
- Image : full-width, aspect ratio 16:9
- Text : taille 1.2rem (vs 1.5rem desktop)
- CTA : bouton sticky bottom, height 56px
- Animation : Lottie optimisé mobile (60fps, <2MB)
- Safe areas : padding-top pour status bar

### 9.2 Navigation

- Bottom navigation bar (vs header desktop)
- Hamburger menu pour options secondaires
- Swipe gestures pour navigation entre sections
- Back button respect Android/iOS conventions
- Floating Action Button pour actions principales

### 9.3 Cards & Lists

- Full-width cards sur mobile
- Horizontal scroll avec snap points
- Pull-to-refresh sur les listes
- Infinite scroll pour pagination
- Swipe-to-delete dans le panier

### 9.4 Forms

- Input type adapté (email, number, etc)
- Auto-focus sur premier champ
- Keyboard appearance adaptée
- Validation instantanée
- Submit button sticky bottom

### 9.5 Images & Médias

- Lazy loading pour les images
- Compression adaptative (WebP)
- Cache agressif (1 semaine)
- Placeholder animé pendant chargement
- Gestures : pinch-to-zoom, swipe gallery

### 9.6 Performance

- Bundle splitting par route
- Tree shaking des composants
- Service worker pour offline
- Cache-first strategy
- Skeleton loading states

---

## 10. Notes spécifiques Flutter/Dart

### 10.1 Équivalences React → Flutter

- React Router → GoRouter / Navigator 2.0
- Redux Toolkit → Bloc / Riverpod / Provider
- Material UI → Material Design 3 Flutter
- Axios → dio / http package
- Lottie → lottie_flutter
- react-toastify → fluttertoast / snackbar

### 10.2 Packages recommandés

```yaml
dependencies:
  flutter_secure_storage: # tokens JWT
  dio: # HTTP client
  go_router: # routing
  flutter_bloc: # state management
  cached_network_image: # image caching
  lottie: # animations
  url_launcher: # WhatsApp deep linking
  shared_preferences: # simple storage
  hive: # complex storage
  flutter_pdfview: # PDF viewer
  youtube_player_flutter: # YouTube player
  pull_to_refresh: # refresh gestures
  infinite_scroll_pagination: # pagination
```

### 10.3 Architecture Flutter

```
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   └── utils/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
├── presentation/
│   ├── pages/
│   ├── widgets/
│   └── providers/
└── main.dart
```

### 10.4 API Integration

- Utiliser `dio` avec intercepteurs pour auth
- Stocker tokens dans `flutter_secure_storage`
- Implémenter retry mechanism et timeout
- Gérer offline avec connectivity_plus

### 10.5 State Management

- `Bloc` pour les flux complexes (auth, profilage)
- `Provider` pour le state simple (UI, thème)
- `Repository pattern` pour la couche données
- `UseCase pattern` pour la logique métier

### 10.6 Mobile Features

- Push notifications (firebase_messaging)
- Biometric auth (local_auth)
- Deep linking (uni_links)
- Share functionality (share_plus)
- Camera integration (camera)
- File picker (file_picker)

---

## 11. Checklist Mobile Development

### 11.1 UI/UX

- [ ] Responsive design (320px → 768px+)
- [ ] Safe areas (notch, status bar)
- [ ] Touch targets (min 44px)
- [ ] Gesture support (swipe, pinch)
- [ ] Loading states et skeletons
- [ ] Error handling friendly
- [ ] Offline mode
- [ ] Dark mode support

### 11.2 Performance

- [ ] Bundle size < 10MB
- [ ] Startup time < 3s
- [ ] 60fps animations
- [ ] Memory usage < 200MB
- [ ] Battery optimisation
- [ ] Network optimisation
- [ ] Image optimisation
- [ ] Cache strategy

### 11.3 Features

- [ ] Auth OTP flow
- [ ] Profilage complet
- [ ] Panier et commandes
- [ ] Contenu premium (vidéo/PDF)
- [ ] WhatsApp integration
- [ ] Push notifications
- [ ] Offline mode
- [ ] Analytics tracking

### 11.4 Platform Specific

- [ ] iOS Human Interface Guidelines
- [ ] Android Material Design
- [ ] App Store guidelines
- [ ] Play Store guidelines
- [ ] Permissions handling
- [ ] Deep linking
- [ ] App indexing
- [ ] Background modes
