# Fiche projet — Owen Dias, Romain Bories, Lucas Magalhaes

Dépôt : https://github.com/luacsoulet/tiktok-shop-pred

## 1. Objectif métier

**Proposition :** prédire, avant publication, si une vidéo TikTok Shop va devenir virale,
pour concentrer le budget de promotion et l’accompagnement des créateurs sur les
vidéos les plus prometteuses.

## 2. Jeu de données

- **Source** : Kaggle, [TikTok Shop Viral Sales and CAC Attribution](https://www.kaggle.com/datasets/datascikhan/tiktok-shop-viral-sales-and-cac-attribution)
  (`datascikhan/tiktok-shop-viral-sales-and-cac-attribution`), fichier
  `tiktok_shop_viral_video_sales_attribution_cac.csv`
- **Nature** : données **synthétiques** (colonne `data_type` = `synthetic`), une ligne par
  vidéo promotionnelle, du 1er janvier au 31 décembre 2025
- **Volume** : 100 000 lignes, 402 colonnes, 213 Mo
- **Contenu** : profil du créateur, produit, marché, campagne, vidéo et hook (accroche des
  premières secondes), performances (vues, engagement, rétention), trafic, parcours
  d’achat, attribution des revenus, coût d’acquisition client (CAC), retours et coûts
- **Cible (proposition)** : `viral_flag`, en classification binaire. 12,7 % de vidéos
  virales ; le détail est dans `viral_tier` (Emerging, Trending, Viral, Mega Viral).
- **Particularités** :
  - les ventes sont quasi absentes : 2 achats sur 100 000 lignes, donc revenus, profits et
    ROAS valent 0 partout sauf 2 fois. Prédire les ventes est impossible ;
  - fuite de données (leakage) : environ 250 colonnes ne sont connues qu’après la
    publication (vues, engagement, trafic, revenus, CAC, ROI…). Elles doivent être
    exclues des variables d’entrée ;
  - colonnes en double ou dérivées : `cac` = `customer_acquisition_cost`,
    `video_views.1` = `video_views`, `campaign_budget.1`, `predicted_ltv` (corrélée à 0,99
    avec la LTV réelle) ;
  - colonnes inutiles : identifiants uniques, colonnes constantes (`year`,
    `viral_hour_flag`, `video_aspect_ratio`…) ;
  - `creator_id` est incohérent : un même identifiant change de niveau, de catégorie et
    d’abonnés d’une ligne à l’autre. Chaque ligne est donc traitée comme un profil
    indépendant ;
  - valeurs manquantes : 70 % pour `transaction_id` et `affiliate_id`, 65 % pour les
    codes promo, 93 % pour `anomaly_type` ;
  - `data_quality_flag` vaut 0 pour 2 % des lignes.
- **Versionné avec DVC** : prévu (le fichier dépasse la limite de 100 Mo de GitHub), hash à
  compléter après `dvc add`

## 3. Métrique cible

- **Métrique principale (proposition)** : PR-AUC (précision moyenne), car la classe
  « virale » ne représente que 12,7 % des vidéos. La ROC AUC est suivie en complément.
- **Seuil d’acceptation (proposition)** : PR-AUC ≥ 0,85 et ROC AUC ≥ 0,90.
  - Le modèle de référence, un gradient boosting sur 105 variables connues avant
    publication, obtient PR-AUC 0,90 et ROC AUC 0,956.
  - Il reste à 0,949 de ROC AUC sur des créateurs jamais vus, et à 0,953 en entraînant
    sur janvier-septembre puis en testant sur octobre-décembre.
- **Justification** : l’accuracy serait trompeuse, car prédire « non virale » partout
  donne déjà 87 %. Le métier agit sur le haut du classement : la précision des vidéos
  retenues compte plus que le taux global.

## 4. Stratégie de déploiement envisagée

- **Proposition** : shadow, puis canary.
  - Shadow : la nouvelle version prédit en parallèle sans être utilisée, et l’on compare
    ses prédictions à la viralité réellement observée.
  - Canary : la nouvelle version reçoit ensuite environ 10 % des requêtes.
- **Justification** :
  - la vérité terrain arrive vite, car une vidéo est jugée virale en quelques jours ;
  - une erreur coûte du budget promotionnel, sans danger pour les clients ;
  - la version en shadow ne prend aucune décision, donc ne fait courir aucun risque.
- **Rollback** : remettre l’alias `@champion` du registre MLflow sur la version
  précédente. Le service charge le modèle par cet alias et revient en arrière sans
  redéploiement.

## 5. Répartition dans le groupe

Membres : Owen Dias, Romain Bories, Lucas Magalhaes.

| Brique                                             | Responsable | Point de contact |
| -------------------------------------------------- | ----------- | ---------------- |
| Données et DVC                                     | à définir   | à définir        |
| Entraînement, MLflow et registre                   | à définir   | à définir        |
| Service FastAPI, Docker et déploiement             | à définir   | à définir        |
| Drift, monitoring (Prometheus, Grafana) et alertes | à définir   | à définir        |

## 6. Risques identifiés

| Risque                                                                                     | Mitigation prévue                                                                                                                |
| ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Fuite de données par une colonne connue après publication                                  | Liste explicite des variables autorisées dans la configuration, et test qui échoue si une colonne interdite entre dans le modèle |
| Données synthétiques sans dérive réelle (taux de viralité stable de 12 à 13 % chaque mois) | Simuler la dérive pour le monitoring (part de créateurs Mega, scores de hook, prix), avec des scénarios documentés               |
| Fichier de 213 Mo, trop lourd pour Git                                                     | DVC avec un remote partagé par les trois membres, et téléchargement Kaggle documenté en secours                                  |
| Pipeline qui ne marche que sur une machine                                                 | Environnement figé (`requirements.txt`, Docker) et test de reproduction sur la machine d’un autre membre                         |
