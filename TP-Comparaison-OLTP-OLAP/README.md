# TP — Comparaison d'une base OLTP et d'une base OLAP

## 1. Objectif du TP

L'objectif de ce travail pratique est de comparer les performances de PostgreSQL, un moteur de base de données relationnelle adapté aux traitements transactionnels (OLTP), et de ClickHouse, un moteur de base de données orienté colonnes adapté aux traitements analytiques (OLAP).

Cette comparaison repose sur un jeu de données cible de 50 millions de ventes.

## 2. Environnement technique

Le TP est réalisé sur le VPS de l'établissement à l'aide de Docker et Docker Compose. Les fichiers sources sont édités localement avec Visual Studio Code.

### Caractéristiques de l'environnement

| Ressource | Caractéristique |
|---|---|
| Mémoire vive totale | 31 Gio |
| Mémoire disponible | 21 Gio |
| Processeurs logiques | 8 |
| Capacité du disque | 394 Go |
| Espace disque disponible | 32 Go |
| Occupation du disque | 92 % |
| Version Docker | 29.6.1 |
| Version Docker Compose | v5.1.0 |

### Contraintes techniques

Le VPS étant partagé et présentant un taux d'occupation du disque de 92 %, une stratégie de montée en charge progressive est retenue afin de limiter les risques de saturation des ressources.

Les premiers tests seront réalisés sur un volume de 10 000 lignes avant d'augmenter progressivement la quantité de données, sous réserve des ressources disponibles et des autorisations de l'établissement.

Les conteneurs existants du projet UrbanHub seront conservés sans modification.