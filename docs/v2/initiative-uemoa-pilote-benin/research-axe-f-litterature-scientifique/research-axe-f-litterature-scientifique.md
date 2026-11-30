---
title: 'Revue de littérature scientifique : axe F'
type: 'academic-lit'
topic: 'Axe F, littérature scientifique'
decision: "Fonder les choix de modélisation de la P5 ; répondre à Q-13 (90 jours), à la saisonnalité et à l'authenticité du relevé"
source: 'run'
status: complete
preset: 'standard'
validation: 'high'
red_team: 'on (volet F1)'
created: '2026-11-24'
updated: '2026-11-24'
claims_verified: 4
claims_unverified: 12
claims_disputed: 0
claims_overturned: 0
---

# Revue de littérature scientifique : axe F

**Décision servie :** fonder scientifiquement les choix de modélisation de la P5, et répondre aux trois questions nées des tests terrain du 23/11/2026 :
- la profondeur de 90 jours (Q-13) ;
- la saisonnalité ;
- l'authenticité du relevé PDF.

Le volet concurrence n'est pas refait : il a été traité par la question 21.

**Recherche menée le :** 24/11/2026. Cinq volets ont été couverts en deux tours chacun, avec une passe de contradiction sur F1 et deux vérifications croisées indépendantes (méthode `bmad-deep-recon`, niveau standard, vérification « high »).

**Comment lire ce rapport**
- **Niveaux de preuve :**
  - **prouvé** : lu dans la source pendant la recherche ;
  - **indice** : vu seulement en résumé ou en extrait ;
  - **déduit** : notre raisonnement.
- **Lecture :** chaque source indique si son **texte intégral** a été lu (méthode et résultats), en partie seulement, ou **seulement son résumé**. Un résultat tiré d'un résumé est fragile, et la phrase qui l'utilise le dit.
- **Solidité :**
  - **résultat établi** : corroboré par une autre équipe sur d'autres données ;
  - **proposition non répliquée** : une seule équipe. C'est une piste, pas un fait.
- **Définition du défaut :** notre cible est **plus de 90 jours d'impayé, par crédit** (D-018). Chaque étude empirique indique la sienne, et les écarts sont signalés. Une étude qui prédit autre chose ne produit pas un résultat transposable.
- **Origine géographique :** **Afrique de l'Ouest**, **autre Afrique** ou **hors Afrique**. La transposition n'est jamais acquise.
- **Aucun classement de modèles d'une étude à l'autre.** Les chiffres de performance ne sont cités qu'à l'intérieur de leur propre étude. On compare les méthodes, pas les scores.
- **Citations :** les passages entre guillemets sont des **traductions** de l'anglais, pas des citations mot pour mot, sauf mention contraire.
- Les sources sont citées par leur identifiant `[R-xxx]` de la [bibliographie](../../REFERENCES.md). Aucune n'est encore vérifiée ensemble.

---

## 1. Synthèse

### Le constat d'ensemble

**Aucun des travaux scientifiques lus ne porte sur l'Afrique de l'Ouest.** Les travaux sur l'Afrique viennent du Mozambique, de la Zambie, de l'Afrique du Sud et, en pratique industrielle, du Kenya. Tout le reste vient d'Europe, des États-Unis, d'Amérique du Sud et d'Asie (Inde, Bangladesh, Taïwan, Malaisie). Pour un projet béninois, la littérature fournit donc des **méthodes**, presque jamais des **résultats transposables**.

### Réponse aux trois questions du terrain

**Q-13 : 90 jours suffisent-ils ? La question n'est pas tranchée par la littérature.**
- Aucune étude trouvée ne compare 3, 6 et 12 mois d'historique de transactions, de comptes, de téléphonie ou de mobile money pour décider d'un octroi (indice : absence constatée sur trois passes ; les travaux africains n'ont pas été lus). Les travaux utilisent la fenêtre que leurs données leur donnent.
- Les études lues, toutes hors Afrique, donnent trois indications :
  - **une fenêtre courte porte déjà un signal** : en Norvège, des modèles fondés sur les seuls 90 jours de transactions bancaires, limite imposée par les API d'open banking, sont « étonnamment efficaces » face au modèle classique ; combinés à lui, ils le surpassent pour les nouveaux clients [R-238] (résumé seul ; cette étude ne fait pas varier la fenêtre) ;
  - **l'information croît avec la durée** : sur des transactions bancaires européennes, chaque mois ajouté améliore la performance jusqu'à 5 mois, le maximum testé, et le gain le plus fort se situe entre 1 et 2 mois [R-240] (prouvé) ; sur des cartes de crédit américaines, la hausse est linéaire jusqu'à 12 mois [R-237] (préprint) ;
  - **3 mois se situent probablement avant le palier (déduit).** La seule étude de durée qui utilise une cible proche de la nôtre (plus de 90 jours d'impayé) voit les gains se poursuivre jusqu'à 6 mois chez les particuliers [R-241] (préprint, une seule équipe). Elle porte cependant sur un historique de remboursement, pas sur des transactions.
- **Notre lecture (déduit) :** 90 jours permettent une **première décision de petit montant et de courte durée**. Ils ne permettent pas d'affirmer que la décision vaut celle qu'on prendrait sur 6 ou 12 mois. Cet écart n'est mesuré nulle part, et il faudra le mesurer sur les données du pilote (section 15).

**Saisonnalité : aucune méthode publiée de « saisonnalité de référence » n'a été trouvée.**
- La saisonnalité des revenus et du mobile money est documentée en Afrique hors UEMOA :
  - soudure de janvier à mars en Zambie, plus marquée chez les plus pauvres [R-248] ;
  - usage du mobile money en hausse pendant la soudure au Mozambique [R-245].
- Mais aucun travail ne construit un profil saisonnier par secteur ou par métier pour corriger une fenêtre courte individuelle, ni pour expliquer un portefeuille à un analyste.
- L'idée de Daniela du 23/11 est donc une **contribution possible du projet**, pas une méthode existante (indice : une seule recherche dédiée, au premier tour, sans résultat).

**Authenticité du relevé : la littérature ne donne aucun taux de détection applicable.**
- Aucune publication n'a été trouvée sur les relevés de mobile money falsifiés (indice : absence constatée sur deux passes).
- La piste la plus transposable compare chaque PDF à l'**empreinte des documents authentiques du même émetteur** (structure interne, logiciel producteur, polices, révisions). Sur un corpus contrôlé de certificats d'arrêt de travail de deux émetteurs, elle détecte les modifications faites avec des éditeurs courants [R-253] (préprint de 2026, lecture partielle, une seule équipe). Contre un faussaire qui connaît le profil de l'émetteur, elle ne fait qu'élever le coût, et elle ne couvre pas celui qui a accès à la chaîne de production de l'émetteur. Son application aux relevés est une transposition (déduit).
- La **loi de Benford** est inadaptée à un relevé individuel : sur 20 opérations, elle rate souvent même un faussaire naïf [R-256] (prouvé).
- **Seul le recoupement avec l'émetteur** résiste à un faux refait entièrement (déduit ; aucune évaluation publiée).

### Ce que la littérature apporte pour la P5, du plus solide au moins solide

1. **Les critères d'équité ne peuvent pas tous être satisfaits exactement à la fois** quand les taux de défaut diffèrent entre hommes et femmes, sauf prédiction parfaite. C'est un résultat démontré par deux équipes indépendantes [R-271], [R-272] (**établi**). Une satisfaction approchée de plusieurs critères reste possible [R-267]. Il faut donc **choisir** le critère prioritaire.
2. **Les motifs de refus doivent être spécifiques et exacts, et toute explication a posteriori doit être validée** : c'est la position d'un régulateur [R-263] (hors Afrique). La BRI souligne de son côté l'inexactitude et l'instabilité des méthodes d'explication [R-264].
3. **Reconstituer l'issue des dossiers refusés apporte peu** [R-273], [R-274], [R-275] (corroboré par deux équipes). Corriger le biais au moment d'**évaluer** le modèle rapporte nettement plus [R-273] (une seule équipe).
4. **Retirer le genre du modèle ne supprime pas son effet**, et peut même désavantager les femmes [R-268], [R-269] (indice : deux équipes, mais lues en résumé seul). Ces mêmes sources, et le CGAP [R-276], suggèrent même que l'**interdiction** du genre peut accroître la discrimination. Garder le genre pour mesurer tout en l'écartant de la décision est donc un **choix juridique du projet** (déduit), pas une conclusion de la littérature.

### Principale réserve

La moitié des travaux clés sont des **préprints** ou des documents de travail, et plusieurs n'ont été lus qu'en **résumé** : Hjelkrem et al., Kennedy et al., Andreeva et Matuszyk, Kelley et al. Les accès payants et les blocages automatiques ont limité la lecture intégrale. La section 11 dit quoi lire en priorité, et le rapport n'est citable dans une publication qu'après ces lectures.

---

## 2. Volet F1 : profondeur d'historique (Q-13)

### 2.1 Les études empiriques lues

| Étude | Région | Données et échantillon | Fenêtre utilisée et justification | Compare-t-elle des fenêtres ? | Défaut (écart avec D-018) | Lecture | Solidité |
|---|---|---|---|---|---|---|---|
| Tobback et Martens, JRSS A 2019 [R-240] | Hors Afrique (banque européenne non nommée) | 2,6 M clients, environ 183 M transactions de compte courant, août à décembre 2014 | 5 mois (justification non énoncée ; probablement la disponibilité, déduit) | **Oui, 1 à 5 mois** | « prêts en défaut en 2015 », sans seuil en jours (**diffère** ou non vérifiable) | Intégrale (valeurs par mois seulement en graphique) | Non répliquée sur ce point |
| Muñoz-Cancino et al., 2022 [R-241] | Hors Afrique (banque latino-américaine non nommée ; auteurs au Chili) | 97 044 premiers emprunteurs de 2018, suivis jusqu'en 2019 | 1 à 12 mois **d'historique de remboursement après l'octroi** | **Oui, 1 à 12 mois** | **Plus de 90 jours dans les 12 mois** (**proche** de D-018) | Intégrale | Préprint non publié, une seule équipe |
| Clements et al., 2020 [R-237] | Hors Afrique (États-Unis, American Express) | 15 M titulaires de carte existants (**suivi de clients**, pas octroi), transactions mensuelles 2016-2018 | 12 mois, limite des données | **Oui, 1 à 12 mois** (longueur de séquence) | Non-paiement dans les 18 mois, sans seuil en jours, par titulaire (**diffère**) | Intégrale | Préprint non publié |
| Hjelkrem et al., JRFM 2022 [R-238] | Hors Afrique (Norvège) | Transactions d'open banking ; taille non lue | **90 jours, limite des API d'open banking** | Non | Non lue | **Résumé seul** | Non répliquée |
| Kennedy et al., ESWA 2013 [R-239] | Hors Afrique (Irlande) | 7 ans de données de comptes existants | 6, 12 et 18 mois | Oui, mais en **scoring comportemental** | Non lue (plusieurs définitions testées) | **Extraits de moteur seulement** ; les fenêtres de 6, 12 et 18 mois sont connues par [R-241] | Non répliquée |
| Björkegren et Grissen, WBER 2020 [R-194] | Hors Afrique (Amérique du Sud) | 7 068 abonnés, relevés d'appels | **16 semaines** pour l'individu médian, contrainte de données | Non | **15 jours de retard** (**diffère fortement**) | Intégrale (version arXiv) | Non répliquée sur les chiffres |

**Pratiques déclarées** (ce ne sont pas des mesures) :
- **États-Unis** : des prêteurs qui scorent sur flux de trésorerie regardent jusqu'à 12 mois pour les particuliers [R-242] (prouvé). Pour les petites entreprises, 3 mois de relevés seraient courants, et plus de 6 mois rares chez les fintech [R-243] (indice ; attribution au rapport de 2020 non établie, la synthèse mêlant les rapports de 2020 et de 2025).
- **Kenya** : les crédits adossés à M-Pesa exigent un compte actif depuis au moins 6 mois [R-246], [R-247] (pratique industrielle, extraits seulement). Une exigence d'ancienneté peut aussi servir à lutter contre la fraude : elle ne prouve pas que 6 mois prédisent mieux que 3.

### 2.2 Ce que la littérature dit, et ne dit pas

**Elle ne tranche pas la question (indice : absence constatée sur trois passes ; les travaux africains n'ont pas été lus).**
- Aucune des études ne compare 3, 6 et 12 mois de transactions ou de mobile money pour l'octroi.
- Les trois comparaisons de durée portent sur autre chose qu'un relevé apporté par le client : l'historique de remboursement après l'octroi [R-241], un réseau de contreparties interne à la banque [R-240], le suivi de titulaires de carte existants [R-237].
- Seuls Muñoz-Cancino et al. justifient une fenêtre par leur propre courbe : ils proposent 6 mois de fenêtre de performance, contre les 12 mois recommandés par des travaux antérieurs, dont Kennedy et al. [R-241], [R-239]. Les autres fenêtres sont fixées par la disponibilité des données (16 semaines, 12 mois) ou par les API (90 jours).

**Elle donne trois indications, toutes hors Afrique.**
1. **Le signal existe dès un mois.** Les données de paiement apportent une information complémentaire au score de la banque dès un mois de transactions [R-240] (prouvé). Pour de nouveaux clients, des modèles fondés sur les seuls 90 jours d'open banking sont « étonnamment efficaces » face au modèle classique, et un modèle combiné le surpasse [R-238] (résumé seul).
2. **Il augmente avec la durée ; le rendement décroissant n'est établi que dans une étude.**
   - Chez Tobback et Martens, la performance augmente à chaque mois, et le gain le plus fort se situe entre 1 et 2 mois. Les auteurs concluent que « plus grand est meilleur » [R-240] (prouvé). Le texte n'affirme pas de palier observé à 5 mois ; il mentionne un aplatissement « au-delà d'un certain point » en citant des travaux antérieurs. Les valeurs mois par mois, données en graphique, n'ont pas été lues.
   - Chez Clements et al., la hausse est linéaire jusqu'à 12 mois, sans palier [R-237] (préprint).
   - Chez Muñoz-Cancino et al., avec notre cible, le gain cesse d'être régulièrement significatif après 6 mois pour l'ensemble des clients. Pour les particuliers, les hausses restent « régulières pendant les six premiers mois » [R-241] (préprint).
   - Le sens général « plus d'historique, meilleure performance » est donc corroboré par trois équipes. La position du palier ne l'est pas.
3. **L'historique long aiderait surtout à prédire les défauts lointains : indication faible.** Chez Clements et al., le modèle à historique fait mieux pour les défauts survenant 7 à 18 mois après la dernière observation, et un modèle limité au mois le plus récent fait à peine mieux à moins de 6 mois [R-237]. Mais dans les deux cas, ce sont deux familles de modèles différentes qui sont comparées, et les écarts sont minimes.

### 2.3 Pour quels types de décision 90 jours sont-ils défendables ? (déduit)

Aucune étude ne pose la question par type de décision. En combinant les indications ci-dessus, 90 jours sont plus défendables :
- pour un **petit montant** et une **durée courte**, qui limitent la perte si la fenêtre décrit mal l'emprunteur (l'indication selon laquelle l'information récente porte surtout sur le risque proche est faible, voir ci-dessus) ;
- pour un **premier crédit**, avec des **paliers** relevés selon le remboursement observé, puisque le comportement de remboursement prend ensuite le relais [R-241] ;
- en **complément** du rapport du bureau de crédit et des données de la banque, et non à leur place : un modèle combinant transactions et données classiques surpasse le modèle classique pour les nouveaux clients [R-238] (résumé seul).

Ils sont moins défendables pour un crédit long, dont le défaut se manifeste loin de la date d'octroi, et pour une activité fortement saisonnière (section 3).

---

## 3. Volet F2 : saisonnalité et variables de comportement

### 3.1 La saisonnalité est documentée, mais aucun profil de référence n'a été trouvé

| Étude | Région | Données et échantillon | Ce qu'elle établit | Défaut (écart avec D-018) | Lecture | Solidité |
|---|---|---|---|---|---|---|
| Fink, Jack, Masiye, AER 2020 [R-248] | **Autre Afrique** (Zambie) | Essai randomisé, 3 701 ménages agricoles, 2013-2015 | Soudure de **janvier à mars** ; elle est plus marquée chez les plus pauvres. Des prêts de soudure remboursables à la récolte sont remboursés à 94 % la première année, puis à 80 % la seconde dans les villages nouvellement servis, baisse attribuée en partie aux mauvaises pluies | Non-remboursement à l'échéance unique de la récolte (**diffère**) | Intégrale (version J-PAL 2018 ; chiffres de remboursement non revérifiés dans la version publiée) | Non répliquée |
| Batista et Vicente, REStat 2025 [R-245] | **Autre Afrique** (Mozambique rural) | 102 zones, données de l'opérateur 2012-2015 | La valeur des transactions de mobile money **tend à augmenter pendant la soudure** (décembre à février) ; elle réagit aussi à des événements non économiques (passage du support client) | Sans objet | Intégrale (version de travail 2019 ; publication dans REStat rapprochée par le titre et les auteurs seulement) | Non répliquée |
| Field, Pande, Papp, Rigol, AER 2013 [R-249] | Hors Afrique (Inde) | 845 clientes d'une IMF | Un délai de grâce de deux mois fait passer le défaut à 24 semaines de 2 % à 9 % ; une cliente décrit le délai comme un tampon contre les mois creux | Prêt non remboursé X semaines après l'échéance finale (**diffère**) | Intégrale (version de travail 2011) | Non répliquée |
| Khandker, Samad, Badruddoza, Banque mondiale 2017 [R-250] | Hors Afrique (Bangladesh) | Ménages et IMF | La saisonnalité agricole fait coïncider emprunts, retraits d'épargne et défauts | Non lue | **Résumé seul** | Non répliquée |

**Ce que cela implique (déduit).** Une fenêtre de 90 jours couvre au plus une saison. Le même ménage agricole présentera des flux très différents selon qu'il fait sa demande en pleine soudure ou après la récolte, alors que le crédit se rembourse sur plusieurs saisons. Le calendrier béninois (saisons des pluies, campagne cotonnière, fêtes, rentrée scolaire) n'a été vérifié dans aucune source de cette recherche.

**La saisonnalité de référence n'a pas été trouvée dans la littérature** (indice : une seule recherche dédiée, au premier tour ; les autres passes ne l'ont pas cherchée). La littérature traite :
- les **effets** de la saison sur le remboursement ;
- la **conception de produits** flexibles (prêts de soudure, délais de grâce).

Elle ne traite ni la **normalisation saisonnière** des variables d'un score, ni l'usage de la saisonnalité pour **expliquer** un comportement à un analyste. Les deux usages de l'hypothèse de Daniela (corriger la prédiction, expliquer le portefeuille) restent à construire, et à présenter comme une proposition du projet.

### 3.2 Les variables construites à partir des flux

**La littérature lue ne fournit pas de classement des variables de flux** de type régularité des entrées, volatilité, solde minimal, ratio sorties sur entrées ou périodes sans activité, sur des données de mobile money (indice : absence constatée).

Les seuls éléments lus :
- **Sur des relevés d'appels** [R-194] (prouvé, hors Afrique, défaut à 15 jours) : les variables les plus corrélées au défaut sont :
  - la **périodicité de l'usage** ;
  - sa **pente**, c'est-à-dire la tendance ;
  - sa **variance** ;
  - les corrélations entre canaux ;
  - le nombre de lieux importants.

  Les variables démographiques sont faibles. Ce classement vient de la corrélation simple de chaque variable avec le défaut ; l'importance par forêt aléatoire, en annexe, n'a pas été lue. Motivation des auteurs : la périodicité révèle le **type de revenu** (salaire mensuel, jours de marché).
- **Sur des transactions bancaires** [R-240] (prouvé, hors Afrique) : le signal vient du **réseau des contreparties**. Un client lié à un défaillant connu fait défaut beaucoup plus souvent. Les auteurs ne mesurent pas l'importance variable par variable. Ce signal **ne se transpose pas** à un relevé exporté par un seul client, puisqu'il suppose de connaître le défaut des contreparties (déduit).

**Conséquence (déduit).** Les variables de flux candidates ne s'appuient pas sur un classement publié. Ce sont des hypothèses à tester, cohérentes avec D-014 (le flux plutôt que le solde) et inspirées par analogie des seuls résultats lus, qui portent sur l'usage du téléphone et non sur des entrées d'argent : périodicité, tendance et variabilité. Elles s'ajoutent aux agrégats mensuels que l'opérateur affiche déjà (encadré des tests du 23/11).

---

## 4. Volet F3 : authenticité des documents fournis par le client

### 4.1 Ce qui existe

| Travail | Région | Objet | Ce qu'il établit | Lecture | Solidité |
|---|---|---|---|---|---|
| Martínez Tornés et al., ICDAR 2023 [R-251] | Hors Afrique (France ; reçus malaisiens) | Jeu public de 988 reçus scannés, dont 163 falsifiés | Les méthodes de base détectent mal la classe « falsifié » (F1 de 13 à 28 sur ce jeu). Utilisé comme ligne de base, ChatGPT a repéré deux faux par une **vérification arithmétique** (quantité × prix ≠ total) et a signalé à tort un reçu authentique. Ce n'est pas une méthode évaluée | Intégrale | Jeu public, lignes de base d'une équipe |
| El Jakani et al., « TrustPaper », 2026 [R-253] | Hors Afrique (France) | Certificats d'arrêt de travail en PDF natif, de deux émetteurs (plateformes de téléconsultation), six techniques de falsification | Comparaison à l'**empreinte des PDF authentiques du même émetteur** (polices, révisions incrémentales, objets, métadonnées). Toutes les modifications faites avec des éditeurs courants sont signalées, même métadonnées réécrites, sans faux positif sur les documents de test. Contre un attaquant qui connaît le profil de l'émetteur, l'outil ne fait qu'élever le coût ; celui qui a accès à la chaîne de production authentique n'est pas couvert | Partielle | Préprint, une seule équipe |
| Adhatarao et Lauradoux, 2021 [R-257] | Hors Afrique (France) | 11 405 et 544 460 PDF | Le logiciel producteur laisse une **signature structurelle** qui survit à l'effacement des métadonnées (outil identifié dans 74 % des cas) | Partielle | Préprint |
| Millet et al., 2026 [R-252] | Hors Afrique (France) | Arrêts de travail en PDF | Chaîne de contrôles (métadonnées, structure, polices, comparaison du texte natif au rendu). Une substitution de nom invisible à l'œil est détectée, mais un document authentique sans métadonnées XMP est noté à risque. Aucun taux publié | Intégrale (2 pages) | Préprint |
| Ren et al., 2026 [R-254] | Hors Afrique | 134 PDF financiers modifiés par IA, jugés par 3 professionnels | Des modifications qui **conservent montants, dates et soldes** et ne changent que l'identité passent le plus souvent la relecture humaine : 10,6 % des jugements émettent une réserve, toutes sur des identifiants | **Résumé seul** | Préprint exploratoire |
| Zhao et al., « DocForge-Bench », 2026 [R-255] | Hors Afrique | 14 méthodes, 8 jeux d'images | Aucune méthode ne fonctionne de façon fiable sans être recalibrée sur le type de document visé | **Résumé seul** | Préprint |
| Grobler et al., 2025 [R-258] | **Autre Afrique** (Afrique du Sud) | PDF de test | La détection par hachage exige que l'**émetteur scelle le document** à sa création : elle est inapplicable aux relevés actuels | Intégrale | Préprint |
| Cerasa, PLoS One 2022 [R-256] | Hors Afrique (CCR de la Commission européenne) | Simulations à n = 20 | **Benford en très petit échantillon** : un faussaire naïf est détecté dans 33,5 % des cas (khi-deux), et dans moins de 60 % des cas avec les meilleurs tests ; un écart modéré dans 8 à 14 %. Un écart à la loi ne prouve pas la fraude. La loi suppose des montants issus de produits de variables aléatoires | Intégrale | Évalué par les pairs, simulation non répliquée par une autre équipe |
| Compétition ICDAR 2023 sur le texte falsifié dans les images [R-259] | Hors Afrique | 11 385 images | Jeux de référence publics, mais sur des **images**, pas sur des PDF natifs | **Résumé seul** | Jeu public |

**Pratique industrielle** (déclarations de vendeurs, non vérifiables) : contrôles de métadonnées, de transactions gabaritées, cohérence entre documents, avec une précision « supérieure à 99 % » sans source [R-261]. Passage des prêteurs du PDF à l'accès direct par API d'open banking, présenté comme la parade principale [R-262]. Une source professionnelle recommande au moins 1 000 enregistrements pour un test de Benford [R-260] (extrait seulement).

### 4.2 Ce qui n'a pas été trouvé

Toutes ces absences sont des **indices** (deux passes de recherche), pas des preuves.
- **Aucune publication sur les relevés de mobile money falsifiés**, ni sur des documents financiers falsifiés en Afrique de l'Ouest.
- **Aucun jeu public de relevés bancaires ou mobile money falsifiés.** Les jeux existants sont des images de reçus, de fiches de paie ou de pièces d'identité.
- **Aucune évaluation publiée du contrôle de cohérence des soldes** (solde précédent + montant − frais = solde après).
- **Aucun rapport du CGAP, de la Banque mondiale, de la BRI ou de la BCEAO** sur la vérification des relevés fournis par le client contre une confirmation de l'émetteur (deux requêtes seulement).

### 4.3 Lecture pour le projet (déduit)

| Contrôle | Ce qu'il attrape | Ce qu'il laisse passer | Appui |
|---|---|---|---|
| **Empreinte de l'émetteur** (structure du PDF, producteur, polices, révisions) | Un relevé repassé dans un éditeur (Acrobat, Word, outil en ligne), même métadonnées nettoyées | Un faux produit avec le même procédé que l'opérateur ; un relevé authentique d'un compte gonflé artificiellement | [R-253], [R-257] (préprints) |
| **Cohérence arithmétique des soldes** et des frais selon le barème | La retouche naïve d'un montant | Un faux qui recalcule les soldes ; un changement d'identité seul | [R-251] (ligne de base, non évaluée), [R-254] |
| **Identité** (nom, numéro du titulaire contre pièce d'identité du dossier) | Le relevé d'un tiers | Un relevé dont l'identité a été modifiée avec soin | [R-254] |
| **Loi de Benford** au niveau d'un relevé | Presque rien : trop peu d'opérations, montants ronds, frais fixés par barème | Presque tout | [R-256] |
| **Recoupement avec l'opérateur** (confirmation de l'émetteur avec le consentement du client) | Tout faux, y compris refait de zéro | Un relevé authentique d'un compte gonflé | Aucune évaluation publiée |

Les émetteurs de monnaie électronique sont peu nombreux au Bénin (constat des recherches précédentes, pas de cette revue), ce qui rend l'empreinte d'émetteur **réaliste à construire**. Elle doit être tenue à jour à chaque changement du générateur de relevés de l'opérateur (déduit).

---

## 5. Volet F4 : équité et explicabilité

### 5.1 Ce que les régulateurs acceptent

| Source | Région | Ce qu'elle dit | Lecture |
|---|---|---|---|
| CFPB, circulaire 2022-03 [R-263] | Hors Afrique (États-Unis) | Un modèle complexe n'est pas interdit, mais le prêteur doit donner des **motifs de refus spécifiques et exacts**. Une explication a posteriori est une approximation : le prêteur doit pouvoir **en valider l'exactitude**. Cocher le motif « le plus proche » d'une liste type ne suffit pas | Intégrale |
| BRI, FSI Occasional Paper n° 24, 2025 [R-264] | Hors Afrique (norme internationale) | Les méthodes d'explication ont des limites notables : « inexactitude, instabilité et vulnérabilité aux explications trompeuses ». Un compromis entre explicabilité et performance est admissible sous garde-fous. Des lignes directrices « pourraient, en principe » exiger des modèles interprétables pour les activités critiques | Intégrale (lue par la vérification, via une copie archivée) |
| Bracke et al., Banque d'Angleterre 2019 [R-265] | Hors Afrique (Royaume-Uni, prêts immobiliers) | Cadre d'explication d'un modèle de défaut (définition du défaut non précisée). Ses déterminants concordent avec la littérature économique, ce qui est un contrôle de plausibilité, pas de fidélité | **Résumé seul** |

**Lecture (déduit).** Les deux institutions convergent sur un point : une explication a posteriori, de type SHAP ou LIME, approxime le modèle et peut être infidèle. Un **modèle intrinsèquement lisible**, comme une grille de score, échappe à ce problème. Le Code du numérique béninois exige une information sur la logique de la décision (D-019, [R-100]) ; qu'une grille y réponde mieux qu'un modèle complexe expliqué après coup est notre déduction. La BRI admet par ailleurs des modèles complexes sous garde-fous [R-264].

### 5.2 Ce que les emprunteurs comprennent

Une seule étude lue en entier : Ramon et al. [R-266]. C'est un préprint, avec des panels en ligne américains de 216 et 960 personnes, hors Afrique.
- Pour un prêt **refusé**, les participants n'ont pas de préférence nette entre une explication contrefactuelle (« si votre revenu était de X ») et un classement des facteurs.
- Entre les deux niveaux testés (trois et six facteurs), ils préfèrent six, et des variables précises à des variables agrégées.

**Limite décisive :** l'étude mesure des **préférences** sur des scénarios hypothétiques, pas la **compréhension** de vrais demandeurs. Aucune étude de compréhension réelle par des emprunteurs n'a été trouvée, et aucune en Afrique.

### 5.3 Mesurer et corriger un biais, en particulier de genre

| Étude | Région | Données | Ce qu'elle établit | Défaut (écart avec D-018) | Lecture | Solidité |
|---|---|---|---|---|---|---|
| Kleinberg, Mullainathan, Raghavan, ITCS 2017 [R-271] | Théorique | Démonstration | Un score ne peut pas être à la fois calibré dans chaque groupe et équilibré pour les positifs et les négatifs des groupes, sauf prédiction parfaite ou taux de base égaux | Sans objet | Intégrale | **Résultat établi** (avec [R-272]) |
| Chouldechova, Big Data 2017 [R-272] | Hors Afrique (justice pénale, États-Unis) | Données COMPAS | Quand la prévalence diffère, la parité prédictive est incompatible avec l'égalité des taux de faux positifs et de faux négatifs | Sans objet | Intégrale | **Résultat établi** |
| Andreeva et Matuszyk, JRSS A 2019 [R-268] | Hors Afrique (banque européenne, crédit auto) | 79 386 clients, 2003-2009 | Retirer le genre du modèle **fait baisser** l'acceptation des femmes, qui remboursaient mieux, à cause des variables corrélées restées dans le modèle | Non vérifiée | **Résumé seul** | Corroboré par [R-269] |
| Kelley et al., MSOM 2022 [R-269] | Pays non établi | Prêts non immobiliers d'une fintech | Exclure le genre ne neutralise pas le biais en apprentissage automatique, et les régimes qui l'interdisent peuvent accroître la discrimination ; l'effet passe par la construction des variables | Non vérifiée | **Résumé seul** | Corrobore [R-268] |
| Fuster et al., Journal of Finance 2022 [R-270] | Hors Afrique (États-Unis) | 9,37 M prêts immobiliers, 2009-2013 | Un modèle plus flexible crée des gagnants et des perdants entre groupes. L'effet vient surtout de la **flexibilité** : la reconstitution indirecte de la race explique au plus 30 % du gain de précision | **90 jours ou plus dans les 3 ans** (**proche**, mais produit immobilier) | Intégrale (version de travail) | Non répliquée |
| Kozodoi, Jacob, Lessmann, EJOR 2022 [R-267] | Hors Afrique (7 jeux, dont Allemagne, Taïwan, Royaume-Uni) | 1 000 à 307 511 dossiers | Recommande le critère de **séparation** (taux d'erreur égaux entre groupes). Ramener l'écart sous 0,2 coûte environ 4,9 % du profit, l'annuler plus de 35 %. **Seul attribut étudié : l'âge, jamais le genre** | « Remboursé ou non », sans délai (**diffère**) | Intégrale | Non répliquée |
| CGAP, « Gender-Intentional Credit Scoring », 2024 [R-276] | **Autre Afrique** (Zambie : AB Bank Zambia) et un second prêteur, TymeBank (pays non vérifié) | Données de deux prêteurs | Analyse ventilée par genre ; chez TymeBank, intégrer le genre aurait accru l'approbation des femmes de 6 points, des grilles séparées de 9 points | Non lue | **Résumé seul** | Non répliquée |

**Lecture (déduit).**
1. Le défaut de la V1 (genre en deuxième variable) ne se corrige pas en **supprimant** la variable : il faut au minimum qu'elle reste dans les données pour **mesurer** les taux d'erreur par genre. L'écarter du modèle de décision est un **choix juridique** (non-discrimination) ; [R-269] et [R-276] suggèrent au contraire que son usage explicite peut réduire la discrimination. Ce choix reste à instruire avec un juriste.
2. L'incompatibilité exacte est démontrée, mais plusieurs critères peuvent être satisfaits **approximativement** à la fois [R-267], [R-271]. Le projet doit **choisir** son critère prioritaire (la séparation, recommandée en crédit [R-267]) et l'écrire.
3. Ce que coûte l'équité en profit dépend des données : le chiffre de 4,9 % ne se transpose pas.
4. La piste du CGAP (grilles séparées par genre) pose une question juridique au regard de la non-discrimination, qui reste à instruire. **Aucune source sur le biais de genre en crédit en Afrique de l'Ouest n'a été trouvée.**

### 5.4 Ne connaître que l'issue des dossiers acceptés (inférence des refusés)

| Étude | Région | Données | Ce qu'elle établit | Défaut (écart avec D-018) | Lecture | Solidité |
|---|---|---|---|---|---|---|
| Kozodoi et al., EJOR 2025 [R-273] | Hors Afrique (Espagne, fintech Monedo) | 59 593 demandes, dont **1 967 accordées au hasard** | Corriger le biais **à l'évaluation** (cadre bayésien) rapporte environ **10 fois plus** que l'inférence des refusés à l'entraînement : 29,27 $ contre 2,97 $ par prêt. Les méthodes classiques n'apportent au mieux qu'un gain marginal, et certaines font moins bien que d'ignorer les refusés. Ces méthodes exigent des défauts déjà observés et la conservation des données des refusés | **Au moins 3 mois consécutifs d'impayé** (**proche** de D-018) | Intégrale | Une seule équipe pour l'évaluation |
| Ehrhardt et al., Journal of Applied Statistics 2021 [R-274] et note de 2019 [R-275] | Hors Afrique (France, Crédit Agricole Consumer Finance) | Deux portefeuilles de crédit à la consommation | Aucune méthode d'inférence des refusés n'est uniformément meilleure, et les auteurs ne la préconisent pas. Ils jugent aussi le cas le plus plausible celui où la sélection dépend d'informations absentes du modèle, celles qu'utilisent les analystes | Non précisée | Article de 2021 en **résumé seul** ; note de 2019 intégrale | **Corrobore** [R-273] sur l'inférence |

**Lecture (déduit).** Au démarrage, sans défaut local, l'inférence des refusés est **inapplicable**. Le levier utile est d'**évaluer honnêtement**, et deux moyens s'offrent :
- une petite part de demandes **accordées au hasard, sans filtre du score**, qui sert de référence non biaisée. Son coût est réel : 66 % de mauvais payeurs dans l'échantillon au hasard, contre 39 % chez les acceptés, dans l'étude espagnole [R-273] ;
- l'enregistrement des dérogations de l'analyste prévu par D-019, qui fait partie du mécanisme de sélection.

---

## 6. Volet F5 : méthodes pour peu de données

| Approche | Ce que dit la littérature | Région | Lecture | Solidité |
|---|---|---|---|---|
| **Portefeuilles à faible nombre de défauts** | Estimer une probabilité de défaut prudente par borne supérieure de confiance [R-277], ou par un estimateur bayésien, avec a priori d'expert [R-278] ou a priori uniforme [R-279]. Ces méthodes calibrent un **niveau** de risque par classe ; elles ne construisent pas le **classement** des dossiers | Hors Afrique | Kiefer : publication vérifiée, résumé et plan de la version de travail ; autres : résumés | Pratique établie selon les extraits ; Kiefer évalué par les pairs. Réserve : ces travaux visent des portefeuilles à faible nombre de défauts, pas un produit sans aucun historique |
| **Grille d'expert sans données de défaut** | **Aucune source évaluée par les pairs trouvée** | | | Lacune |
| **Transfert** depuis un autre portefeuille ou un autre marché | Une étude transfère du crédit à la consommation vers le prêt aux petites entreprises, avec un gain de l'adaptation de domaine [R-280] (définition du défaut non précisée). **Aucune étude des conditions d'échec** (transfert négatif) trouvée | Hors Afrique | **Résumé seul** | Non répliquée |
| **Données synthétiques** | Sur le banc d'essai de CTGAN, **aucun générateur n'égale l'utilité des données réelles** ; la confidentialité n'est pas évaluée ; le jeu « crédit » est un jeu de fraude par carte [R-281]. Un mémoire de master signalerait que CTGAN reproduit les biais des données sources [R-282] (extrait ; attribution entre deux mémoires non vérifiée). Une méthode récente de diffusion sous contraintes vise les données financières [R-234]. **Aucune évaluation évaluée par les pairs sur des données de crédit d'octroi trouvée** | Hors Afrique | CTGAN intégral ; autres résumés | Non répliquée |

**Ce que l'on peut légitimement conclure d'un modèle entraîné sur du synthétique (déduit, appuyé sur [R-281]).**
- **On peut conclure** que la chaîne technique fonctionne : ingestion, variables, entraînement, explication, interface.
- **On ne peut pas conclure** que le modèle est performant sur la population béninoise :
  - le synthétique ne contient que l'information et les biais des données qui l'ont généré ;
  - le test de référence, entraîner sur du synthétique et tester sur du réel, exige des données réelles de la population cible.

  Un démonstrateur synthétique doit donc être présenté comme tel.

---

## 7. Enseignements croisés

1. **La contrainte de 90 jours et la saisonnalité se cumulent** (F1 et F2). Ce n'est pas seulement que 3 mois sont peu : ces 3 mois tombent dans une saison particulière. Les études sur la durée d'historique ont été menées sur des populations bancarisées, probablement moins exposées à la saisonnalité (déduit), ce qui sous-estime probablement le problème pour une commerçante ou une agricultrice béninoise (déduit).
2. **La falsification et l'équité tirent dans le même sens** (F3 et F4). Les contrôles d'authenticité les plus robustes (recoupement avec l'opérateur, identité) sont aussi ceux qui coûtent le plus. Si on les applique de façon inégale, par exemple seulement aux clients jugés suspects, on crée un nouveau biais de sélection (déduit).
3. **Le peu de données condamne les méthodes sophistiquées et favorise la grille lisible** (F4 et F5). L'inférence des refusés exige des défauts observés [R-273]. L'apprentissage automatique flexible crée des écarts entre groupes [R-270]. Les régulateurs se méfient des explications approximatives [R-263], [R-264], même si la BRI admet des modèles complexes sous garde-fous. Ces éléments convergent, selon notre lecture (déduit), vers une **grille de score lisible comme modèle de référence** au démarrage, qui est déjà le choix de la P5.
4. **Parmi les études de durée, une seule utilise une cible proche de la nôtre** [R-241], et ce n'est pas un relevé apporté par le client. La transposition reste l'angle mort du F1.

---

## 8. Ce qui contredit (passe de contradiction sur F1)

Un assistant au regard neuf, qui ne disposait que de la conclusion à attaquer et non de nos sources, a cherché les meilleures preuves que **90 jours sont insuffisants**.

**Verdict : la conclusion « 90 jours suffisent » est affaiblie, pas renversée.**

**Arguments contraires les plus forts**
- **La seule étude de durée qui utilise une cible proche de la nôtre** voit les particuliers gagner en pouvoir discriminant jusqu'à 6 mois [R-241]. Sur des transactions bancaires, le gain continue jusqu'au maximum testé de 5 mois [R-240]. Sur des cartes de crédit, la hausse est linéaire jusqu'à 12 mois, sans palier [R-237]. **3 mois se situent donc avant tout palier observé.**
- **Le mobile money suit un cycle saisonnier**, dans au moins un contexte rural africain [R-245].
- **Au Kenya, la norme commerciale est de 6 mois** d'ancienneté du compte M-Pesa [R-246], [R-247] (pratique industrielle, extraits seulement).
- **Bâle exige au moins 5 ans de données de portefeuille** pour calibrer une probabilité de défaut de détail, et note que le risque peut culminer plusieurs années après l'octroi [R-244] (prouvé). Ce n'est pas une règle sur l'historique du demandeur, mais cela rappelle qu'un modèle calibré sur peu de cohortes reste fragile, quelle que soit sa fenêtre (déduit).

**Pourquoi la conclusion n'est pas renversée**
- Dans les deux études qui détaillent l'évolution mois par mois [R-240], [R-241], le gain le plus fort intervient dans les premiers mois.
- Aucune ne porte sur des relevés de mobile money en Afrique de l'Ouest.
- L'exigence de Bâle porte sur le portefeuille, pas sur le demandeur.

**Non cherché, faute de budget :** la **manipulation du comportement juste avant la demande** (gonfler les entrées sur trois mois), plus facile sur une fenêtre courte. C'est une hypothèse non sourcée, à instruire.

**Conséquence.** La réponse à Q-13 reste « non tranchée », et les choix de la section 15 prennent la contradiction en compte : paliers, contrôle de la saisonnalité, validation sur un cycle annuel, mesure de l'écart dès le pilote.

---

## 9. Recommandations

1. **Traiter 90 jours comme une hypothèse de travail, pas comme un résultat**, et la mesurer dès le pilote par des courbes d'apprentissage, comme le recommandent Tobback et Martens [R-240]. Confiance moyenne (déduit de trois études hors Afrique). *Alimente : P5, P3.*
2. **Limiter l'usage de la voie 2a aux premiers crédits de petit montant et de courte durée**, avec des paliers. Confiance faible à moyenne (déduit). *Alimente : product brief (périmètre du produit), PRD.*
3. **Construire la saisonnalité de référence comme une contribution du projet**, en la présentant comme non validée par la littérature. Confiance : l'absence dans la littérature est un indice ; l'intérêt de la méthode reste à démontrer. *Alimente : P5, publication.*
4. **Concevoir l'authenticité en couches**, et mesurer soi-même les taux de détection sur un corpus de relevés authentiques et falsifiés construit par le projet : aucune source ne fournit de taux applicable. *Alimente : P4 (architecture), P5.*
5. **Faire de la grille de score lisible le modèle de référence**, et mesurer l'équité par genre selon un critère choisi et écrit. Confiance haute pour l'incompatibilité des critères, moyenne pour le reste. *Alimente : P5, P2.*
6. **Prévoir dès le pilote de quoi évaluer honnêtement** : conservation des refusés (sous réserve de l'APDP) et, si la banque l'accepte, une petite part de demandes accordées au hasard, sans filtre du score, dont le taux de défaut sera plus élevé. Confiance moyenne (une étude hors Afrique, corroborée en partie). *Alimente : P3, P5, guide d'entretien.*
7. **Lire en entier, avant toute publication,** les travaux lus en résumé seul ou en partie qui portent des conclusions (section 11). *Alimente : publication.*

---

## 10. Questions ouvertes

| # | Question | Pour y répondre |
|---|---|---|
| QO-F1 | Écart de performance entre 30, 60 et 90 jours sur les relevés béninois | Courbes d'apprentissage sur les données du pilote (section 15) |
| QO-F2 | Écart entre 90 jours et 6 ou 12 mois | Collecter des relevés successifs chez les mêmes clients (un tous les trois mois), puis comparer |
| QO-F3 | Fenêtres utilisées dans les travaux africains : Blumenstock et al. 2015 (Rwanda), M-Shwari (Kenya), marchands informels africains (2025) | Lecture ciblée (non faite : budget épuisé trois fois) |
| QO-F4 | Calendrier saisonnier béninois par activité (agriculture, commerce, fêtes, rentrée scolaire) | Enquêtes EHCVM et LSMS, FAO, entretiens (axe D) |
| QO-F5 | Taux de détection d'une empreinte d'émetteur sur les relevés MTN et Moov | Corpus authentique et falsifié construit par le projet |
| QO-F6 | Manipulation du comportement avant la demande sur une fenêtre courte | Recherche dédiée (non faite) |
| QO-F7 | Biais de genre en crédit en Afrique de l'Ouest | Rapport CGAP 2024 en entier, Women's World Banking, IPA |
| QO-F8 | Construction d'une grille d'expert sans données de défaut | Recherche dédiée (non faite) |
| QO-F9 | Statut juridique, au Bénin, de grilles séparées par genre | Juriste, APDP |

---

## 11. Lectures prioritaires avant toute publication

Ces travaux portent une conclusion du rapport mais n'ont été lus qu'en résumé, en extraits ou en partie. Par ordre de priorité :
1. Hjelkrem et al. 2022 [R-238] : le cadre le plus proche du cas béninois (90 jours imposés).
2. Kennedy et al. 2013 [R-239] : la seule comparaison de fenêtres de 6, 12 et 18 mois (extraits seulement).
3. Andreeva et Matuszyk 2019 [R-268] et Kelley et al. 2022 [R-269] : le biais de genre.
4. Rapport CGAP 2024 [R-276] : le seul travail africain sur le genre.
5. TrustPaper 2026 [R-253] et Adhatarao et Lauradoux 2021 [R-257] : l'empreinte d'émetteur (lectures partielles).
6. Ren et al. 2026 [R-254] : les faux qui conservent les soldes.
7. Ehrhardt et al. 2021 [R-274] : l'inférence des refusés.
8. Pluto et Tasche 2005 [R-277] : la calibration prudente au démarrage.
9. Khandker et al. 2017 [R-250] et FinRegLab 2020 [R-243] : la saisonnalité au Bangladesh et les pratiques de durée.

---

## 12. Sources utilisées

Détails (lien, date de consultation, vérification) dans la [bibliographie](../../REFERENCES.md). Nouvelles sources : R-237 à R-282, consultées le 24/11/2026. Sources réutilisées : R-194 et R-234 (consultées de nouveau le 24/11/2026) et R-100 (citée de la recherche précédente).

**Statut :** *pairs* = évalué par les pairs (revue ou conférence) ; *préprint* = non publié en revue ; *rapport* = institution ; *pratique* = vendeur, presse ou page commerciale.

| ID | Référence courte | Ce qu'elle appuie | Statut | Région | **Lecture** |
|---|---|---|---|---|---|
| [R-100] | Code du numérique du Bénin | Décision automatisée et droit à l'explication | texte légal | Afrique de l'Ouest | partielle (articles 389, 401, 407 et 437, recherche précédente) |
| [R-194] | Björkegren et Grissen, WBER 2020 | Fenêtre de 16 semaines, variables de périodicité | pairs (version arXiv lue) | hors Afrique | intégrale (version arXiv) |
| [R-234] | Cardei et al., 2026 | Diffusion tabulaire sous contraintes | préprint (présenté à ICAIF 2025 selon l'arXiv, non vérifié) | hors Afrique | résumé seul |
| [R-237] | Clements et al., 2020 | Hausse jusqu'à 12 mois, horizon de défaut | préprint | hors Afrique | intégrale |
| [R-238] | Hjelkrem et al., JRFM 2022 | 90 jours d'open banking pour de nouveaux clients | pairs | hors Afrique | **résumé seul** |
| [R-239] | Kennedy et al., ESWA 2013 | Fenêtres de 6, 12 et 18 mois en scoring comportemental | pairs | hors Afrique | **extraits seulement** (décrite par [R-241]) |
| [R-240] | Tobback et Martens, JRSS A 2019 | Gain mois par mois de 1 à 5 mois ; réseau de contreparties | pairs (version auteur lue) | hors Afrique | intégrale (valeurs des graphiques non lues) |
| [R-241] | Muñoz-Cancino et al., 2022 | Cible de plus de 90 jours ; hausse jusqu'à 6 mois | préprint | hors Afrique | intégrale |
| [R-242] | FinRegLab, 2019 | Jusqu'à 12 mois de flux examinés aux États-Unis | rapport | hors Afrique | extraits ciblés du texte intégral |
| [R-243] | FinRegLab, 2020 | 3 et 6 mois de relevés pour les petites entreprises | rapport | hors Afrique | **résumé seul** |
| [R-244] | Comité de Bâle, CRE36 | 5 ans de données de portefeuille | rapport (norme) | hors Afrique (norme internationale) | partielle (CRE36.80 à 36.84) |
| [R-245] | Batista et Vicente, REStat 2025 | Saisonnalité du mobile money rural | pairs (rapprochement avec la version de travail lue déduit du titre et des auteurs) | **autre Afrique** (Mozambique) | intégrale (version de travail) |
| [R-246] | Safaricom, FAQ KCB M-Pesa | 6 mois d'ancienneté M-Pesa | pratique | **autre Afrique** (Kenya) | **résumé seul** |
| [R-247] | Standard Chartered Kenya, SC Juza | 6 mois d'ancienneté M-Pesa | pratique | **autre Afrique** (Kenya) | **résumé seul** |
| [R-248] | Fink, Jack, Masiye, AER 2020 | Soudure, prêts saisonniers en Zambie | pairs (version de travail lue) | **autre Afrique** (Zambie) | intégrale (version de travail) |
| [R-249] | Field, Pande, Papp, Rigol, AER 2013 | Délai de grâce et défaut en Inde | pairs (version de travail lue) | hors Afrique | intégrale (version de travail) |
| [R-250] | Khandker, Samad, Badruddoza, 2017 | Saisonnalité de la finance rurale | rapport | hors Afrique | **résumé seul** |
| [R-251] | Martínez Tornés et al., ICDAR 2023 | Jeu de reçus falsifiés, vérification arithmétique | pairs | hors Afrique | intégrale |
| [R-252] | Millet et al., 2026 | Chaîne de contrôles PDF, faux positif | préprint | hors Afrique | intégrale |
| [R-253] | El Jakani et al., « TrustPaper », 2026 | Empreinte de l'émetteur | préprint | hors Afrique | partielle |
| [R-254] | Ren et al., 2026 | Faux conservant les soldes, relecture humaine | préprint | hors Afrique | **résumé seul** |
| [R-255] | Zhao et al., « DocForge-Bench », 2026 | Détecteurs génériques non fiables | préprint | hors Afrique | **résumé seul** |
| [R-256] | Cerasa, PLoS One 2022 | Benford en très petit échantillon | pairs | hors Afrique | intégrale |
| [R-257] | Adhatarao et Lauradoux, 2021 | Signature structurelle du producteur PDF | préprint | hors Afrique | partielle |
| [R-258] | Grobler, Makura, Venter, 2025 | Hachage : scellement par l'émetteur requis | préprint | **autre Afrique** (Afrique du Sud) | intégrale |
| [R-259] | Luo et al., ICDAR 2023 | Jeu d'images de texte falsifié | pairs | hors Afrique | **résumé seul** |
| [R-260] | ISACA Journal, 2011 | Benford : au moins 1 000 enregistrements | pratique (revue professionnelle) | hors Afrique | **extrait seul** |
| [R-261] | Inscribe, 2025 | Contrôles déclarés par un vendeur | pratique | hors Afrique | intégrale (page) |
| [R-262] | Tink, blog | Open banking contre la fraude | pratique | hors Afrique | **résumé seul** |
| [R-263] | CFPB, circulaire 2022-03 | Motifs spécifiques, validation des explications | rapport (régulateur) | hors Afrique | intégrale |
| [R-264] | BRI, FSI OP n° 24, 2025 | Limites des explications, compromis sous garde-fous | rapport | hors Afrique (norme internationale) | intégrale (par la vérification) |
| [R-265] | Bracke et al., Banque d'Angleterre 2019 | Cadre d'explication d'un modèle de défaut | rapport | hors Afrique | **résumé seul** |
| [R-266] | Ramon et al., 2021 | Préférences pour les formats d'explication | préprint | hors Afrique | intégrale |
| [R-267] | Kozodoi, Jacob, Lessmann, EJOR 2022 | Séparation, coût de l'équité | pairs | hors Afrique | intégrale |
| [R-268] | Andreeva et Matuszyk, JRSS A 2019 | Modèle « unisexe » défavorable aux femmes | pairs | hors Afrique | **résumé seul** |
| [R-269] | Kelley et al., MSOM 2022 | Exclure le genre ne neutralise pas le biais | pairs | pays non établi | **résumé seul** |
| [R-270] | Fuster et al., Journal of Finance 2022 | Flexibilité et écarts entre groupes | pairs | hors Afrique | intégrale (version de travail) |
| [R-271] | Kleinberg, Mullainathan, Raghavan, ITCS 2017 | Incompatibilité des critères d'équité | pairs (actes ; statut non revérifié ce jour) | théorique | intégrale (version arXiv) |
| [R-272] | Chouldechova, Big Data 2017 | Incompatibilité, parité prédictive | pairs (statut non revérifié ce jour) | hors Afrique | intégrale (version arXiv) |
| [R-273] | Kozodoi et al., EJOR 2025 | Biais d'échantillon, échantillon accordé au hasard | pairs | hors Afrique | intégrale (version arXiv) |
| [R-274] | Ehrhardt et al., J. Applied Statistics 2021 | Aucune méthode d'inférence ne domine | pairs | hors Afrique | **résumé seul** |
| [R-275] | Ehrhardt et al., 2019 (note) | Inférence des refusés non préconisée | préprint | hors Afrique | intégrale |
| [R-276] | CGAP, 2024 | Scoring intentionnel de genre | rapport | **autre Afrique** (Zambie) | **résumé seul** |
| [R-277] | Pluto et Tasche, 2005 | Probabilité de défaut prudente, faibles défauts | préprint | hors Afrique | **résumé seul** |
| [R-278] | Kiefer, J. Empirical Finance 2009 | A priori d'expert bayésien | pairs | hors Afrique | résumé et plan (version de travail) |
| [R-279] | Tasche, 2011 | Estimation bayésienne, faibles défauts | préprint | hors Afrique | **résumé seul** |
| [R-280] | Frontiers in AI, 2022 | Transfert et adaptation de domaine | pairs | hors Afrique | **résumé seul** |
| [R-281] | Xu et al., NeurIPS 2019 (CTGAN) | Le synthétique n'égale pas le réel | pairs (actes) | hors Afrique | intégrale |
| [R-282] | Mémoire NCI, 2025 | CTGAN reproduirait les biais | mémoire | région non précisée | **résumé seul** |

---

## 13. Dates de revérification

Seuils de la méthode : état de l'art en apprentissage automatique, 6 mois ; autre état de l'art, 12 mois ; pratiques, 24 mois ; travaux fondateurs, sans limite (20 ans retenus). Une date dépassée ne rend pas un article faux : elle signifie qu'il faut vérifier qu'aucun travail plus récent ne l'a dépassé.

| Affirmation clé | À revérifier le |
|---|---|
| Données synthétiques sous l'utilité réelle (CTGAN, 2019) | dépassé : chercher une évaluation récente sur données de crédit |
| Tobback et Martens ; retirer le genre ne suffit pas (2019) | dépassé |
| Clements et al. (2020) ; Muñoz-Cancino et al. (2022) : vérifier une publication en revue | dépassé |
| Coût de la séparation (Kozodoi 2022) ; Fuster et al. (2022) | dépassé |
| Benford en très petit échantillon (2022) ; Hjelkrem et al. (2022) | dépassé |
| Exigences des régulateurs sur les motifs (2022) | dépassé |
| Saisonnalité du mobile money (2025) ; biais d'échantillon (EJOR 2025) | dépassé depuis 2026 |
| Empreinte d'émetteur PDF (TrustPaper, 10/2026) | 01/04/2027 |
| Absence de comparaison de fenêtres (Q-13) | 01/05/2027 |
| Absence de profil saisonnier de référence | 01/11/2027 |
| Incompatibilité des critères d'équité (2017) | 2037 (résultat démontré) |

La revérification la plus ancienne date du 01/06/2020 (données synthétiques). Les deux absences centrales du rapport (Q-13 et saisonnalité de référence) sont à revérifier en 2027.

---

## 14. Termes proposés pour le glossaire

À ajouter au [glossaire](../../GLOSSAIRE.md) après validation par Daniela. Le glossaire n'a pas été modifié.

| Terme | Définition proposée | Sens à distinguer | Source |
|---|---|---|---|
| Fenêtre d'observation | Période **avant** la date de décision sur laquelle on calcule les variables (ici, 90 jours de relevé) | Certains auteurs l'appellent « fenêtre de performance » : vérifier le sens dans chaque article | [R-239], [R-241] |
| Fenêtre de résultat | Période **après** la décision pendant laquelle on observe si le défaut survient | Notre cible : plus de 90 jours d'impayé pendant la vie du crédit | [R-241] |
| Scoring comportemental | Évaluation d'un client déjà en portefeuille à partir de son comportement de remboursement | À distinguer du scoring d'octroi ; une étude de scoring comportemental ne se transpose pas directement à l'octroi | [R-239], [R-241] |
| Courbe d'apprentissage (de durée) | Performance mesurée en ajoutant un mois d'historique après l'autre | Outil recommandé pour juger si la fenêtre suffit | [R-240] |
| Soudure | Période avant la récolte où les réserves des ménages agricoles s'épuisent | Zambie : janvier à mars ; calendrier béninois à établir | [R-248], [R-245] |
| Saisonnalité de référence | Profil saisonnier type d'un secteur ou d'un métier, auquel comparer une fenêtre courte individuelle | **Proposition du projet**, absente de la littérature trouvée | |
| Inférence des refusés | Méthodes qui tentent de reconstituer l'issue qu'auraient eue les dossiers refusés | Gains faibles selon deux équipes | [R-273], [R-274] |
| Biais de sélection (d'échantillon) | Un modèle appris sur les seuls dossiers acceptés ne représente pas l'ensemble des demandeurs | Se corrige mieux à l'évaluation qu'à l'entraînement | [R-273] |
| Échantillon accordé au hasard | Petite part de demandes accordées au hasard, sans filtre du score, pour mesurer sans biais ; son taux de défaut est plus élevé | Question commerciale et éthique à discuter avec la banque | [R-273] |
| Séparation | Critère d'équité : taux de faux positifs et de faux négatifs égaux entre groupes (« equalized odds ») | À distinguer de l'indépendance (taux d'acceptation égaux) et de la suffisance (valeur prédictive égale entre groupes) ; l'« égalité des chances » au sens strict ne porte que sur les faux négatifs | [R-267] |
| Incompatibilité des critères d'équité | Quand les taux de défaut diffèrent entre groupes, un score ne peut pas être à la fois calibré par groupe et équilibré pour les positifs et les négatifs (Kleinberg), ni avoir à la fois une parité prédictive et des taux de faux positifs et de faux négatifs égaux (Chouldechova), sauf prédiction parfaite | Résultat démontré ; une satisfaction approchée reste possible | [R-271], [R-272] |
| Explication a posteriori | Explication calculée après coup sur un modèle complexe (SHAP, LIME) ; approximation dont l'exactitude doit être validée | À distinguer d'un modèle intrinsèquement lisible (grille de score) | [R-263], [R-264] |
| Motifs de refus | Raisons spécifiques et exactes données au demandeur refusé | Cocher le motif « le plus proche » d'une liste ne suffit pas | [R-263] |
| Empreinte de l'émetteur | Profil structurel des PDF authentiques d'un émetteur (producteur, polices, révisions), auquel on compare un document reçu | Ne fait qu'élever le coût pour un faussaire qui imite le profil ; ne couvre pas celui qui a accès à la chaîne de l'émetteur | [R-253], [R-257] |
| Loi de Benford | Distribution attendue des premiers chiffres de certains montants, utilisée pour repérer des fraudes | Peu puissante en très petit échantillon (testé à n = 20) ; une source professionnelle recommande au moins 1 000 enregistrements ; un écart ne prouve pas la fraude | [R-256], [R-260] |
| Entraîner sur synthétique, tester sur réel | Mesure de l'utilité de données synthétiques | Exige des données réelles de la population cible | [R-281] |
| Portefeuille à faible nombre de défauts | Portefeuille où les défauts observés sont trop rares pour une estimation directe de la probabilité de défaut | Méthodes de calibration prudente ; ne remplacent pas un classement | [R-277], [R-278] |
| Préprint | Article diffusé sans évaluation par les pairs (arXiv, SSRN) | Ne vaut pas publication | |

---

## 15. Ce que cela implique pour la P5

Chaque choix ci-dessous traduit un résultat de la revue. Son niveau d'appui est indiqué. Aucun ne repose sur un chiffre transposé d'une étude étrangère.

### 15.1 Fenêtre et données

1. **Construire les variables sur les 90 jours du relevé, et les décliner sur 30 et 60 jours.** Les sous-fenêtres sont déjà contenues dans l'export. On mesure ainsi la courbe d'apprentissage 30, 60, 90 jours sur les données du pilote, comme le recommandent Tobback et Martens [R-240]. Interprétation (déduit) : si le gain de 60 à 90 jours reste fort, la fenêtre de 90 jours est probablement insuffisante. Ce choix ne coûte rien, et c'est la réponse à Q-13 que le projet peut produire immédiatement.
2. **Demander un nouveau relevé à chaque échéance ou à chaque renouvellement.** Les relevés successifs se cumulent et reconstituent un historique de 6 à 12 mois chez les clients suivis (déduit). C'est la seconde réponse à Q-13, à plus long terme (QO-F2).
3. **Combiner le relevé avec le rapport du bureau de crédit et les données de la banque**, plutôt que de le substituer à eux. En Norvège, un modèle combiné surpasse le modèle classique pour les nouveaux clients [R-238] (résumé seul) ; l'application au bureau de crédit béninois est déduite.
4. **Garder deux cibles** : la cible réglementaire (plus de 90 jours, par crédit, D-018) et l'alerte à 30 jours, qui se constate plus tôt et permet un premier contrôle avant que les défauts à 90 jours soient observés (déduit, sans source). Attention : une cible de substitution ne prédit pas la même chose, et ce rapport juge lui-même non transposables les études à cible différente. L'alerte à 30 jours ne doit donc jamais servir seule à valider le modèle.

### 15.2 Saisonnalité

5. **Ajouter le mois de la demande et le secteur d'activité déclaré comme variables**, et **valider le modèle hors période sur au moins un cycle annuel complet** (test out-of-time déjà prévu en P5). Une validation sur une seule saison masquerait le biais saisonnier (déduit de [R-245], [R-248]).
6. **Prototyper la saisonnalité de référence comme une contribution possiblement originale** (son absence dans la littérature n'est qu'un indice). Profils par secteur, construits à partir des agrégats mensuels de l'opérateur et des relevés du pilote, servant à deux usages :
   - **normaliser** les variables d'un client par rapport à son secteur et au mois ;
   - **expliquer** à l'analyste (« activité basse pour un commerçant en novembre, conforme au profil du secteur »).

   À présenter comme une proposition, avec mesure de son apport.

### 15.3 Variables

7. **Variables candidates, à tester et non à présumer.**
   - **Régularité et périodicité des entrées** ; **tendance** des entrées sur la fenêtre ; **variabilité** ; ratio sorties sur entrées ; jours sans activité ; solde après opération (moyen, minimal) ; part des frais ; diversité des contreparties.
   - Les trois premières sont inspirées par analogie d'un résultat lu sur l'usage du téléphone, avec un défaut à 15 jours [R-194] (déduit). Les autres n'ont aucun classement publié.
   - **Ne pas reproduire l'approche par réseau de contreparties** [R-240] : elle suppose de connaître le défaut des contreparties, et le relevé contient des noms de tiers qu'il faut écarter (encadré du 23/11).

### 15.4 Authenticité, dans la chaîne de données

8. **Une chaîne de contrôles en quatre couches avant tout calcul de score**, chacune produisant un motif lisible par l'analyste :
   1. empreinte de l'émetteur (structure du PDF comparée à un corpus de relevés MTN authentiques, par version du générateur) [R-253], [R-257] ;
   2. cohérence arithmétique des soldes et des frais selon le barème ;
   3. correspondance du titulaire avec la pièce d'identité du dossier ;
   4. signalement pour recoupement auprès de l'opérateur des dossiers douteux ou de montant élevé.

   **Pas de loi de Benford au niveau d'un relevé** [R-256].
9. **Mesurer soi-même les taux de détection** sur un corpus construit par le projet : relevés authentiques de volontaires, et faux fabriqués par une équipe interne avec plusieurs niveaux de sophistication. Aucune source ne fournit de taux applicable. Ce jeu de données serait en lui-même une contribution publiable.

### 15.5 Modèles, équité, explication

10. **Modèle de référence : une grille de score lisible** (régression logistique discrétisée), dont les motifs sont exacts par construction (déduit ; [R-263] exige des motifs exacts). **Challenger** : un modèle plus flexible, dont l'apport est mesuré, et dont on valide les explications a posteriori par rapport au modèle. Son effet sur les écarts entre groupes est mesuré, puisque la flexibilité les crée [R-270].
11. **Genre : le conserver pour mesurer ; l'écarter des variables de décision, sous réserve d'un avis juridique** (choix du projet, déduit : [R-269] et [R-276] suggèrent que son usage explicite peut réduire la discrimination).
    - Calculer les taux de faux positifs et de faux négatifs par genre (critère de séparation, choisi et écrit) [R-267].
    - Accepter que, les taux de défaut différant entre hommes et femmes, la calibration par groupe et l'égalité des taux d'erreur ne puissent pas être atteintes exactement en même temps [R-271], [R-272].
    - Rechercher les variables qui reconstituent le genre [R-268], [R-269].
    - Comparer l'équité de la V2 à celle de la V1 sur le même critère.
12. **Explication au client** : environ six motifs précis plutôt qu'agrégés. Pour un refus, aucun format (facteurs ou contrefactuel) n'est préféré, et seuls trois et six facteurs ont été testés. Il s'agit de préférences d'un panel américain, à tester auprès d'emprunteurs béninois [R-266] (axe D).

### 15.6 Peu de données et évaluation

13. **Démarrer par une grille d'expert** construite avec les analystes, et calibrer ses niveaux de risque avec une méthode prudente pour faibles défauts [R-277], [R-278]. Réserve : ces méthodes visent des portefeuilles à faible nombre de défauts, pas un produit sans aucun historique. La remplacer par une grille apprise dès qu'assez de défauts sont observés. Aucune source n'évalue la construction d'une grille d'expert : c'est un choix de pratique, à documenter.
14. **Évaluer honnêtement plutôt que reconstituer les refusés** [R-273] :
    - conserver les données des refusés, avec l'avis de l'APDP ;
    - enregistrer les dérogations des analystes (D-019) ;
    - proposer à la banque partenaire une petite part de demandes accordées au hasard, sans filtre du score, qui servira de référence non biaisée. Son taux de défaut sera plus élevé : dans l'étude espagnole, 66 % de mauvais payeurs contre 39 % chez les acceptés [R-273]. C'est une décision commerciale et éthique pour la banque.
15. **Données synthétiques réservées au démonstrateur et aux tests de la chaîne**, jamais à l'affichage d'une performance [R-281]. Toute performance annoncée doit venir de données réelles du pilote.
