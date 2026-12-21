# Protocole d'étude — S/R, supply/demand et biais de tendance

**Statut :** protocole proposé, à figer avant toute mesure. Aucun résultat n'est présenté ici. Toute modification après lecture des résultats doit recevoir une nouvelle version et être traitée comme une nouvelle hypothèse.

## Question

Sur XAUUSD M1, les niveaux S/R et les zones S/D définis ci-dessous améliorent-ils les réactions de prix et les entrées ? L'effet change-t-il selon le biais M15/H1/H4 ? Rebonds et cassures sont deux hypothèses distinctes.

## Données et disponibilité de l'information

- Instrument : XAUUSD CFD du flux MT5 exporté dans le dépôt. Les conclusions sont propres à ce flux et ne s'étendent pas automatiquement à d'autres courtiers.
- Unité d'exécution et de construction des niveaux : M1. Le contexte de tendance vient des seules bougies M15, H1 et H4 entièrement clôturées.
- Fuseau : utiliser la règle UTC documentée pour le jeu de données, et conserver la provenance de l'export.
- Construire chaque niveau uniquement avec les bougies terminées à l'instant de sa confirmation. Un pivot M1 n'est disponible qu'après la clôture de ses deux bougies suivantes.
- Un événement est la première approche d'un niveau depuis l'extérieur de sa bande. Une zone ne génère pas plusieurs observations au cours d'une même activation.

## Définitions fixes des zones

Les seuils ci-dessous sont une opérationnalisation de recherche, pas des constantes reconnues par la littérature. Ils sont gelés avant la mesure; aucune recherche de seuil « gagnant » ne sera faite sur les mêmes données.

### S/R : bandes autour de pivots M1 confirmés

- Pivot support : le plus bas d'une bougie est strictement inférieur aux plus bas des deux bougies précédentes et inférieur ou égal aux deux bougies suivantes. Pivot résistance : règle symétrique sur les plus hauts.
- Le pivot est connu seulement à la clôture de la deuxième bougie suivante. À cette confirmation, créer une bande centrée sur le prix du pivot et de demi-largeur 0,10 × ATR(14) M1 calculé à la clôture de confirmation.
- La bande est active pendant 1 440 bougies M1 au maximum. Un support est invalidé par une clôture sous son bord inférieur moins 0,10 × ATR(14); une résistance par une clôture au-dessus de son bord supérieur plus 0,10 × ATR(14). L'ATR est connu à la clôture qui invalide.
- Si plusieurs pivots créent des bandes qui se recouvrent, les fusionner seulement à partir du moment où le pivot confirmant le recouvrement devient connu; ne jamais réécrire les zones ou événements antérieurs.

### Supply/demand : base suivie d'un déplacement

- Une base est une séquence contiguë de 1 à 5 bougies M1 dont l'étendue totale (plus haut moins plus bas) est au plus 1,0 × ATR(14) M1 mesuré juste avant la base.
- La base est qualifiée uniquement si la bougie M1 immédiatement suivante clôture au-delà de la base et a une true range d'au moins 1,5 × le même ATR de référence.
- Clôture au-dessus : zone demand; clôture au-dessous : zone supply. La zone reprend le plus bas et le plus haut de la base et n'existe qu'à la clôture de la bougie de déplacement.
- Si plusieurs longueurs de base qualifient, retenir la plus longue. Une zone expire après 1 440 bougies M1. Une demande est invalidée par une clôture sous son bord inférieur moins 0,10 × ATR(14); une offre par une clôture au-dessus de son bord supérieur plus ce tampon.

### Biais de tendance

À l'instant du signal, employer le champ existant trend_sum calculé à partir de M15, H1 et H4 (EMA 20/50 sur M15 et H1, EMA 50/200 sur H4).

- Pour une entrée envisagée dans le sens haussier : aligné si trend_sum ≥ +2, opposé si trend_sum ≤ −2, neutre/mixte si −1 ≤ trend_sum ≤ +1.
- Pour une entrée envisagée dans le sens baissier : aligné si trend_sum ≤ −2, opposé si trend_sum ≥ +2, neutre/mixte sinon.
- Le biais est mesuré au signal; aucune tendance inachevée n'est utilisée. Les champs et leurs limites sont décrits dans [TECHNICAL_LAYER.md](../TECHNICAL_LAYER.md).
- Ces catégories servent d'abord à ventiler les résultats. Aucune catégorie n'est exclue du test de base.

## Hypothèses et mesure en deux étapes

### Étape A — réaction au niveau

Tester séparément S/R et S/D, puis rebond et cassure. Pour rendre l'approche reproductible, le support et la demande sont approchés depuis le dessus; la résistance et l'offre depuis le dessous. Le côté d'arrivée est enregistré.

- **Rebond :** après la première entrée dans la bande depuis le côté attendu, succès si une clôture M1 atteint une distance de 0,50 × ATR(14) vers l'extérieur de la bande, mesurée depuis le bord rencontré, avant une clôture de cassure au-delà du bord opposé avec tampon de 0,10 × ATR. Fenêtre maximale : 30 bougies après le contact.
- **Cassure :** signal si une clôture M1 franchit le bord opposé au côté d'arrivée d'au moins 0,10 × ATR. Succès si, dans les 30 bougies suivantes, une clôture progresse de 0,50 × ATR dans le sens de la cassure avant qu'une clôture ne revienne dans la bande.
- Sinon, classer l'événement comme non résolu à l'échéance. Le calcul se base sur les clôtures M1 pour éviter de supposer l'ordre intrabougie à partir des seuls OHLC.
- Mesures : nombre d'événements, taux de rebond/cassure réussis, non-résolus, excursion favorable et défavorable en ATR, répartis par famille de zone, direction, session, année et catégorie de tendance.

### Étape B — simulation de trades

N'exécuter qu'après avoir examiné l'étape A et figé séparément les variantes de rebond et de cassure. Pour conserver un cadre cohérent avec les règles déjà discutées :

- Entrée à l'ouverture M1 suivant la confirmation; achat à l'ask estimé, vente au bid.
- Stop au-delà du bord opposé de la zone avec marge de 0,10 × ATR(14) connu au signal. Écarter les signaux dont le stop est inférieur à 50 ou supérieur à 450 points MT5.
- Objectif : première zone S/R ou S/D opposée déjà confirmée au moment de l'entrée, uniquement si elle se trouve entre 500 et 3 000 points. Sans cible admissible, pas de trade.
- Une position à la fois par variante. Pas de nouvelle entrée avant la sortie. Si stop et objectif sont touchés dans la même bougie M1, compter le stop en premier. Toute ouverture au-delà du stop est exécutée au prix d'ouverture défavorable.
- Appliquer le filtre de spread déjà employé dans les protocoles du dépôt (spread_ratio ≤ 2) et l'exclusion allant de 30 minutes avant à 5 minutes après une annonce majeure. Le swap, la commission et le slippage non observables dans l'historique seront explicitement signalés; fournir une sensibilité aux coûts additionnels plutôt que de présenter le spread seul comme un coût complet.

Mesurer le nombre de trades, taux gagnant, R net moyen et total, profit factor, drawdown maximal, pire série de pertes et résultats annuels. Rapporter chaque variante globalement puis dans les trois catégories de tendance. Comparer le résultat sans restriction à l'alignement seul, en affichant toujours combien de trades le filtre enlève.

## Contrôle contre le surajustement

- Étape A est descriptive et ne sélectionne aucun seuil. Aucun ajustement des seuils ci-dessus après lecture des résultats.
- Étape B suit les critères d'évidence déjà employés par les protocoles H4-H6 et H8-H10 : au moins 100 trades, borne basse de l'IC à 95 % du R net moyen au-dessus de zéro, et résultats positifs dans les deux moitiés de la période de développement avec au moins 30 trades par moitié.
- Rééchantillonner par journées de trading (2 000 tirages, graine fixe) afin de tenir compte des grappes d'événements intrajournalières.
- Les années utilisées dans les analyses antérieures ne sont pas un test hors échantillon vierge. Avant d'annoncer une validation indépendante, vérifier le registre et les rapports déjà produits; à défaut d'une période historique réellement tenue à l'écart, toute conclusion restera exploratoire et un futur jeu de données sera nécessaire.
- Une amélioration du résultat net avec beaucoup moins de trades sera présentée comme un compromis fréquence/rendement, pas comme une amélioration universelle. Le biais de tendance ne devient filtre que si le gain survit à la validation et ne repose pas sur une simple raréfaction des signaux.

## Limites

- Les données disponibles sont des chandelles M1 et un spread observé/proxy, pas un carnet d'ordres ni des ticks complets. La séquence exacte des transactions intrabougie est inconnue.
- Les règles de zone sont des choix reproductibles à confronter aux données. Elles ne démontrent ni présence d'ordres institutionnels, ni causalité.
- La simulation sur OHLC n'est pas une validation d'exécution réelle. Une variante retenue devra être confirmée dans le testeur MT5 avec des données de ticks et les coûts exacts du compte.
