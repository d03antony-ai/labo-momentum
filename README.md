# labo-momentum
Réplications de papiers sur le momentum
## Contenu

### Momentum
[01_momentum_replication](01_momentum_replication.ipynb)
Test d'une stratégie momentum 12 mois.

### Contrôle optimal stochastique LQ
[notebook/riccati_lq_montecarlo.ipynb](notebook/riccati_lq_montecarlo.ipynb)
Résolution par l'équation de Riccati, vérifiée par Monte-Carlo.
Coût optimal 0.678 ± 0.014 contre 0.681 en théorie, et 1.213 sans contrôle.
### Journal 19/11/2026 - Alpaca
-  Testé : lire l'historique des ordres et annuler un ordre en attente. Erreurs              de frappe (ALL, filtre, cancel_orders).
- Vu : Run all a relancé un achat SPY par accident. Gain de 0,06 $ = 730 − 729,94.
- Pas compris : à quoi sert concrètement de lire l'historique des ordres.
- Fait : interrupteur TRADING_ACTIF, Run all ne passe plus d'ordre.   
### Deep Momentum Network v2 · [deep_momentum_alpaca_v2.ipynb](deep_momentum_alpaca_v2.ipynb)

Réplication de l'article **Lim, Zohren & Roberts (2019)**, *Enhancing Time Series Momentum Strategies Using Deep Neural Networks*, sur 16 ETF multi-actifs avec les données Alpaca.

**Méthode**
- Données journalières ajustées de janvier 2016 à novembre 2026 (16 ETF : actions, obligations, matières premières, devises)
- Variables : rendements normalisés (1 j à 12 mois) et indicateurs MACD de Baz (équations 4 à 6)
- Modèle : LSTM à sorties directes (position dans [-1, 1]) entraîné en maximisant le ratio de Sharpe (équation 16)
- Entraînement 2016-2022, test hors échantillon 2023-2026, volatilité cible 15 %, coûts de 2 pb

**Résultats hors échantillon (2023-2026)**

| Stratégie | Rendement an. | Volatilité | Sharpe | Perte max |
|---|---|---|---|---|
| Buy & hold | 9,5 % | 7,7 % | 1,23 | -7,5 % |
| Deep Momentum LSTM | 2,1 % | 3,6 % | 0,58 | -4,5 % |
| Moskowitz 2012 | 3,4 % | 6,2 % | 0,54 | -7,3 % |
| Baz MACD 2015 | 1,3 % | 3,9 % | 0,33 | -5,4 % |

**Analyse**
- Sur cette période haussière, aucune stratégie de momentum ne bat le buy & hold.
- Le LSTM montre un surapprentissage net : le Sharpe d'entraînement monte (0,3 → 0,6) pendant que le Sharpe de validation chute (+0,55 → -0,75). La validation (2021-2022, choc d'inflation) correspond à un régime absent de l'entraînement.
- Le résultat du LSTM n'est donc pas significatif. Seule sa perte maximale plus faible est un point positif.

**Prochaines étapes**
- Réduire la taille du réseau et augmenter la régularisation
- Validation walk-forward sur plusieurs fenêtres
- Test sur plusieurs graines aléatoires pour mesurer la stabilité
### 30/11/2026 · deep_momentum_alpaca_v2

**Testé**
- Erreur 401 Authorization Required au chargement des prix.
- Cause trouvée dans prix_alpaca, la fonction cle cherchait ALPACA_API_KEY au lieu de mes secrets Colab.
- Correction avec cle("APCA_API_KEY_ID") et cle("APCA_API_SECRET_KEY"), puis Restart session.
- Mêmes noms corrigés dans la cellule des ordres, test en DRY_RUN OK.

**Observé**
- Flux SIP accepté, 2742 jours de prix pour 16 ETF, du 04/01/2016 au 27/11/2026.
- Capital fictif 50 000 $, 9 ordres simulés, rien envoyé à Alpaca.

**Pas encore compris**
- Pourqoui deux lancements identiques donnent des résultats si différents

**Prochaine étape**
- Réduire le surapprentissage, n_caches 16 → 8 et dropout 0.3 → 0.5, puis comparer les graphiques d'apprentissage.

**Étape 2, réduction du surapprentissage**
- Avant (n_caches 16, dropout 0.3) : Sharpe test 0,79.
- Après (n_caches 8, dropout 0.5) : Sharpe test -0,40, rendement -1,2 %.
- La validation reste négative dans les deux cas, l'écart train/validation ne baisse presque pas.
- Deux lancements avec le même réglage donnent des courbes très différentes, le modèle est instable.
- Conclusion : un seul essai ne prouve rien, il faut tester plusieurs graines.

### 01/12/2026   . reseau _sinus_learning_rate.

**Testé**
- Réseau à une couche cachée codé à la main, appris sur un sinus , graine fixée (seed 0).
- lr 0.5, 0.05 et 0.001 sur 5000 tours, puis 0.001 sur 50000 tours.

**Observé**
- lr 0.5 : diverge, erreur nan, overflow.
- lr 0.05 : erreur 0.0032, bon réglage.
- lr 0.001 : erreur 0.0341 en 5000 tours, 0.0059 en 50000 tours.
- Même graine, mêmes chiffres à chaque relance.

 **Compris**
 - Trop grand, ça diverge.Trop petit, ça coûte du temps.
 - La graine fixe le hasard du départ. C'est ce qui manquait dans mon "pas    encore compris" du 30/11.

 ### 03/12/2026 · deep_momentum_alpaca_v2, relance

**Testé**
- v2 relancée avec 16 caches, dropout 0.3, seed 42.

**Observé**
- Sharpe LSTM 0.59 (0.58 le 23/11), buy & hold 1.28, Moskowitz 0.64.
- Perte max LSTM -4.9 %, la plus faible des stratégies.
- Validation qui chute dès l'époque 1, train qui monte.

**Compris**
- Même graine, même résultat, le notebook est reproductible.
- Surapprentissage net, le modèle apprend le bruit du passé.
- À faire, tester 8 caches et dropout 0.5 avec plusieurs graines.

###  15/12/2026 . garch_spy

**Testé** : GARCH(1,1) codé à la main (log-vraisemblance  + Nelder-Mead) sur le SPY,
comparé à la librairie arch, sur 11 mois, 23 mois et 2015-2026 (2994 jours).

**Observé** : persistance alpha+beta 0,897 puis 0,948 puis 0,966, demi-vie 6 puis 13
puis 20 jours. Sur 2015-2026, omega 0,0415, alpha 0,173, beta 0,793, vol long
terme 17,6 % (vol réelle 17,66 %). Écart  avec arch inférieur à 3 %
Kurtosis des rendements 14,18 (Krach Covid 2020, choc avril 2025) .

**Compris** : un GARCH a besoin de beaucoup d'années pour estimer la persistance.
Dans Colab, toujours faire Run all après un changement, sinon des cellules gardent les anciennes données.

**Idée suivante** :GJR-GARCH pour l'effet de levier (alpha élevé, beta bas).


 ### 16/12/2026 · v2, modèle réduit
- **Testé** n_caches=8, dropout=0.5, seed 42
- **Observé** Sharpe LSTM 0,26 (contre 0,59 le 03/12), buy & hold 1,23, Moskowitz 0,55. Validation qui chute dès l'époque 0
- **Compris** Réduire le modèle ne règle pas le surapprentissage. Le problème vient plutôt du peu de données (864 séquences) 
- **Idée suivante** tester plusieurs graines (1 à 5) avec les deux réglages et comparer la moyenne des Sharpe
  
### 17/12/2026 · v2, plusieurs graines
- **Testé** (16, 0.3) et (8, 0.5), graines 1 à 5, EarlyStopping patience 10
- **Observé** 16/0.3 Sharpe moyen 0,66 (std 0,26). 8/0.5 Sharpe moyen 0,34 (std 0,46), de -0,22 à 0,93
- **Compris** une seule graine ne suffit pas pour comparer. 16/0.3 meilleur et plus stable. Toujours sous le buy & hold (1,23)
- **Idée suivante** walk-forward sur plusieurs fenêtres avec 16/0.3

### 18/12/2026 · v2, walk-forward
- **Testé** walk-forward 2020-2026, modèle 16/0.3 réentraîné chaque année sur tout le passé, 3 graines par année
- **Observé** Sharpe moyen LSTM 0,13, contre buy & hold 0,69, Moskowitz 0,58, Baz MACD 0,52. En 2022, Moskowitz 0,76 et Baz 1,15, mais LSTM -0,93 et buy & hold -1,30
- **Compris** le LSTM ne bat pas les règles simples et ne protège pas en 2022, il n'a pas appris le momentum. Trop peu de données (16 ETF) pour un réseau de neurones. Les écarts viennent surtout de la période, pas des graines
- **Idée suivante** clore la v2, passer à la v3 Slow Momentum

### 28/12/2026 · slow_momentum_v3
- **Testé** : détecteur de rupture (processus gaussien, 63 jours) sur SPY, un point par semaine.
- **Observé** : 540 points, moyenne 0,62. Passe de 0,50 à 1,00 entre le 19 et le 26/02/2020. Même moyenne (0,62) sur des données au hasard.
- **Compris** : le détecteur voit le Covid, mais il sonne aussi pour rien. Je ne peux pas encore lui faire confiance tout seul
- **Idée suivante** : calculer le signal sur les 16 ETF, l'ajouter au LSTM et essayer d'autres codes

### 29/12/2026 · slow_momentum_v3, walk-forward
- **Testé** sévérité et position de la rupture sur 16 ETF, ajoutées au LSTM (10 variables). Walk-forward 2020-2026, 16/0.3, 3 graines
- **Observé** Sharpe moyen LSTM environ 0,15, contre 0,13 en v2, Moskowitz 0,58 et buy & hold 0,69. 2022 à -1,16, 2025 à 1,55. Validation qui chute dès les premières époques
- **Compris** ajouter deux signaux n'ajoute pas de données. Avec 864 séquences, le LSTM apprend le passé par coeur et se trompe sur les années nouvelles
- **Pas encore compris** le détail des formules du processus gaussien (matern, nlml)
- **Idée suivante** clore la v3

### 31/12/2026, Mini GPT, étape 1, préparation des données

**Testé** : notebook mini_gpt.ipynb, texte de Shakespeare (1 115 394 lettres, 65 différentes). Lettres changées en nombres, texte coupé en train et val, tirage de 4 morceaux de 8 lettres.

**Observé** : "Tarik" donne [32, 39, 56, 47, 49]. Train 1 003 854 lettres, val 111 540. Avec la graine 7 les morceaux changent, avec 42 ils reviennent. Erreur trouvée : j'avais écrit [coupe:] pour train et val, donc les deux prenaient la fin du texte, sans message d'erreur.

**Compris** : on donne des lettres, on obtient des nombres. Train est le début du texte pour apprendre, val est la fin pour tester. La graine change l'endroit où on pioche dans le texte.

**Pas encore compris** : torch.stack, et comment le modèle va deviner la lettre suivante.

**Idée suivante** : premier modèle simple qui devine la lettre suivante.
