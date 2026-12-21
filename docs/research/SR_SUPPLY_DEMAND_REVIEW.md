# Revue des niveaux support/résistance et supply/demand

**Objet :** établir ce que les sources permettent de dire avant de tester des niveaux sur XAUUSD M1. Cette revue ne valide aucune entrée ni rentabilité.

## 1. Concepts à distinguer

- **Support/résistance (S/R)** : un niveau ou une bande de prix où l'on étudie une réaction du marché. On peut rechercher un rebond après contact, ou une accélération après franchissement.
- **Supply/demand (S/D)** : dans l'usage graphique courant, une zone est souvent dessinée autour d'une base de prix suivie d'un déplacement marqué. Cette définition varie selon les praticiens. Pour un test, elle doit devenir une règle mécanique et reproductible.
- Une bougie OHLC montre les prix observés, mais pas les ordres en attente, l'identité des intervenants ou le carnet complet. Une zone dessinée à partir des prix ne prouve donc pas qu'il s'agit d'une « zone institutionnelle » ni qu'il reste des ordres à exécuter.

S/R et S/D peuvent se chevaucher, mais ne doivent pas être mélangés dans les résultats : le protocole les définit et les évalue séparément.

## 2. Ce que montrent les travaux

### Support/résistance

Carol Osler a évalué des niveaux publiés par six sociétés actives sur le marché des changes à partir de données intraday. Les niveaux prédisaient des interruptions de tendance, avec des performances différentes selon la paire et le fournisseur. Ce résultat porte sur des prévisions FX publiées, pas sur des zones automatiques dessinées sur XAUUSD CFD. [Osler, 2000, Federal Reserve Bank of New York](https://www.newyorkfed.org/research/epr/00v06n2/0007osle.html)

Dans un autre travail, Osler décrit le regroupement des take-profit et stop-loss autour de nombres ronds dans les ordres d'une grande banque de change. Le mécanisme peut contribuer à des retournements près de certains niveaux et à une accélération après leur franchissement. Il ne démontre pas qu'un rectangle construit à partir de chandelles révèle ces ordres. [Osler, Staff Report 125, 2001](https://www.newyorkfed.org/research/staff_reports/sr125)

Chung et Bellotti proposent une méthode heuristique de détection de niveaux sur des séries intraday et rapportent que les rebonds précédents sont associés à une probabilité de rebond future plus élevée, qui diminue avec le temps. Leur travail est un préprint arXiv et ne constitue pas un test de stratégie XAUUSD après les coûts du CFD. [Chung & Bellotti, 2021](https://arxiv.org/abs/2101.07410)

Tengelin et Sopasakis étudient une détection par clustering à partir de ticks EUR/USD. Les données, l'instrument et la méthode diffèrent des bougies M1 XAUUSD disponibles ici. [Tengelin & Sopasakis, 2020](https://www.aimspress.com/article/10.3934/NAR.2020021/fulltext.html)

### Supply/demand

Ces travaux apportent des éléments sur des niveaux S/R, mais ne suffisent pas à établir l'efficacité des zones S/D définies comme « base + impulsion ». Cette forme de zone sera traitée ici comme une hypothèse opérationnelle à tester, pas comme un fait établi ni comme une preuve d'ordres institutionnels.

## 3. Conséquences pour le bot

1. Mesurer séparément la réaction aux niveaux et la rentabilité d'une règle de trading : une zone peut prédire une réaction sans produire un profit net après spread, slippage et autres coûts.
2. Distinguer quatre familles : rebond S/R, cassure S/R, rebond S/D, cassure S/D.
3. Évaluer le biais de tendance sans le transformer d'avance en filtre. Les effets seront d'abord mesurés sans restriction directionnelle, puis ventilés selon une tendance alignée, opposée ou neutre.
4. Employer les mesures de tendance déjà documentées : les tendances M15, H1 et H4, leurs forces et la somme trend_sum dans [TECHNICAL_LAYER.md](../TECHNICAL_LAYER.md).
5. Les conclusions ne vaudront que pour le flux XAUUSD et le modèle de coûts utilisés. Les niveaux FX observés dans la littérature ne garantissent pas le même résultat sur l'or.

## Références principales

- Osler, C. (2000). “Support for Resistance: Technical Analysis and Intraday Exchange Rates.” *Economic Policy Review*, Federal Reserve Bank of New York, 6(2). [Article](https://www.newyorkfed.org/research/epr/00v06n2/0007osle.html)
- Osler, C. (2001). “Currency Orders and Exchange-Rate Dynamics: Explaining the Success of Technical Analysis.” Federal Reserve Bank of New York Staff Report 125. [Rapport](https://www.newyorkfed.org/research/staff_reports/sr125)
- Chung, K. & Bellotti, A. (2021). “Evidence and Behaviour of Support and Resistance Levels in Financial Time Series.” [arXiv:2101.07410](https://arxiv.org/abs/2101.07410)
- Tengelin, K. & Sopasakis, A. (2020). “Tick based clustering methodologies establishing support and resistance levels in the currency exchange market.” *National Accounting Review*, 2(4), 354–366. [Article](https://www.aimspress.com/article/10.3934/NAR.2020021/fulltext.html)
