# Crypto Compass : guide fonctionnel (écrans, zones, sources)

Dashboard Streamlit pour comparer les cryptos et apprendre à lire les indicateurs, sans conseil en investissement.
Données publiques Kraken (bougies journalières en EUR ou USD au choix, EUR par défaut, environ 2 ans). Aucune clé API.

## Écrans

- **Vue marché** : BTC et ETH, Fear & Greed, dominance BTC, cours de toutes les cryptos du catalogue (choix par catégorie et/ou crypto par crypto, performance face à BTC à 30/90/180 jours), lecture du jour, lecture DCA.
- **Comparateur et fiche** : sélection d'une ou plusieurs cryptos, courbes sur un même graphique (base 100, échelle log, période, bougies jour ou semaine), fiche avec MM20/50/200, Bollinger, volume, RSI, MACD au choix, ratio prix / BTC, lecture en français simple.
- **Performance vs BTC** : classement de toutes les cryptos filtrées sur 30/90/180 jours face à BTC, colonne « Bat BTC », score sur 100, médiane de la sélection, filtre de liquidité.
- **Apprendre** : une fiche par indicateur.
- **Comprendre les catégories** : dix familles expliquées simplement (monnaie, blockchains, DeFi, stablecoins, memecoins…), avec les cryptos du catalogue et des sources officielles.

## À savoir

- Un bandeau rouge « MODE DÉMO » apparaît si Kraken ne répond pas : les données sont alors simulées, ne pas décider dessus.
- Les actions liées à la crypto (HOOD, COIN, CRCL, GLXY) et les petites capitalisations absentes de Kraken sont listées comme « indisponibles » dans la barre latérale.
- Kraken fournit environ 720 bougies : la MM200 journalière est calculable, la MM200 hebdomadaire non.
- Les seuils (RSI 70/30, écarts à la MM200, score) sont provisoires et seront calibrés par backtest.
- Lecture mécanique à but pédagogique, pas un conseil financier.


## Zones ZAP / ZVP (tracées à la main)

- Dans la fiche d'une crypto, active « Tracer une zone ZAP / ZVP » puis trace une boîte sur le graphique des prix.
- **ZVP** (zone de vente pertinente) : du haut du corps de bougie le plus haut jusqu'au bout de la mèche la plus haute.
  **ZAP** (zone d'achat pertinente) : du bas du corps le plus bas jusqu'au bout de la mèche la plus basse. Puis étire vers la droite.
- L'outil ne détecte rien tout seul : un formulaire pré-rempli par ta boîte te laisse corriger les bornes avant d'enregistrer.
- Les deux types sont en vert (ZAP trait plein, ZVP pointillés). Les zones ne sont jamais supprimées, seulement archivées.
- Stockage : les zones sont conservées localement dans une base séparée du cache de marché (vider le cache ne les efface pas). Export CSV disponible dans la fiche. Les zones sont enregistrées par crypto et par devise (EUR / USD).

## Droites à main levée

- Case « Tracer des droites à la main » dans la fiche : clique et glisse sur le graphique pour tracer une droite
  (violette). Les boutons de dessin et la gomme sont aussi dans la barre d'outils du graphique.
- Rien n'est enregistré : les droites disparaissent quand la page se rafraîchit (changement de filtre, d'écran, de période).

## Sources de prix

- **Kraken** (crypto classiques) ; **Kraken xStocks** (actions tokenisées : COIN, CRCL, HOOD... paires « COINx/USD » demandées
  avec `aclass_base=tokenized_asset`) ; **Hyperliquid** pour les actifs qui ne sont pas sur Kraken.
- Les xStocks et Hyperliquid cotent en USD : en mode EUR, les prix sont convertis au cours EUR/USD du jour (Kraken).
  Le volume reste en unités de l'actif.
- Un actif est essayé dans cet ordre : crypto Kraken, xStock Kraken, Hyperliquid. Sinon il reste « indisponible ».

## Calculateur de position

- Écran « Calculateur de position » (dédié à la crypto, repris du calculateur de vente partielle, champs vides au démarrage) : montant investi, prix d'achat, prix de vente,
  frais, puis la part vendue en % ou le montant à encaisser. Il donne le gain, le % de gain, la mise correspondante,
  les quantités et la valeur restante. Calcul indicatif, hors fiscalité.
- Il repart de zéro à chaque ouverture de l'écran. Si on choisit un actif de l'application (crypto ou action tokenisée du portefeuille), le prix de vente suit son
  dernier cours (et sa devise) ; une case permet de saisir un prix différent pour simuler une vente. Logique de calcul
  

## Liste des cryptos, catégories et notes
La liste des cryptos suivies vient uniquement d'un fichier CSV unique. Seule la colonne Symbole est
obligatoire ; Nom, Écosystème, Catégorie et Commentaire peuvent rester vides (affichés « n/d » ou « Non classé »).
Il n'y a plus de notion de Core ou de Satellite : l'outil est un comparateur de cryptos. Le choix des cryptos affichées se fait par catégorie, crypto par crypto, ou les deux (les choix s'additionnent ; tout vide = toutes). Il s'applique à la Vue marché, à la lecture DCA et à la page « Performance vs BTC ». Les cryptos ajoutées à la main
depuis la barre latérale apparaissent avec la catégorie « Non classé ». Des notes complémentaires par actif sont affichées dans la fiche projet.
