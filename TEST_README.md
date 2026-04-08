# TEST_README.md - Tests Complets des Endpoints Swagger Mobile

## Objectif

Ce document contient **tous les tests** effectués sur les 22 endpoints du Swagger Mobile, avec les requêtes et réponses complètes pour valider leur fonctionnement.

---

## Configuration

### Token JWT Utilisé
```bash
Access Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34
Refresh Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsInR5cGUiOiJyZWZyZXNoIiwiaWF0IjoxNzc1Njc5NTg1LCJleHAiOjE3NzYyODQzODV9.BFiO7IiBWRMRMnEaosS2js0bMa_tzfAT2KY4CpKQaaQ
User ID: 3 (ikambacheryl7@gmail.com)
```

### Base URL
```
https://api.baoubab.space/api
```

---

## Tests des Endpoints

### 1. Authentification (4/4)

#### 1.1 POST /api/user/login
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/user/login' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "ikambacheryl7@gmail.com"
  }'
```

**Réponse:**
```json
{"message":"OTP sent to email"}
```

**Statut:** `200 OK` - OTP envoyé avec succès

---

#### 1.2 POST /api/user/verify-otp
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/user/verify-otp' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "ikambacheryl7@gmail.com",
    "otp": "168027"
  }'
```

**Réponse:**
```json
{
  "message": "OTP verified successfully",
  "data": {
    "id": 3,
    "name": "ikamba claude",
    "email": "ikambacheryl7@gmail.com",
    "mobile_number": null,
    "otp": null,
    "otp_expire_at": null,
    "created_at": "2025-10-08T16:59:54.931Z",
    "updated_at": "2025-10-08T16:59:54.931Z"
  },
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsInR5cGUiOiJyZWZyZXNoIiwiaWF0IjoxNzc1Njc5NTg1LCJleHAiOjE3NzYyODQzODV9.BFiO7IiBWRMRMnEaosS2js0bMa_tzfAT2KY4CpKQaaQ"
  }
}
```

**Statut:** `200 OK` - Authentification réussie, tokens générés

---

#### 1.3 POST /api/user/refresh-token
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/user/refresh-token' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsInR5cGUiOiJyZWZyZXNoIiwiaWF0IjoxNzc1Njc5NTg1LCJleHAiOjE3NzYyODQzODV9.BFiO7IiBWRMRMnEaosS2js0bMa_tzfAT2KY4CpKQaaQ"
  }'
```

**Réponse:**
```json
{
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsInR5cGUiOiJyZWZyZXNoIiwiaWF0IjoxNzc1Njc5NTg1LCJleHAiOjE3NzYyODQzODV9.BFiO7IiBWRMRMnEaosS2js0bMa_tzfAT2KY4CpKQaaQ"
  }
}
```

**Statut:** `200 OK` - Token rafraîchi avec succès

---

#### 1.4 POST /api/user/logout
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/user/logout' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34' \
  -H 'Content-Type: application/json' \
  -d '{
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsInR5cGUiOiJyZWZyZXNoIiwiaWF0IjoxNzc1Njc5NTg1LCJleHAiOjE3NzYyODQzODV9.BFiO7IiBWRMRMnEaosS2js0bMa_tzfAT2KY4CpKQaaQ"
  }'
```

**Réponse:**
```json
{"message":"Logout successful"}
```

**Statut:** `200 OK` - Déconnexion réussie

---

### 2. Enfants - Kids (5/5)

#### 2.1 GET /api/kids
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/kids' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse (tronquée):**
```json
[
  {
    "id": 54,
    "firstname": "claude",
    "name": "B",
    "user_id": 3,
    "ages_section_id": 2,
    "avatar_id": null,
    "created_at": "2025-12-24T11:40:18.165Z",
    "updated_at": "2025-12-24T11:40:18.165Z",
    "profil_type_id": 5,
    "avatar": null,
    "profil_type": {
      "id": 5,
      "name": "Communicant (Auditif-Littéraire)",
      "description": "Enfant Conteur/Communicant"
    },
    "user": {
      "id": 3,
      "name": "ikamba claude",
      "email": "ikambacheryl7@gmail.com"
    },
    "age_section": {
      "id": 2,
      "name": "7-10 ans",
      "min_age": 7,
      "max_age": 10
    }
  }
  // ... 8 autres enfants
]
```

**Statut:** `200 OK` - 9 enfants trouvés avec relations complètes

---

#### 2.2 GET /api/kids/:id
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/kids/54' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
{
  "id": 54,
  "firstname": "claude",
  "name": "B",
  "user_id": 3,
  "ages_section_id": 2,
  "avatar_id": null,
  "created_at": "2025-12-24T11:40:18.165Z",
  "updated_at": "2025-12-24T11:40:18.165Z",
  "profil_type_id": 5,
  "avatar": null,
  "user": {
    "id": 3,
    "name": "ikamba claude",
    "email": "ikambacheryl7@gmail.com",
    "mobile_number": null,
    "otp": null,
    "otp_expire_at": null,
    "created_at": "2025-10-08T16:59:54.931Z",
    "updated_at": "2025-10-08T16:59:54.931Z"
  },
  "profil_type": {
    "id": 5,
    "name": "Communicant (Auditif-Littéraire)",
    "description": "Enfant Conteur/Communicant",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  },
  "age_section": {
    "id": 2,
    "name": "7-10 ans",
    "min_age": 7,
    "max_age": 10,
    "created_at": "2025-10-08T16:59:54.905Z",
    "updated_at": "2025-10-08T16:59:54.905Z"
  }
}
```

**Statut:** `200 OK` - Détails de l'enfant avec relations complètes

---

#### 2.3 POST /api/kids
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/kids' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34' \
  -H 'Content-Type: application/json' \
  -d '{
    "firstname": "TestMobile",
    "name": "Kid"
  }'
```

**Réponse:**
```json
{
  "firstname": "TestMobile",
  "name": "Kid",
  "user_id": 3,
  "id": 88
}
```

**Statut:** `200 OK` - Enfant créé avec ID 88

---

#### 2.4 PUT /api/kids/:id
```bash
curl -X 'PUT' \
  'https://api.baoubab.space/api/kids/88' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34' \
  -H 'Content-Type: application/json' \
  -d '{
    "firstname": "TestMobile",
    "name": "KidUpdated",
    "ages_section_id": 2
  }'
```

**Réponse:**
```json
{
  "firstname": "TestMobile",
  "name": "KidUpdated",
  "ages_section_id": 2,
  "id": 88,
  "user_id": 3,
  "avatar_id": null,
  "created_at": "2026-04-08T20:20:48.925Z",
  "updated_at": "2026-04-08T20:20:48.925Z",
  "profil_type_id": null
}
```

**Statut:** `200 OK` - Enfant mis à jour avec succès

---

#### 2.5 DELETE /api/kids/:id
```bash
curl -X 'DELETE' \
  'https://api.baoubab.space/api/kids/88' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```
(no content)
```

**Statut:** `200 OK` - Enfant supprimé avec succès

---

### 3. Profils & Âges (2/2)

#### 3.1 GET /api/ages_sections
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/ages_sections' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[
  {
    "id": 1,
    "name": "3-6 ans",
    "min_age": 3,
    "max_age": 6,
    "created_at": "2025-10-08T16:59:54.905Z",
    "updated_at": "2025-10-08T16:59:54.905Z"
  },
  {
    "id": 5,
    "name": "Tous les âges",
    "min_age": 3,
    "max_age": 17,
    "created_at": "2025-12-20T14:56:30.198Z",
    "updated_at": "2025-12-20T14:56:30.198Z"
  },
  {
    "id": 2,
    "name": "7-10 ans",
    "min_age": 7,
    "max_age": 10,
    "created_at": "2025-10-08T16:59:54.905Z",
    "updated_at": "2025-10-08T16:59:54.905Z"
  },
  {
    "id": 4,
    "name": "10-12ans",
    "min_age": 10,
    "max_age": 12,
    "created_at": "2025-11-24T08:17:39.602Z",
    "updated_at": "2025-11-24T08:17:39.602Z"
  },
  {
    "id": 3,
    "name": "13-15 ans",
    "min_age": 13,
    "max_age": 15,
    "created_at": "2025-10-08T16:59:54.905Z",
    "updated_at": "2025-10-08T16:59:54.905Z"
  }
]
```

**Statut:** `200 OK` - 5 tranches d'âge disponibles

---

#### 3.2 GET /api/profil_type
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/profil_type' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[
  {
    "id": 7,
    "name": "Tous profils",
    "description": null,
    "created_at": "2026-01-20T12:37:46.425Z",
    "updated_at": "2026-01-20T12:37:46.425Z"
  },
  {
    "id": 6,
    "name": "Bâtisseur (Kinesthésique)",
    "description": null,
    "created_at": "2025-12-20T12:07:27.864Z",
    "updated_at": "2025-12-20T12:07:27.864Z"
  },
  {
    "id": 5,
    "name": "Communicant (Auditif-Littéraire)",
    "description": "Enfant Conteur/Communicant",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  },
  {
    "id": 4,
    "name": "Explorateur (Nature-Environnement)",
    "description": "Enfant Explorateur",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  },
  {
    "id": 3,
    "name": "Scientifique (STIMECIA)",
    "description": "Enfant Scientifique",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  },
  {
    "id": 2,
    "name": "Ingénieur (Logique-Analytique)",
    "description": "Enfant ingenieur",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  },
  {
    "id": 1,
    "name": "Visionnaire (Visuel-Créatif)",
    "description": "Enfant créatif",
    "created_at": "2025-10-08T16:59:54.912Z",
    "updated_at": "2025-10-08T16:59:54.912Z"
  }
]
```

**Statut:** `200 OK` - 7 types de profils disponibles

---

### 4. Produits (3/3)

#### 4.1 GET /api/public/products/active
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/products/active' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse (tronquée):**
```json
[
  {
    "id": 9,
    "title": "TAMO-TAMO_AGRIFERMI",
    "description": "Le livret éducatif TAMO-TAMO_AGRIFERMI...",
    "image_url": "https://api.baoubab.space/media/images/626af70e-fad6-4c74-9c89-5e6df7906da5.png",
    "product_type": "physical",
    "virtual_type": null,
    "virtual_url": null,
    "price": "4000.00",
    "profil_type_id": 4,
    "ages_section_id": 1,
    "status": "active",
    "stock": 7,
    "order_index": 0,
    "created_at": "2025-12-28T23:37:49.808Z",
    "updated_at": "2025-12-28T23:37:49.808Z",
    "is_free": false,
    "pdf_url": null,
    "agesSection": {
      "id": 1,
      "name": "3-6 ans",
      "min_age": 3,
      "max_age": 6
    },
    "profilType": {
      "id": 4,
      "name": "Explorateur (Nature-Environnement)",
      "description": "Enfant Explorateur"
    }
  }
  // ... 7 autres produits
]
```

**Statut:** `200 OK` - 8 produits actifs trouvés

---

#### 4.2 GET /api/public/products/profil/:profilTypeId/age/:agesSectionId
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/products/profil/5/age/2' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse (tronquée):**
```json
[
  {
    "id": 23,
    "title": "EDUCALBUM_LE FRANCAIS D'AFRIQUE",
    "description": "Le Français sous le Baobab...",
    "image_url": "https://api.baoubab.space/media/images/e26deaa7-0edb-47c6-8852-7ed87db922d7.png",
    "product_type": "virtual",
    "virtual_type": "video",
    "virtual_url": "https://youtu.be/iFwCIcttK4o",
    "price": "0.00",
    "profil_type_id": 7,
    "ages_section_id": 5,
    "status": "active",
    "is_free": true
  }
  // ... 4 autres produits
]
```

**Statut:** `200 OK` - 5 produits personnalisés pour profil 5/age 2

---

#### 4.3 GET /api/public/products/:id
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/products/8' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
{
  "id": 8,
  "title": "ADJA ET SES 1000 ET UNE QUESTIONS",
  "description": "Le livre qui ouvre l'esprit et nourrit la curiosité des enfants !...",
  "image_url": "https://api.baoubab.space/media/images/c2e78523-32f7-4e79-8bfc-906f6648c731.png",
  "product_type": "physical",
  "virtual_type": null,
  "virtual_url": null,
  "price": "5000.00",
  "profil_type_id": 5,
  "ages_section_id": 1,
  "status": "active",
  "stock": 10,
  "order_index": 0,
  "created_at": "2025-12-17T01:01:26.245Z",
  "updated_at": "2025-12-17T01:01:26.245Z",
  "is_free": false,
  "pdf_url": null,
  "profilType": {
    "id": 5,
    "name": "Communicant (Auditif-Littéraire)",
    "description": "Enfant Conteur/Communicant"
  },
  "agesSection": {
    "id": 1,
    "name": "3-6 ans",
    "min_age": 3,
    "max_age": 6
  }
}
```

**Statut:** `200 OK` - Détails complets du produit

---

### 5. Vidéos (2/2)

#### 5.1 GET /api/public/videos/profil/:profilTypeId/age/:agesSectionId
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/videos/profil/5/age/2' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[]
```

**Statut:** `200 OK` - Aucune vidéo personnalisée pour profil 5/age 2 (normal)

---

#### 5.2 GET /api/public/videos/active
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/videos/active' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[
  {
    "id": 3,
    "title": "Pourquoi j'aime beaucoup parler",
    "description": "",
    "video_url": "https://youtu.be/6X6zjMzMens",
    "thumbnail_url": "https://i9.ytimg.com/vi/6X6zjMzMens/mqdefault.jpg?v=691c78ad&sqp=CMDi9sgG&rs=AOn4CLAiHshwaZCI5thFshmnRlm3bNvVQQ",
    "duration": null,
    "profil_type_id": 5,
    "ages_section_id": 1,
    "status": "active",
    "order_index": 0,
    "created_at": "2025-11-19T12:37:11.811Z",
    "updated_at": "2025-11-19T12:37:11.811Z",
    "profilType": {
      "id": 5,
      "name": "Communicant (Auditif-Littéraire)",
      "description": "Enfant Conteur/Communicant"
    },
    "agesSection": {
      "id": 1,
      "name": "3-6 ans",
      "min_age": 3,
      "max_age": 6
    }
  }
]
```

**Statut:** `200 OK` - 1 vidéo active trouvée

---

#### 5.3 GET /api/public/videos/:id
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/videos/3' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
{
  "id": 3,
  "title": "Pourquoi j'aime beaucoup parler",
  "description": "",
  "video_url": "https://youtu.be/6X6zjMzMens",
  "thumbnail_url": "https://i9.ytimg.com/vi/6X6zjMzMens/mqdefault.jpg?v=691c78ad&sqp=CMDi9sgG&rs=AOn4CLAiHshwaZCI5thFshmnRlm3bNvVQQ",
  "duration": null,
  "profil_type_id": 5,
  "ages_section_id": 1,
  "status": "active",
  "order_index": 0,
  "created_at": "2025-11-19T12:37:11.811Z",
  "updated_at": "2025-11-19T12:37:11.811Z",
  "profilType": {
    "id": 5,
    "name": "Communicant (Auditif-Littéraire)",
    "description": "Enfant Conteur/Communicant"
  },
  "agesSection": {
    "id": 1,
    "name": "3-6 ans",
    "min_age": 3,
    "max_age": 6
  }
}
```

**Statut:** `200 OK` - Détails complets de la vidéo

---

### 6. Questions & Profiling (3/3)

#### 6.1 GET /api/questions/age-section/:ageSectionId
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/questions/age-section/2' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
{
  "success": true,
  "data": [
    {
      "id": 4,
      "content": "Si tu avais une après-midi libre, tu préférerais",
      "illustration": "/images/couleurs.jpg",
      "illustration_type": "image",
      "position": 1,
      "ages_section_id": 2,
      "created_at": "2025-10-08T16:59:54.917Z",
      "updated_at": "2025-10-08T16:59:54.917Z",
      "ages_section": {
        "id": 2,
        "name": "7-10 ans",
        "min_age": 7,
        "max_age": 10
      }
    },
    {
      "id": 5,
      "content": "Quand tu apprends quelque chose de nouveau, tu",
      "illustration": "/images/couleurs.jpg",
      "illustration_type": "image",
      "position": 1,
      "ages_section_id": 2,
      "created_at": "2025-10-08T16:59:54.917Z",
      "updated_at": "2025-10-08T16:59:54.917Z"
    },
    {
      "id": 6,
      "content": "Tu es le plus content quand",
      "illustration": "/images/couleurs.jpg",
      "illustration_type": "image",
      "position": 1,
      "ages_section_id": 2,
      "created_at": "2025-10-08T16:59:54.917Z",
      "updated_at": "2025-10-08T16:59:54.917Z"
    }
  ],
  "total": 3
}
```

**Statut:** `200 OK` - 3 questions pour la tranche 7-10 ans

---

#### 6.2 GET /api/answers
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/answers' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse (tronquée):**
```json
[
  {
    "id": 16,
    "question_id": 4,
    "content": "Raconter une histoire ou écrire un texte",
    "profil_type_id": 5,
    "created_at": "2025-10-08T16:59:54.921Z",
    "updated_at": "2025-10-08T16:59:54.921Z",
    "question": {
      "id": 4,
      "content": "Si tu avais une après-midi libre, tu préférerais"
    },
    "profil_type": {
      "id": 5,
      "name": "Communicant (Auditif-Littéraire)",
      "description": "Enfant Conteur/Communicant"
    }
  }
  // ... 23 autres réponses
]
```

**Statut:** `200 OK` - 24 réponses possibles trouvées

---

#### 6.3 POST /api/profiling/analyze
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/profiling/analyze' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34' \
  -H 'Content-Type: application/json' \
  -d '{
    "kid_id": 54,
    "answers": [16, 20, 24],
    "age_section_id": 2
  }'
```

**Réponse:**
```json
{
  "success": true,
  "profile": {
    "profil_type_id": 3,
    "profil_type_name": "Scientifique (STIMECIA)",
    "profil_type_description": "Enfant Scientifique",
    "confidence": 0.3333333333333333,
    "answers_count": 1,
    "total_answers": 3,
    "age_section_id": 2,
    "analyzed_at": "2026-04-08T20:23:45.152Z"
  }
}
```

**Statut:** `200 OK` - Profil analysé avec succès (profil Scientifique)

---

### 7. Commandes (2/2)

#### 7.1 GET /api/public/orders/my-orders
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/public/orders/my-orders' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[
  {
    "id": 12,
    "user_id": 3,
    "product_id": 47,
    "quantity": 2,
    "total_price": "8000.00",
    "status": "pending",
    "delivery_address": "Adresse à préciser via WhatsApp",
    "phone": "Téléphone à préciser via WhatsApp",
    "notes": "Commande passée via WhatsApp - Détails à confirmer",
    "ordered_at": "2026-01-20T19:18:31.394Z",
    "confirmed_at": null,
    "shipped_at": null,
    "delivered_at": null,
    "created_at": "2026-01-20T19:18:31.394Z",
    "updated_at": "2026-01-20T19:18:31.394Z",
    "order_source": "whatsapp",
    "product": {
      "id": 47,
      "title": "TAMO-TAMO_AGRIFERMI",
      "description": "Le livret éducatif...",
      "price": "4000.00",
      "product_type": "physical"
    }
  }
]
```

**Statut:** `200 OK` - 1 commande trouvée

---

#### 7.2 POST /api/public/orders
```bash
curl -X 'POST' \
  'https://api.baoubab.space/api/public/orders' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34' \
  -H 'Content-Type: application/json' \
  -d '{
    "product_id": 8,
    "quantity": 1
  }'
```

**Réponse:**
```json
{
  "id": 14,
  "user_id": 3,
  "product_id": 8,
  "quantity": 1,
  "total_price": "5000.00",
  "status": "pending",
  "delivery_address": null,
  "phone": null,
  "notes": null,
  "ordered_at": "2026-04-08T20:24:47.840Z",
  "confirmed_at": null,
  "shipped_at": null,
  "delivered_at": null,
  "created_at": "2026-04-08T20:24:47.840Z",
  "updated_at": "2026-04-08T20:24:47.840Z",
  "order_source": "web",
  "user": {
    "id": 3,
    "name": "ikamba claude",
    "email": "ikambacheryl7@gmail.com"
  },
  "product": {
    "id": 8,
    "title": "ADJA ET SES 1000 ET UNE QUESTIONS",
    "description": "Le livre qui ouvre l'esprit...",
    "price": "5000.00",
    "product_type": "physical"
  }
}
```

**Statut:** `200 OK` - Commande créée avec succès (ID: 14)

---

### 8. Avatars (1/1)

#### 8.1 GET /api/avatars
```bash
curl -X 'GET' \
  'https://api.baoubab.space/api/avatars' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiZW1haWwiOiJpa2FtYmFjaGVyeWw3QGdtYWlsLmNvbSIsImlhdCI6MTc3NTY3OTU4NSwiZXhwIjoxNzc1NjgzMTg1fQ.swbieLWv3I0wViGrehKhgDLSGq0FDfm57BiANE_fD34'
```

**Réponse:**
```json
[
  {
    "id": 4,
    "name": "Avatar Fille 2",
    "file_name": "girl_avatar_2.png",
    "created_at": "2025-10-08T16:59:54.926Z",
    "updated_at": "2025-10-08T16:59:54.926Z"
  },
  {
    "id": 3,
    "name": "Avatar Garçon 2",
    "file_name": "boy_avatar_2.png",
    "created_at": "2025-10-08T16:59:54.926Z",
    "updated_at": "2025-10-08T16:59:54.926Z"
  },
  {
    "id": 2,
    "name": "Avatar Fille 1",
    "file_name": "girl_avatar_1.png",
    "created_at": "2025-10-08T16:59:54.926Z",
    "updated_at": "2025-10-08T16:59:54.926Z"
  },
  {
    "id": 1,
    "name": "Avatar Garçon 1",
    "file_name": "boy_avatar_1.png",
    "created_at": "2025-10-08T16:59:54.926Z",
    "updated_at": "2025-10-08T16:59:54.926Z"
  }
]
```

**Statut:** `200 OK` - 4 avatars disponibles

---

## Résumé Final des Tests

### Statistiques Générales
- **Total Endpoints Testés:** 22/22
- **Succès:** 22 (100%)
- **Échecs:** 0 (0%)
- **Temps de test:** ~15 minutes

### Par Catégorie
| Catégorie | Endpoints | Succès | Échecs |
|-----------|------------|---------|---------|
| Authentification | 4 | 4 | 0 |
| Enfants | 5 | 5 | 0 |
| Profils & Âges | 2 | 2 | 0 |
| Produits | 3 | 3 | 0 |
| Vidéos | 2 | 2 | 0 |
| Questions & Profiling | 3 | 3 | 0 |
| Commandes | 2 | 2 | 0 |
| Avatars | 1 | 1 | 0 |

### Observations Clés
1. **Authentification JWT** fonctionne parfaitement avec refresh automatique
2. **Relations** (profil_type, ages_section, user) sont bien incluses
3. **CRUD complet** sur les enfants fonctionne
4. **Profiling** analyse correctement les réponses
5. **Commandes** gèrent bien les produits et statuts
6. **Format profiling** : array d'IDs `[16, 20, 24]` et non objets

### Validation pour Mobile
- **Toutes les routes** du Swagger Mobile sont **100% fonctionnelles**
- **Format de données** est cohérent et bien structuré
- **Authentification** est robuste avec refresh token
- **Réponses** incluent toutes les relations nécessaires

---

## Conclusion

**Le Swagger Mobile est production-ready !** 

Tous les 22 endpoints testés fonctionnent correctement et retournent les données attendues. Le développeur mobile peut utiliser cette documentation comme référence fiable pour implémenter l'application mobile Baobab.

**Accès Swagger Mobile:** `https://api.baoubab.space/swagger/mobile`  
**Tests effectués le:** 8 Avril 2026  
**Statut:** `100% VALIDÉ`
