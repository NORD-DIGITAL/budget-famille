# Budget.Go.Family — consignes pour Claude

- Lire `PASSATION.md` avant toute modification (stack, versions, règles GO NORD DIGITAL, déménagement VPS-2).
- La base est sur le VPS-2 (`https://api-budget.go-nord-digital.com`), partagé avec Stessie, KAT, L'Écrin et Auto+ : ne jamais toucher
  aux autres piles. Kit et plan : `~/deploiement-budget-vps2/PLAN.md`.
- Chaque push sur `main` publie l'APK et le site (GitHub Actions) : ne pousser `main` qu'avec l'accord de Sam-san.
- Aucun secret dans le dépôt ni dans une conversation : seulement le nom de l'entrée KeePassXC. `.env` ne contient que des valeurs publiques.
- Versions : `APP_LABEL` dans `src/lib/version.ts` + `app_config` (min_version / latest_version) ; message de blocage exact dans `OLD_VERSION_MSG`.
- Signature : composant `ByNord` (« By [icône] GO NORD DIGITAL »), icône officielle jamais redessinée.
- Après une nouvelle table ou fonction : REVOKE des droits par défaut (anon / authenticated), voir PASSATION.md.
