# Crypto Compass

**Comparateur de cryptos pédagogique, en français, pour débutants.**
Des indicateurs lisibles, des couleurs qui disent l'essentiel, et chaque crypto comparée à Bitcoin. Aucun conseil en investissement.

> Statut : MVP fonctionnel, en phase de test. Application Streamlit, données publiques, sans clé API.

## En trois lignes

- Compare une quarantaine de cryptos et d'actions liées à la crypto sur un même écran, filtrables par crypto et par catégorie.
- Met en avant un indicateur central : la **performance face à BTC** à 30, 90 et 180 jours.
- Explique chaque indicateur et chaque catégorie en français simple, avec des sources officielles.

<!-- Ajouter 3 captures : docs/images/vue-marche.png, fiche.png, categories.png -->
![Vue marché](docs/images/vue-marche.png)

## Pourquoi ce projet

Les outils d'analyse crypto sont le plus souvent en anglais, denses, et pensés pour des traders. Un débutant y trouve des dizaines de courbes sans savoir lesquelles regarder ni comment les lire.

Crypto Compass part du besoin inverse : **voir clair sans devenir expert**. Peu d'indicateurs, une lecture en une phrase, un code couleur constant, et une règle simple : l'outil décrit le marché, il ne dit jamais quoi acheter.

## Fonctionnalités

| Écran | Ce qu'il apporte |
|---|---|
| **Vue marché** | Cours, variations 1/7/30 jours, performance face à BTC, RSI, tendance et « lecture du jour » pour toute la sélection. Indice Fear & Greed et dominance de BTC. |
| **Comparateur et fiche** | Courbes comparées en base 100, puis fiche détaillée : moyennes mobiles, Bollinger, volume, RSI, MACD, ratio prix / BTC, structure de marché (sommets et creux, théorie de Dow). |
| **Performance vs BTC** | Classement sur 30/90/180 jours, nombre d'horizons où la crypto bat BTC, score sur 100, médiane de la sélection, filtre de liquidité. |
| **Calculateur de position** | Gain, mise correspondante et valeur restante lors d'une vente partielle. Calcul indicatif, hors fiscalité. |
| **Apprendre** | Une fiche par indicateur : à quoi il sert, comment il se calcule, comment le lire, ses limites. |
| **Comprendre les catégories** | Dix familles de l'univers crypto (monnaie, blockchains, DeFi, stablecoins, memecoins, IA…) expliquées simplement, avec les cryptos suivies et des sources. |
| **Sources des données** | Origine et statut de chaque donnée, pour savoir ce qui est réel et ce qui est simulé. |

Détails supplémentaires : zones d'achat et de vente tracées à la main, droites à main levée, export CSV.

## Choix de conception

- **Une source unique pour le catalogue.** Un fichier `cryptos.csv` (symbole, nom, écosystème, catégorie, commentaire) pilote les filtres, les tableaux et l'écran des catégories. Fichier absent ou mal formé : message clair et liste de secours, jamais de plantage.
- **Un code couleur unique.** Vert favorable, orange neutre, rouge défavorable, défini à un seul endroit (`colors.py`) et appliqué partout.
- **Un mode démo explicite.** Si les données ne sont pas joignables, des données simulées prennent le relais sous un bandeau rouge « MODE DÉMO ».
- **Un cache local.** Base SQLite : premier lancement complet, puis seules les nouvelles bougies sont demandées.
- **Une pédagogie sourcée.** Les textes sur les catégories citent la documentation des projets, les autorités de régulation (AMF, ESMA, SEC) ou, à défaut, une référence marquée comme telle.

## Stack technique

Python, Streamlit, Plotly, pandas, NumPy, SQLite, pytest.

| Donnée | Source |
|---|---|
| Prix et bougies journalières | API publique Kraken (crypto et xStocks), Hyperliquid pour certains actifs |
| Fiches projet (TVL, revenus) | DefiLlama |
| Indice Fear & Greed | Alternative.me |
| Dominance de BTC | CoinGecko (endpoint public) |

## Organisation du code

- `app.py` : écrans et navigation
- `data.py`, `store.py`, `fundamentals.py` : chargement, cache SQLite, fiches projet
- `indicators.py`, `signals.py`, `pivots.py` : calculs et lectures
- `assets.py`, `cryptos.csv`, `categories_info.py` : catalogue et contenu pédagogique
- `colors.py`, `charts.py`, `learn.py` : couleurs, graphiques, fiches d'apprentissage
- `tests/` : tests unitaires et tests de chaque écran

Environ 4 000 lignes de Python et 170 tests automatisés (formules, chargeur de catalogue, données simulées, écrans).

## Lancer le projet

```bash
python -m venv .venv
# Windows : .venv\Scripts\activate    macOS / Linux : source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Le navigateur s'ouvre sur http://localhost:8501. Tests : `python -m pytest`.

## Limites et prochaines étapes

Ce projet est un MVP, et ses limites sont assumées :

- **Seuils provisoires.** Les seuils des signaux (RSI, écart aux moyennes, score) sont des hypothèses pédagogiques. Ils ne sont pas validés par un backtest, prévu plus tard.
- **Couverture de données incomplète.** Certains actifs (petites capitalisations, ETF) n'ont pas de source de prix fiable et apparaissent « indisponibles ».
- **APIs publiques.** Sans clé, elles peuvent changer ou limiter le débit.
- **Ajout d'une crypto.** Il passe par l'édition du CSV, ce qui limite l'usage par un tiers.
- **Pas encore testé auprès de vrais débutants.**

Pistes : bouton « ajouter au catalogue », calibrage par backtest, sources de prix supplémentaires, version en anglais.

## Avertissement

Crypto Compass est un outil pédagogique. Il ne constitue ni un conseil en investissement, ni une recommandation d'achat ou de vente. Les cryptoactifs sont très volatils et vous pouvez perdre tout ou partie du capital investi. Le règlement européen MiCA encadre une partie de ce marché, sans supprimer ses risques.

## Auteur

Aurélien Prat, fondateur d'APBI : consultant BI freelance (Power BI, Microsoft Fabric, SQL, Python).
Site APBI : [(https://aurelien-data.github.io/)] · LinkedIn : [(https://linkedin.com/in/aurelien-prat)]

## Licence

Tous droits réservés © Aurélien Prat / APBI. Le code est visible à titre de démonstration ; toute réutilisation ou redistribution nécessite une autorisation écrite.
