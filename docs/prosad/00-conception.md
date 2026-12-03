# PRO.SAD – Site institutionnel : dossier de conception (phase 0)

> **Signature :** PRO.SAD – ANCRER, TRANSMETTRE, RAYONNER
> **Statut du document :** proposition à valider avant tout développement.
> Toute information non documentée est marquée **« À compléter »**. Rien n'est inventé.

---

## 1. Examen des sources

### 1.1 Documents institutionnels
| Document attendu | Reçu ? | Usage |
|---|---|---|
| Statuts | **Non – À fournir** | Rôle exact des instances, pouvoirs statutaires |
| Règlement intérieur | **Non – À fournir** | Fonctionnement des commissions |
| Document Vision PRO.SAD 2032 | **Non – À fournir** | Contenu des axes Ancrer / Transmettre / Rayonner |
| Historique / rapports d'activité (15 ans) | **Non – À fournir** | Frise historique, projets, résultats |
| Liste des projets passés et en cours | **Non – À fournir** | Module Projets |
| Liste des partenaires (avec accord de publication) | **Non – À fournir** | Page Partenaires |
| Liste des membres publiables (avec consentement écrit) | **Non – À fournir** | Pages Gouvernance / Commissions |
| Photographies d'activités réelles (droits + consentement) | **Non – À fournir** | Galeries, illustrations |

Les seules informations établies (car données dans le cahier des charges) sont :
- Nom : **PRO.SAD – Promotion-Santé-Action-Développement** ;
- **15 années d'expérience** ; dynamique de redynamisation, consolidation, capitalisation, développement stratégique ;
- **Vision 2032** en trois orientations : **ANCRER, TRANSMETTRE, RAYONNER** ;
- Organisation de référence (§ 5).

### 1.2 Logo et couleurs
**Aucun logo n'a été trouvé dans le dépôt ni joint à la demande.** Les codes exacts du vert et de l'orange officiels ne peuvent donc pas être déterminés.
- Les maquettes utilisent des **valeurs provisoires** déclarées comme variables (`--prosad-green`, `--prosad-orange`), signalées « provisoires ».
- Dès réception du logo (SVG de préférence, sinon PNG haute définition), les codes seront extraits par échantillonnage des aplats, puis vérifiés en contraste (WCAG AA : 4,5:1 pour le texte). Si le vert ou l'orange officiel ne passe pas AA sur blanc pour du texte courant, on déclinera **une nuance foncée du même ton** réservée au texte — sans créer de nouvelle couleur principale.

### 1.3 Dépôt existant
Le dépôt `Baobap` héberge **BAOBAB**, un SaaS multi-organisations de pilotage (stratégie, projets, MEAL, finances, risques, documents, IA). Pile : Next.js 15 / React 19 / TypeScript / Tailwind 3 / Prisma / PostgreSQL / authentification maison / Vitest.
- BAOBAB est un **produit distinct** ; il ne doit pas être supprimé ni transformé en site PRO.SAD.
- Éléments réutilisables pour PRO.SAD : conventions TypeScript/Tailwind, modèle de permissions `ressource:action` vérifié côté serveur, journal d'audit, contrôle réel des types de fichiers, SEO (sitemap/robots/OG), CI.
- **Décision à prendre** (voir § 9) : emplacement du code PRO.SAD.

---

## 2. Architecture des pages

```
/                                   Accueil
/qui-sommes-nous                    Présentation
  /histoire                         15 ans – frise (À compléter)
  /vision-2032                      Ancrer · Transmettre · Rayonner
  /valeurs                          (À compléter – issues des statuts)
/gouvernance                        Organigramme interactif
  /assemblee-generale
  /coordination-nationale
  /secretariat-general              (inclut le dispositif administratif)
  /responsabilite-financiere
  /commissions                      Vue d'ensemble
    /scientifique
    /organisation
    /relations-exterieures
    /communication
/projets                            Liste filtrable (statut, zone, thème, période)
  /[slug]                           Fiche projet
/impact                             Résultats agrégés depuis les projets publiés
/ressources                         Bibliothèque numérique (recherche + filtres)
  /[slug]                           Fiche document
/actualites                         Articles, événements, communiqués, appels…
  /[slug]
  /evenements                       Agenda
  /mediatheque                      Photos & vidéos
/nous-rejoindre                     Adhésion, bénévolat, appels à candidatures
/contact                            Contact + partenariats (formulaires)
/mentions-legales, /confidentialite

/espace                             Administration (authentifiée)
  /tableau-de-bord
  /projets  /ressources  /actualites  /mediatheque
  /commissions/[code]               Contenus de la commission
  /documents-internes               Séparé du public
  /finances                         Responsabilité financière uniquement
  /membres                          Données personnelles – accès restreint
  /messages                         Formulaires reçus
  /utilisateurs  /journal           Administrateur général
```

Navigation principale (9 rubriques) : Accueil · Qui sommes-nous ? · Gouvernance · Projets et programmes · Résultats et impact · Ressources · Actualités · Nous rejoindre · Contact et partenariats.
Sur mobile : menu plein écran, bouton « Contact » toujours visible, fil d'Ariane sur les pages profondes.

---

## 3. Gouvernance – modèle respecté

```
Assemblée générale
        │
Coordination nationale  (pilotage général)
        │
 ┌──────┼───────────────────────────┐
Secrétariat général          Responsabilité financière
 └─ Dispositif administratif (rattaché, PAS une commission)
        │
Commissions (chacune : 1 responsable + membres)
 ├─ Scientifique
 ├─ Organisation
 ├─ Relations extérieures
 └─ Communication
```

> ⚠️ **À valider avec les statuts :** la position exacte des commissions (rattachées à la Coordination nationale ? au Secrétariat général ?) et celle de la Responsabilité financière ne sont pas précisées dans la demande. L'organigramme est piloté par la base de données (champ `parent_id`) : il suffira de corriger les rattachements, sans modifier le code.

Règles d'affichage :
- Chaque instance affiche uniquement une **description saisie et validée** par l'association ; à défaut, « À compléter ». Aucun pouvoir statutaire n'est déduit.
- Les missions des commissions reprennent **mot pour mot** la liste du cahier des charges, présentées comme « domaines d'intervention ».
- Une personne n'apparaît publiquement que si `consentement_publication = vrai` (date et preuve enregistrées).

---

## 4. Modèle de données (PostgreSQL / Supabase)

Conventions : `uuid` en clé primaire, `created_at/updated_at`, `created_by`, suppression logique (`deleted_at`), statut éditorial `brouillon → en_relecture → publie → archive`.

### 4.1 Organisation
| Table | Champs principaux |
|---|---|
| `instances` | id, code (`ag`, `cn`, `sg`, `rf`, `com_sci`, `com_org`, `com_rel`, `com_com`, `dispositif_admin`), type (`instance`/`commission`/`service`), nom, parent_id, description, ordre, statut_editorial |
| `commission_domaines` | id, instance_id, libelle, ordre |
| `personnes` | id, nom_affiche, fonction_publique, photo_path, bio_publique, **consentement_publication**, consentement_date, consentement_preuve_path |
| `personnes_privees` | personne_id (1-1), email, telephone, adresse, date_adhesion, notes — **jamais exposée publiquement** |
| `affectations` | personne_id, instance_id, role (`responsable`/`membre`), debut, fin |

### 4.2 Projets
| Table | Champs |
|---|---|
| `projets` | id, slug, titre, resume, contexte, objectifs (texte riche), zones (text[]), public_cible, activites, resultats, periode_debut, periode_fin, **statut** (`en_preparation`, `en_cours`, `termine`, `suspendu`, `archive`), thematiques (text[]), commission_pilote_id, statut_editorial, est_demonstration (bool) |
| `projet_partenaires` | projet_id, partenaire_id, role |
| `projet_medias` | projet_id, media_id, ordre |
| `projet_documents` | projet_id, ressource_id |
| `projet_indicateurs` | projet_id, libelle, valeur, unite, date_mesure, **source** (obligatoire), valide_par, valide_le |

> L'impact (`/impact`) n'agrège **que** les `projet_indicateurs` validés avec source. Aucun chiffre saisi à la main sur la page d'accueil.

### 4.3 Bibliothèque
| Table | Champs |
|---|---|
| `ressources` | id, slug, titre, resume, categorie (`rapport`, `etude`, `enquete`, `publication`, `note_conceptuelle`, `guide`, `capitalisation`, `support_formation`, `institutionnel`), annee, auteurs, mots_cles, langue, **niveau_acces** (`public`, `membres`, `instance`, `interne`), instance_id, fichier_path (bucket privé), taille, mime, statut_editorial |
| Recherche | colonne `tsvector` (français, sans accents via `unaccent`) + index GIN |

Téléchargement : toujours via une route serveur qui vérifie le droit puis délivre une **URL signée courte (60 s)**. Aucun bucket public pour les documents.

### 4.4 Actualités et médias
| Table | Champs |
|---|---|
| `publications` | id, slug, type (`article`, `actualite`, `evenement`, `communique`, `appel_candidatures`, `opportunite`), titre, chapo, contenu (JSON éditeur), image_id, date_publication, date_evenement, lieu, date_limite, instance_id, projet_id, statut_editorial, auteur_id, relu_par |
| `medias` | id, type (`photo`, `video`), path ou url_video, legende, credit, **lieu_date_reels**, **est_illustration** (si vrai : légende « Image d'illustration »), consentement_personnes |
| `partenaires` | id, nom, logo_path, url, type, **accord_publication** |

### 4.5 Échanges et administration
| Table | Champs |
|---|---|
| `messages_contact` | id, type (`contact`, `partenariat`, `adhesion`, `benevolat`, `candidature`), nom, email, organisation, objet, message, piece_jointe_path, traite, traite_par — **aucune lecture publique** |
| `finances_*` | (module de la Responsabilité financière ; tables privées, hors périmètre public) |
| `profils` | user_id (auth.users), personne_id, actif |
| `profil_roles` | user_id, role |
| `journal_audit` | acteur, action, table, ligne_id, avant, après, date |

---

## 5. Rôles et permissions

Principe : **moindre privilège**, vérification **en base (RLS)** et côté serveur, jamais seulement dans l'interface. Un utilisateur peut cumuler plusieurs rôles.

| Fonction ↓ / Rôle → | Admin général | Secrétariat gén. | C. scientifique | C. organisation | C. communication | C. relations ext. | Resp. financière |
|---|---|---|---|---|---|---|---|
| Utilisateurs & rôles | ✅ | – | – | – | – | – | – |
| Journal d'audit | ✅ | 👁 | – | – | – | – | – |
| Gouvernance (instances, affectations) | ✅ | ✅ | – | – | – | – | – |
| Données personnelles des membres | ✅ | ✅ | – | – | – | – | – |
| Documents internes | ✅ | ✅ | sa commission | sa commission | sa commission | sa commission | sa fonction |
| Projets (fiche) | ✅ | ✅ | ✅ créer/éditer | ✏ activités, période | 👁 + proposer médias | ✏ partenaires | – |
| Indicateurs de résultats (validation) | ✅ | – | ✅ | – | – | – | – |
| Ressources / publications scientifiques | ✅ | ✅ institutionnels | ✅ | – | ✏ mise en forme | – | – |
| Actualités, événements, médias | ✅ | ✏ communiqués | ✏ proposer | ✏ événements | ✅ **publier** | ✏ proposer | – |
| Partenaires | ✅ | 👁 | – | – | ✏ logos | ✅ | – |
| Messages reçus | ✅ | ✅ tous | – | – | contact | partenariat | – |
| Finances | ✅ (lecture) | 👁 synthèse | – | – | – | – | ✅ |
| Contenu « Sa commission » | ✅ | ✅ | sa page | sa page | sa page | sa page | – |

Légende : ✅ gérer · ✏ créer/modifier en brouillon · 👁 lire · – aucun accès.

**Circuit de publication :** toute contribution passe par `en_relecture` ; la **mise en ligne** est faite par la Commission communication (ou l'Administrateur général). À valider : faut-il une double validation (ex. Coordination nationale pour les communiqués officiels) ?

Mise en œuvre Supabase :
- fonction SQL `has_role(role)` / `in_instance(instance_id)` (`security definer`, `search_path` fixé) ;
- RLS activée sur **toutes** les tables ; lecture anonyme limitée à `statut_editorial = 'publie' AND deleted_at IS NULL` (+ `consentement_publication` pour `personnes`, `niveau_acces = 'public'` pour `ressources`) ;
- `personnes_privees`, `messages_contact`, `finances_*`, `journal_audit` : **aucune politique anonyme** ;
- insertion anonyme des messages via route serveur (validation zod + anti-spam : honeypot, limitation de débit, Turnstile optionnel) ;
- clé `service_role` uniquement côté serveur, jamais dans le navigateur.

---

## 6. Maquettes
- `maquettes/accueil.html` – page d'accueil (ouvrable dans un navigateur).
- `maquettes/tableau-de-bord.html` – espace d'administration.

Toutes les données y sont marquées **« Exemple de démonstration – à remplacer »** ou **« À compléter »**. Couleurs **provisoires** en attente du logo.

---

## 7. Choix techniques proposés
- **Next.js (App Router) + React + TypeScript + Tailwind** — cohérent avec le dépôt.
- **Supabase** (PostgreSQL, Auth par email/lien magique, Storage privé, RLS) comme demandé. BAOBAB utilise Prisma + auth maison : les deux ne sont pas mélangés.
- Rendu statique incrémental (ISR) des pages publiques → rapide sur réseau mobile ; images `next/image` en AVIF/WebP, tailles adaptées ; polices auto-hébergées ; budget JS minimal sur les pages publiques.
- Éditeur de contenu simple : **Tiptap** (titres, gras, listes, liens, images, citations), stocké en JSON et rendu côté serveur (pas de HTML brut injecté).
- SEO : métadonnées par page, Open Graph, sitemap dynamique, données structurées `NGO` / `Event` / `Article`.
- Accessibilité : RGAA/WCAG 2.2 AA (contrastes, navigation clavier, `prefers-reduced-motion`, textes alternatifs obligatoires à l'envoi d'une image).
- Tests : Vitest (règles métier), tests SQL des politiques RLS (pgTAP ou scripts), Playwright (parcours publics et droits d'accès).
- Langue : français (anglais en option ultérieure, à confirmer).

---

## 8. Informations manquantes (À compléter)
1. **Logo** officiel (SVG) → codes exacts vert/orange.
2. Statuts et règlement intérieur → rôles officiels des instances et rattachements.
3. Document **Vision 2032** → contenu de chaque orientation.
4. Date et lieu de création, siège, zones d'intervention historiques.
5. Mission, valeurs, objet social officiels.
6. Liste des projets (15 ans) avec pièces justificatives.
7. Résultats chiffrés **sourcés** (rapports).
8. Partenaires et accord de publication de leurs logos.
9. Responsables et membres des commissions **ayant consenti** à être présentés.
10. Photos réelles avec droits et consentements.
11. Coordonnées officielles (adresse, téléphone, email, réseaux sociaux).
12. Conditions d'adhésion (cotisation, procédure) pour « Nous rejoindre ».
13. Nom de domaine, hébergement, compte Supabase.
14. Mentions légales : numéro de récépissé / enregistrement de l'association.

---

## 9. Décisions à valider avant développement
1. **Emplacement du code** : le dépôt actuel est le produit BAOBAB. Recommandation : **dépôt dédié** `prosad-site`. Alternative : sous-dossier `prosad/` autonome dans ce dépôt (aucune suppression de BAOBAB).
2. **Supabase** confirmé (vs. réutiliser la pile Prisma de BAOBAB).
3. Rattachement des commissions dans l'organigramme (§ 3).
4. Circuit de validation des publications (§ 5).

## 10. Plan de développement (après validation)
| Lot | Contenu |
|---|---|
| 1 | Socle : projet Next.js, thème PRO.SAD, schéma Supabase + RLS + tests de politiques, authentification, rôles |
| 2 | Pages institutionnelles : Accueil, Qui sommes-nous, Vision 2032, Gouvernance + organigramme, 4 pages commissions |
| 3 | Module Projets (public + administration) |
| 4 | Bibliothèque numérique (recherche, filtres, téléchargement sécurisé) |
| 5 | Actualités, événements, médiathèque, éditeur |
| 6 | Formulaires (contact, partenariat, adhésion, candidature) + boîte de réception |
| 7 | Impact, Nous rejoindre, SEO, accessibilité, performance, documentation d'exploitation |
