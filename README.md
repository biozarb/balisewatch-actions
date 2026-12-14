# BaliseWatch, lanceur des GitHub Actions

Ce dépôt public ne contient que des workflows. Chacun récupère le code du dépôt privé
`biozarb/Backend` (clé de déploiement en lecture seule), puis lance une ingestion :
cartes de vent, thermiques, fronts de rafales, isobares, ensemble et colonnes AGRUME.
Les fichiers produits sont déposés sur Cloudflare R2.

Le dépôt est public pour que les minutes d'Actions soient gratuites. Le code reste privé.

## Réglages (Settings du dépôt)

Secrets : `BACKEND_DEPLOY_KEY`, `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`,
`SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `HEALTHCHECK_AGRUME_URL`.

Variables : `INGESTION_CARTES`, `INGESTION_ENSEMBLE`, `INGESTION_AGRUME` (à `1` pour allumer
les horaires), `R2_BUCKET_*` et `STORAGE_BACKEND_*` (mêmes valeurs que l'ancien dépôt).

Chaque workflow peut se lancer à la main (onglet Actions, Run workflow), en essai à blanc par défaut.

Les journaux sont publics : ne jamais y afficher de secret.
