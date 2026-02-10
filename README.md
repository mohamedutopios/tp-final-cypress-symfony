#  MedRDV - Application de gestion de rendez-vous médicaux

Application Symfony  avec suite de tests E2E Cypress (68 tests en TypeScript).

---

## 📋 Prérequis

| Outil | Version |
|-------|---------|
| **PHP** | ≥ 8.2 |
| **Composer** | ≥ 2 |
| **Symfony CLI** | dernière version |
| **Docker** | ≥ 20 |
| **Docker Compose** | ≥ 2 |
| **Node.js** | ≥ 18 |
| **npm** | ≥ 9 |

---

## 🚀 Installation

```bash
cd medrdv
chmod +x install.sh
./install.sh
```

Le script `install.sh` exécute automatiquement :

1. `composer install --no-scripts` (empêche Flex d'écraser les configs)
2. Restauration des fichiers de configuration (bundles.php, doctrine.yaml, docker-compose.yml, .env.local)
3. `php bin/console cache:clear`
4. `docker compose up -d` (MySQL 8.0 sur port 3307 + phpMyAdmin sur 8081)
5. `doctrine:database:create`
6. `doctrine:schema:update --force`
7. `doctrine:fixtures:load` (8 médecins, 10 patients, 15 rendez-vous)
8. `symfony server:start -d`

### Accès

| Service | URL |
|---------|-----|
| **Application** | https://127.0.0.1:8000 |
| **phpMyAdmin** | http://localhost:8081 |

> Si le port 8000 est occupé, Symfony choisit automatiquement un autre port (8001, 8002...). Notez le port affiché par `symfony server:start` et mettez à jour `cypress.config.ts` en conséquence.

---

## 🧪 Tests Cypress

### Installation

```bash
npm install
```

### Configuration du port

Le fichier `cypress.config.ts` est configuré sur le port **8003**. Si votre serveur Symfony tourne sur un autre port, modifiez :

```typescript
e2e: {
  baseUrl: "https://127.0.0.1:VOTRE_PORT",
}
```

### Lancement

```bash
npm run cy:open           # Mode interactif (UI Cypress)
npm run cy:run            # Mode headless (terminal)
npm run cy:run:chrome     # Avec Chrome
```

### Lancer par domaine

```bash
npm run cy:run:navigation     # Sidebar, routing, breadcrumb
npm run cy:run:dashboard      # Tableau de bord
npm run cy:run:patients       # CRUD + recherche patients
npm run cy:run:medecins       # CRUD + filtre médecins
npm run cy:run:rdv            # CRUD + statuts + filtre RDV
npm run cy:run:scenarios      # Parcours E2E complets
```

---

## 📂 Structure du projet

```
medrdv/
├── install.sh                           # Script d'installation automatique
├── docker-compose.yml                   # MySQL 8.0 + phpMyAdmin
├── composer.json                        # Dépendances PHP
├── package.json                         # Dépendances Cypress
├── cypress.config.ts                    # Configuration Cypress
├── tsconfig.json                        # Configuration TypeScript
│
├── config/
│   ├── bundles.php
│   ├── routes.yaml
│   ├── services.yaml
│   └── packages/
│       ├── doctrine.yaml                # MySQL (pas PostgreSQL)
│       ├── framework.yaml
│       └── twig.yaml
│
├── src/
│   ├── Controller/
│   │   ├── DashboardController.php      # Tableau de bord + stats
│   │   ├── PatientController.php        # CRUD patients + recherche
│   │   ├── MedecinController.php        # CRUD médecins + filtre
│   │   └── RendezVousController.php     # CRUD RDV + changement statut
│   ├── Entity/
│   │   ├── Patient.php                  # NSS, nom, prénom, email...
│   │   ├── Medecin.php                  # Spécialité, n° ordre, honoraires...
│   │   └── RendezVous.php               # Statut, durée, motif, notes
│   ├── Form/
│   │   ├── PatientType.php
│   │   ├── MedecinType.php
│   │   └── RendezVousType.php
│   ├── Repository/
│   │   ├── PatientRepository.php        # findBySearch()
│   │   ├── MedecinRepository.php        # findBySpecialite()
│   │   └── RendezVousRepository.php     # findByStatut(), findTodayRendezVous()...
│   └── DataFixtures/
│       └── AppFixtures.php              # 8 médecins, 10 patients, 15 RDV
│
├── templates/
│   ├── base.html.twig                   # Layout sidebar + Bootstrap 5.3
│   ├── dashboard/index.html.twig
│   ├── patient/{index,show,new,edit}.html.twig
│   ├── medecin/{index,show,new,edit}.html.twig
│   └── rendezvous/{index,show,new,edit}.html.twig
│
└── cypress/
    ├── support/
    │   ├── e2e.ts                       # Point d'entrée
    │   ├── commands.ts                  # Custom commands
    │   └── index.d.ts                   # Déclarations TypeScript
    ├── fixtures/
    │   ├── patients.json
    │   ├── medecins.json
    │   └── rendezvous.json
    └── e2e/
        ├── navigation/navigation.cy.ts  #  8 tests
        ├── dashboard/dashboard.cy.ts    #  7 tests
        ├── patients/patients.cy.ts      # 16 tests
        ├── medecins/medecins.cy.ts      # 10 tests
        ├── rendezvous/rendezvous.cy.ts  # 16 tests
        └── scenarios/scenarios.cy.ts    # 11 tests
```

### `navigation/navigation.cy.ts` — 8 tests

| Test | Description |
|------|-------------|
| Sidebar - logo | Vérifie l'affichage du logo et du nom MedRDV |
| Sidebar - liens | Vérifie la présence des 4 sections de navigation |
| Sidebar - lien actif | Vérifie la mise en surbrillance du lien courant |
| Sidebar - icônes | Vérifie la présence des icônes Bootstrap Icons |
| Routing - navigation | Navigue vers chaque section et vérifie l'URL |
| Routing - intercept | Intercepte les requêtes et vérifie le status 200 |
| Breadcrumb - affichage | Vérifie le fil d'Ariane sur une page de détail |
| Breadcrumb - retour liste | Vérifie le retour à la liste via le breadcrumb |

### `dashboard/dashboard.cy.ts` — 7 tests

| Test | Description |
|------|-------------|
| Titre | Vérifie le titre et sous-titre de la page |
| Cartes statistiques | Vérifie les 4 cartes avec valeurs numériques |
| Libellés | Vérifie Patients, Médecins, RDV aujourd'hui, RDV à venir |
| RDV du jour | Vérifie la section des rendez-vous du jour |
| Prochains RDV | Vérifie la section des prochains rendez-vous |
| Bouton Nouveau RDV | Vérifie la redirection vers /rendezvous/new |
| HTTP response | Intercepte et vérifie status 200 + content-type |

### `patients/patients.cy.ts` — 16 tests

| Test | Description |
|------|-------------|
| Liste - titre et compteur | Vérifie le titre et le nombre de patients |
| Liste - colonnes | Vérifie Nom, Email, Téléphone, Naissance, N° SS |
| Liste - données fixtures | Vérifie que Dupont, Leroy, Girard, Bonnet sont présents |
| Liste - boutons actions | Vérifie Voir et Modifier par ligne |
| Création - formulaire | Crée un patient via le custom command |
| Création - intercept POST | Intercepte le POST et vérifie les données |
| Création - validation | Vérifie le blocage si champs obligatoires vides |
| Fiche - informations | Vérifie Email, Tél, Naissance sur la fiche |
| Fiche - historique RDV | Vérifie la section historique |
| Fiche - lien modifier | Vérifie l'accès au formulaire de modification |
| Modification | Modifie téléphone et adresse |
| Suppression - confirm | Supprime après confirmation du dialogue |
| Suppression - intercept CSRF | Intercepte le POST et vérifie le token CSRF |
| Recherche - par nom | Recherche Dupont et vérifie les résultats |
| Recherche - touche Entrée | Soumet avec {enter} |
| Recherche - effacer | Efface et vérifie le retour à la liste complète |

### `medecins/medecins.cy.ts` — 10 tests

| Test | Description |
|------|-------------|
| Liste - cartes | Vérifie Dr., badge spécialité, bouton Détails |
| Liste - contact | Vérifie email et téléphone sur chaque carte |
| Création | Crée un médecin complet (nom, spécialité, honoraires...) |
| Création - spécialités select | Vérifie le contenu du select des spécialités |
| Fiche détaillée | Vérifie spécialité, contact et section planning |
| Modification | Modifie le numéro de téléphone |
| Suppression | Supprime après confirmation |
| Filtre - boutons | Vérifie les boutons avec Tous actif par défaut |
| Filtre - par spécialité | Filtre par Médecine générale et vérifie |
| Filtre - reset | Vérifie le retour à Tous |

### `rendezvous/rendezvous.cy.ts` — 16 tests

| Test | Description |
|------|-------------|
| Liste - tableau | Vérifie l'affichage avec 7+ colonnes |
| Liste - badges statut | Vérifie la présence d'un badge sur chaque ligne |
| Liste - liens Patient/Médecin | Vérifie les liens cliquables |
| Création - formulaire | Crée un RDV avec patient, médecin, date, motif |
| Création - selects dynamiques | Vérifie le contenu des selects Patient et Médecin |
| Création - intercept POST | Intercepte et vérifie method + status |
| Fiche - informations | Vérifie Patient, Médecin, Informations, Actions |
| Fiche - liens fiches | Vérifie les liens vers les fiches patient et médecin |
| Modification | Modifie le motif d'un RDV |
| Statut - boutons | Vérifie Confirmer et Annuler pour un RDV en attente |
| Statut - confirmer | Passe un RDV de En attente à Confirmé |
| Statut - annuler | Annule un RDV |
| Filtre - boutons | Vérifie Tous, En attente, Confirmés, Annulés, Terminés |
| Filtre - en attente | Filtre et vérifie badge bg-warning |
| Filtre - terminés | Filtre et vérifie badge bg-secondary |
| Filtre - couleurs CSS | Vérifie la correspondance statut → classe badge |

### `scenarios/scenarios.cy.ts` — 11 tests

| Test | Description |
|------|-------------|
| Parcours - créer patient | Crée Alice dans le scénario E2E |
| Parcours - créer médecin | Crée Dr. Marc chirurgien |
| Parcours - créer RDV | Prend RDV entre Alice et Dr. Marc |
| Parcours - retrouver RDV | Retrouve le RDV dans la liste |
| Parcours - confirmer + terminer | En attente → Confirmé → Terminé |
| Session - établir | Établit une session avec cy.session() |
| Session - réutiliser | Réutilise sans refaire le setup |
| Session - validate | cy.session() avec validate() |
| Cohérence - compteur patients | Compare dashboard vs nombre réel |
| Cohérence - compteur médecins | Compare dashboard vs nombre réel |
| Cohérence - historique patient | Vérifie que les RDV de Dupont apparaissent |

---

## 📦 Custom commands

Définis dans `cypress/support/commands.ts`, typés dans `cypress/support/index.d.ts` :

| Commande | Usage |
|----------|-------|
| `cy.createPatient({...})` | Remplit et soumet le formulaire /patient/new |
| `cy.createMedecin({...})` | Remplit et soumet le formulaire /medecin/new |
| `cy.createRendezVous({...})` | Remplit et soumet le formulaire /rendezvous/new |
| `cy.navigateTo("patients")` | Clique sur le lien sidebar correspondant |
| `cy.checkFlash("success", "créé")` | Vérifie un flash message Bootstrap |

---

## 📦 Fixtures de test

Fichiers JSON dans `cypress/fixtures/` utilisés avec `cy.fixture()` :

| Fichier | Contenu |
|---------|---------|
| `patients.json` | Patient à créer, données de modification, patient jetable, liste des existants |
| `medecins.json` | Médecin à créer, médecin jetable, liste des spécialités attendues |
| `rendezvous.json` | Mapping statuts ↔ libellés, mapping statuts ↔ classes CSS badges |

---

## 🔧 Concepts Cypress couverts

| Concept | Où il est utilisé |
|---------|-------------------|
| **Sélecteurs** `cy.get`, `cy.contains`, `cy.find`, `cy.within`, `cy.eq`, `cy.first`, `cy.parents` | navigation, dashboard, patients, medecins, rendezvous |
| **Interactions** `cy.click`, `cy.type`, `cy.clear`, `cy.select`, `{enter}`, `window:confirm` | patients, medecins, rendezvous |
| **Assertions** `should('exist')`, `be.visible`, `have.class`, `have.length`, `contain.text`, `have.value`, chaînage `.and()` | tous les fichiers |
| **Custom commands** `createPatient`, `createMedecin`, `createRendezVous`, `navigateTo`, `checkFlash` | patients, medecins, rendezvous, scenarios |
| **Fixtures** `cy.fixture('patients')` → chargement de données JSON | patients, medecins, rendezvous |
| **cy.intercept()** spy GET/POST, `cy.wait('@alias')`, `request.body`, `response.statusCode`, headers, token CSRF | navigation, dashboard, patients, rendezvous |
| **cy.session()** setup + validate, réutilisation de session | scenarios |
| **Hooks** `before()`, `beforeEach()` | tous les fichiers |
| **describe imbriqués** organisation Liste / Création / Modification / Suppression / Recherche | patients, medecins, rendezvous |

