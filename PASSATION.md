# Budget.Go.Family — passation (état au 30/09/2026, version 3.0)

Application de budget familial **Budget.Go.Family by NORD DIGITAL** (propriétaire : Sam-san, Madagascar, admin `gosamsan1122@gmail.com`). Vendue par **Go Codes**.

## Stack
- Vite + React 19 + TypeScript + Tailwind v3 (thèmes par variables CSS : menthe par défaut, soleil, lagon, tropique, océan). Police Poppins embarquée.
- Supabase (projet `lzvycmzrmxctklurdlsu`) : Postgres + RLS, RPC SECURITY DEFINER, Storage `attachments` (200 Mo/compte, photos ~150 Ko), Auth email/mot de passe.
- Capacitor 8 Android (appId `mg.budgetfamille.app`) : empreinte, notifications locales, fichiers, partage. PWA pour le web (`base: './'`).
- GitHub Actions : `apk.yml` (APK debug → release `apk-latest`, fichier `BudgetFamille.apk`) et `pages.yml` (dist → branche gh-pages).
- Dépôt : anciennement `satanatenaizy-lab/budget-famille`, **déplacé** (probablement `nord-digital-go/budget-famille`). Web attendu : https://nord-digital-go.github.io/budget-famille/

## Règles NORD DIGITAL (tous les projets)
- « By NORD DIGITAL » obligatoire (accueil et sous le bouton de déconnexion).
- Blocage des anciennes versions avec le message exact : « Vous utilisez l'ancienne version de Budget.Go.Family, merci de contacter Nord Digital svp. »

## Versions et mises à jour
- `src/lib/version.ts` : `APP_VERSION = 30`, `APP_LABEL = '3.0'`. **Augmenter à chaque publication.**
- Table `app_config` (lecture publique) : `min_version` (=30), `latest_version` (=30), `apk_url`, `web_url`.
  - APK avec version < `latest_version` → bandeau « Nouvelle version disponible ».
  - version < `min_version` → écran bloquant avec le message NORD DIGITAL.
- **À FAIRE** : les versions ≤ 2.2 ne lisent pas `app_config`. Une fois l'APK 3.0 confirmée installée, les bloquer côté serveur :
  - modifier `my_access()` pour renvoyer `(false, null)` ;
  - modifier `redeem_go_code(text)` pour lever l'exception avec le message NORD DIGITAL.
  - La 3.0 utilise `my_access_v3` et `redeem_go_code_v3`.
- Mettre `apk_url` / `web_url` de `app_config` sur le nouveau propriétaire du dépôt.

## Fonctionnalités en place
- Carnets partagés par code : changement de carnet, suppression (`delete_carnet`, créateur, pas le seul carnet), sortie (`leave_carnet`). Couleur différente par carnet.
- Opérations : catégories à sous-niveaux (natives verrouillées, « Perso » modifiables, icônes), kg/kapoaka, enfants/école, « Pour qui », référence MVola/Orange.
- Accueil : filtres (type, jour, catégorie, compte, membre) et résumé du jour ou de la sélection. Le nom mène à « Mon profil ». Icône ✉ avec pastille.
- Budget, Épargne (banque/MVola/Orange, mensuel + rappel, photos), Dettes (historique, photos), Graphiques (global, catégories, évolution).
- Faire les courses : date de la liste (`shopping_lists.planned_on`), statuts brouillon → prête → terminée/annulée ; la finalisation crée une dépense par article dans sa catégorie, à la date choisie.
- Catégories v6 : Véhicule, Maison, Électronique (Téléphone/Ordinateur › Achat/Réparation). Informatique retirée de Loisirs.
- Boîte de réception pour tous : tables `admin_messages` (to_user null = tous) et `admin_message_reads`. Lecture seule pour les utilisateurs, l'admin envoie (Boîte de réception ou fiche utilisateur). Pastilles de non lus.
- Remarques des utilisateurs → table `feedback` (vue admin avec statuts).
- Go Codes : format `BF` + 7 caractères + initiale du prénom, usage unique, durées 30/90/180/365 jours. Section admin « Utilisateurs » (`admin_users`, `admin_create_go_code`, `admin_revoke_go_code`). Écran Go Code bloquant si l'abonnement a expiré.
- Politique de confidentialité (`src/screens/Privacy.tsx`, page dans Compte), case obligatoire à l'inscription (métadonnées `privacy_accepted_at`, `privacy_version`).
- Sécurité : verrou empreinte/visage, déconnexion automatique 8 h / 18 h, effacement des données par le créateur, export JSON/CSV.

## Carnet de travail (v3.7.0)
- Section « Carnet de travail » (Compte, Voir tout › Suivre, barre latérale), **réservée au compte gosamsan1122@gmail.com** (`src/lib/owner.ts` côté appli, RLS sur l'e-mail côté serveur) : rendez-vous, tâches, notes, chaque élément s'ouvre en fiche détaillée (modifier, supprimer, marquer terminée), au style du carnet WORK YAS (bleu encre, Bricolage Grotesque / IBM Plex Sans / JetBrains Mono, CSS limité à `.ct` dans `src/screens/travail.css`).
- Tables `work_events`, `work_tasks`, `work_notes` (RLS : chaque utilisateur ne voit que ses lignes). SQL : `supabase/carnet_travail.sql` — **à exécuter dans Supabase avant de publier la 3.7.0** (sinon l'écran affiche « pas encore activé »).
- Rappels : notifications locales de l'APK (`src/lib/travail.ts`, ids 2 000 000+, `extra.kind = 'travail'`), reprogrammées à chaque ouverture de l'écran. Journée entière : la veille à 20h ou 8h. Hebdomadaire : notification répétée le même jour de la semaine.

- Thème **Encre** (bleu encre, polices Bricolage Grotesque / IBM Plex Sans / JetBrains Mono) dans Compte › Thème de couleur, visible seulement pour le compte propriétaire (`ownerOnly` dans `src/lib/theme.ts`).

## Business Pro (v3.8.0)
- Section **Business Pro** réservée aux partenaires `gosamsan1122@gmail.com` et `raharisoamaevahchloe@gmail.com` (Chloé, nièce et partenaire de Sam-san) : `PARTNER_EMAILS` / `isPartner()` dans `src/lib/owner.ts`, table `app_partners` + fonction `is_partner()` côté serveur (fait foi pour les données).
- Contenu : fournisseurs (nom, quartier, téléphone, produits, saison par mois), clients (nom, région, téléphone, produits), transactions achat/vente (quantité, unité, prix, montant en Ar, paiement), historique par contact et bilan par produit. Bouton « Contacter » : appel, SMS, WhatsApp, copier le numéro. Données **communes aux deux partenaires**.
- Accueil : carte sombre « Business Pro » (achats/ventes du mois, fournisseurs en saison). Aussi dans Compte, « Voir tout » et la barre latérale.
- Thème sombre repris de l'artifact « Carnets fournisseurs », CSS limité à `.bp` / `.bp-glance` dans `src/screens/business.css`.
- Accès illimité des partenaires : `my_access_v3()` renvoie une fin d'accès au 31/12/2999 pour eux (même signature, marche aussi avec l'APK déjà installée). Chloé n'est pas administratrice. Carte « Partenaire · accès illimité » dans Compte.
- Tables `bp_fournisseurs`, `bp_clients`, `bp_transactions` (RLS : `is_partner()`). SQL : `supabase/business_pro.sql` — **à exécuter dans Supabase avant de publier la 3.8.0** (sinon l'écran affiche « pas encore activé »).
- v3.8.1 : en haut de Business Pro, les deux partenaires se voient (nom, téléphone, e-mail, bouton Contacter) et chaque fiche/transaction indique « par … ». Seulement dans cette section. RPC `bp_partners()` (renvoie quelque chose uniquement à un partenaire) : `supabase/business_pro_partenaires.sql`, à exécuter après `business_pro.sql`.
- v3.8.1 : Carnet de travail — plus de formulaire affiché d'office. Boutons « + Nouveau rendez-vous », « + Nouvelle tâche », « + Nouvelle note » qui ouvrent le formulaire dans une fiche (`AddSheet` dans `Travail.tsx`). Règle de Sam-san pour toutes ses apps : un bouton d'ajout d'abord, le formulaire ensuite.

## Mode PRO (v3.9.0)
- **Passer en PRO** (Organiser / personnaliser) : ouvert à tous. Enregistré dans `pro_users`, puis l'utilisateur est **déconnecté** et se reconnecte sur l'interface PRO (message « Compte PRO activé » à la connexion).
- En PRO, l'onglet **Portefeuille** devient **Business Pro** ; le Portefeuille passe dans « Voir tout » (et Compte, barre latérale).
- Business Pro = espace à projets (`src/screens/Pro.tsx`) :
  - **Carnet de travail** pour chaque utilisateur PRO (son propre carnet, RLS `user_id = auth.uid()`), en thème sombre ;
  - **Projet Légumes** (`LegumesPage`) : membres Sam-san + Chloé ;
  - **Projet NORD DIGITAL** (`NordDigitalPage`, v3.9.1) : membres Sam-san + andrinirinaonja@gmail.com, trois rubriques :
    - **Clients** (`nd_clients`) : contact (téléphone → appel/SMS/WhatsApp, e-mail), activité, type GP/PRO, hébergement (NORD DIGITAL ou autre), domaine, dates de conception/déploiement, premier paiement, paiement abonnement (mensualité, payé ou pas) ou cash (net ou échelonné, statut, reste à payer), statut global en cours/terminé/vendu, notes ;
    - **Prospects** (`nd_prospects`) : contact, activité, type client, date de conception, idée de conception, type de paiement, liste de tâches, statut en cours/annulé, bouton **Déploiement** → `nd_deploy_prospect()` crée le client (idée et tâches dans les notes) et retire le prospect ;
    - **Idées** (`nd_idees`) : secteur (liste), type de projet, type client visé, type de paiement, note ;
  - **Autres fonctions à la demande** : proposition envoyée dans `feedback` (préfixe « [PRO] ») ou WhatsApp de l'admin 034 29 438 04.
- Membres des projets : table `bp_members` (fait foi), fonction `bp_member(projet)`. Tout membre d'un projet est PRO et a l'accès illimité (`is_partner()` → `my_access_v3`). Secours côté appli : `PROJET_MEMBERS` dans `src/lib/pro.ts`.
- Accueil (PRO seulement) : une seule carte sombre « Business Pro » (prochain rendez-vous, tâches, chiffres des projets), qui remplace les deux anciennes cartes.
- Utilisateurs (admin) : statuts Admin / PRO / Légumes / NORD DIGITAL / Standard (`admin_user_roles()`).
- **Mot de passe oublié** sur l'écran de connexion : code envoyé par e-mail (`resetPasswordForEmail`), puis `verifyOtp(type 'recovery')` et nouveau mot de passe. **Réglage Supabase requis** : Authentication › Email Templates › Reset Password doit contenir `{{ .Token }}`.
- SQL : `supabase/pro.sql` (après `business_pro.sql`).

## Paiements (v3.10.0)
- **Règle NORD DIGITAL des moyens de paiement** (toutes les apps) : Mobile Money (MVola, Orange Money, Airtel Money) = numéro à 10 chiffres commençant par 032/033/034/036/037/038 + référence ; Chèque = nom + numéro du chèque ; Virement = nom + numéro du virement ; Espèces et TPE = rien de plus. Côté appli : `src/lib/paiement.ts` + composant `PaymentFields` ; côté serveur : fonction `paiement_valide()`.
- **Historique des paiements des clients** NORD DIGITAL (table `nd_paiements`) : date, montant, mois payé (abonnement), moyen + détails, note, pièce jointe. Cash : « déjà payé » et statut recalculés par le trigger `nd_paiements_sync`. Abonnement : mois impayés calculés depuis la date de déploiement (sinon 1er paiement / création).
- **Pièces jointes** : bucket privé `pro-pieces` (10 Mo, images et PDF ; photos réduites à ~150 Ko), chemin `<projet>/<client>/<fichier>`, lisibles par les membres du projet seulement. Voir dans l'appli, télécharger (partage dans l'APK).
- Projet Légumes : la même règle s'applique aux achats/ventes (colonnes `mm_numero`, `reference`, `payeur_nom`, `num_doc` ; contrainte `bp_regle_paiement` en `not valid` pour ne pas bloquer les anciennes lignes).
- SQL : `supabase/paiements.sql` (après `pro.sql`).

## Fichiers clés
- `src/App.tsx` : ordre des écrans = chargement → version → connexion → verrou → profil → Go Code → carnet.
- `src/lib/data.tsx` : chargement des données.
- `src/lib/inbox.ts` : messages et pastilles.
- `src/lib/version.ts` : version et mises à jour.
- `src/screens/*` : écrans.
- `src/components/ui.tsx` : icônes par regex, Sheet (texte forcé en `text-ink`).

## Tests
- Captures Playwright avec Supabase simulé (Chromium dans `/opt/pw-browsers`).
- Tests SQL en se faisant passer pour un utilisateur :
  - `set_config('request.jwt.claims', '{"sub":"<uid>","role":"authenticated"}', true)`
  - puis `set local role authenticated`, dans un `begin … rollback`.

## Questions en attente de réponse de Sam-san
- Confirmer le nouveau propriétaire du dépôt et que l'APK 3.0 s'installe (en bas de Compte : « version 3.0 ») → puis « bloque les anciennes ».
- Mode hors ligne (saisie sans internet, synchronisation au retour) : proposé, pas lancé.
- Publication sur le Google Play Store : suggérée.
- Décisions Go Code non confirmées : 30 jours offerts aux comptes existants, un code par personne et non par carnet.

## Mouvements, Journal et Investir (v3.11.0)
- **Grand livre** (`src/lib/ledger.ts`) : opérations, épargne, dettes, transferts et investissements au même format (« jambes » compte/montant). Le solde (accueil, Graphiques, Portefeuille, Journal) = soldes de départ + toutes les jambes (`balanceAt` dans `data.tsx`).
- **Épargne et dettes** : compte obligatoire sur chaque versement/retrait et remboursement (`account_id`). Nouvelle dette : compte + date (`lent_on`) — prêter = sortie, emprunter = entrée. Anciennes dettes (sans `lent_on`) : la création ne bouge pas le solde. Anciens versements/remboursements rattachés au compte du même nom par la migration.
- **Opérations du mois** : affichent aussi épargne, dettes, transferts et investissements ; ligne « Épargne, dettes, investissements » sous Revenus/Dépenses.
- **Journal** (`src/screens/Journal.tsx`) : par mois ou par année, filtres type et compte, soldes de début/fin, entrées/sorties. Voir tout › Suivre et barre latérale.
- **Portefeuille** : bouton « + » sur chaque compte (`src/components/AddMoney.tsx`), provenance obligatoire (autre compte → `account_transfers`, ou « Revenu » → opération de revenu). Historique d'un compte = toutes ses entrées et sorties (`AccountHistory.tsx`).
- **Business Pro › Investir** (`src/screens/Invest.tsx`) : projets `inv_projects` (nom, activité, type vente/partenariat/autre) et mouvements `inv_moves` : capital (sort d'un compte), dépense et revenu (restent dans le projet), versement (vers un compte). En haut du projet : Capital, Dépenses, Revenus, disponible et résultat. Visible pour les membres du carnet, aussi dans le Journal.
- SQL : `supabase/mouvements.sql` (après `paiements.sql`), appliqué le 03/11/2026.

## Déménagement sur le VPS-2 et v3.12.0 (décembre 2026)
- **Base** : Supabase auto-hébergé sur le VPS-2 (`/opt/supabase-budget`, projet `budget`, conteneurs `budget-*`), API publique
  `https://api-budget.go-nord-digital.com` (Caddy : `/rest/v1`, `/auth/v1`, `/storage/v1` seulement ; CORS `https://localhost` et
  `https://nord-digital.github.io`). L'ancien projet supabase.com (`lzvycmzrmxctklurdlsu`) est bloqué (min_version 31200) et gardé intact.
- `.env` (suivi par git, décision de Sam-san) : URL et clé **publique** (anon) du VPS-2. Aucun secret dans le dépôt :
  les secrets du VPS-2 sont dans KeePassXC.
- Sauvegarde chaque nuit à 00:45 (14 nuits, restauration essayée), surveillance à :47, alertes à samsan@ et onja@.
- Kit, plan et journal du déménagement : `~/deploiement-budget-vps2/` (PLAN.md) sur le PC de Sam-san.
- v3.12.0 : signature « By [icône officielle] GO NORD DIGITAL » (`ByNord` / `NordLogo` dans `src/components/ui.tsx`,
  icône `src/assets/go-nord-digital-icone.svg` = fichier d'origine `go-nord-digital-icone-arrondie-bleu.svg`) ; pieds de page
  de Pro, Invest et Travail ; code « mot de passe oublié » à 8 chiffres (réglage Auth du cloud recopié) ; release « by GO NORD DIGITAL ».
- Droits : la pile auto-hébergée donne par défaut ALL à anon / authenticated sur tout objet créé dans public. **Après chaque
  nouvelle table ou fonction, faire les REVOKE voulus** (comme sur le cloud), puis vérifier avec `sql/droits.sql` du kit.
- À faire après le déménagement (décision de Sam-san) : retirer EXECUTE à PUBLIC sur les 3 fonctions SECURITY DEFINER
  `admin_message_mark_sender_read`, `check_account_carnet`, `nd_paiements_sync` (mise à jour séparée).
