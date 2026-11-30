# RT-F1-1 : contre-expertise (red team) sur la fenêtre de 90 jours de mobile money

## En-tête

- **Volet** : F1, red team. Conclusion attaquée : « 90 jours d'historique de mobile money exporté par le client suffisent pour décider l'octroi d'un petit crédit à échéances au Bénin, cible = impayé > 90 jours. »
- **Date** : 2026-11-24
- **Requêtes lancées** :
  1. API Semantic Scholar « credit scoring transaction history length observation window » (échec : HTTP 429)
  2. WebSearch (extended) « credit scoring transaction data length of history window performance AUC months »
  3. WebSearch « Basel CRE36 retail PD "at least five years" historical observation period »
  4. WebSearch « bank loan requirements "6 months" M-Pesa statement Kenya »
  5. WebSearch (extended) « seasonality mobile money transactions agricultural harvest lean season Africa study »
- **Documents lus** : Muñoz-Cancino et al. 2022 (texte intégral converti depuis le PDF arXiv) ; Tobback & Martens 2019 (page éditeur OUP, via l'outil de synthèse : tableaux non vus) ; Basel Framework CRE36 (texte intégral, paragraphes 36.80 à 36.84) ; Batista & Vicente 2019 (texte intégral converti depuis le PDF).
- **Échecs d'accès** : API Semantic Scholar (429) ; page HTML CRE36 de la BIS (contenu non rendu, contourné par le PDF) ; PDF arXiv et PDF BIS illisibles par l'outil de lecture web (contournés par conversion `pdftotext`).
- **Budget** : 21 appels d'outils (20 de recherche et lecture, plus l'écriture de ce fichier : dépassement d'un appel). Conséquence : la piste « manipulation avant demande » n'a **pas** été cherchée (voir « Cherché sans trouver »).
- **Remarque de méthode** : le résumé automatique du moteur de recherche attribuait à Batista & Vicente des « pics après la récolte ». Le texte dit autre chose (voir fiche 5). Seul le texte original a été retenu.

---

## Fiches

### Fiche 1 : la performance augmente avec l'historique jusqu'à environ 6 mois (cible 90 jours)

- `reference` : Muñoz-Cancino R., Bravo C., Ríos S. A., Graña M. (2022). *On the dynamics of credit history and social interaction features, and their impact on creditworthiness assessment performance*. Préprint arXiv:2204.06122.
- `statut` : préprint. Publication ultérieure en revue **non vérifiée** dans cette recherche (API Semantic Scholar indisponible).
- `lien` : https://arxiv.org/abs/2204.06122
- `lecture` : **intégrale** (méthode et résultats lus). Les valeurs exactes par mois ne sont qu'en figures, illisibles après conversion : seuls les chiffres cités dans le texte sont repris.
- `region` : **hors Afrique** (« une banque latino-américaine » non nommée ; auteurs affiliés au Chili).
- `echantillon` : 97 044 clients (particuliers et entreprises) ayant obtenu leur premier prêt entre janvier et décembre 2018, suivis jusqu'en décembre 2019. Douze jeux de données, un par mois écoulé depuis l'octroi (1 à 12 mois).
- `donnees` : historique de crédit et de remboursement bancaire (décomposition mensuelle de la dette par type et par tranche de jours de retard), plus des variables de réseau social. **Ce ne sont pas des transactions de mobile money** : c'est l'historique de remboursement après l'octroi (scoring comportemental).
- `definition_defaut` : « plus de 90 jours de retard dans les 12 mois suivant le moment de l'observation ». Les emprunteurs déjà à plus de 90 jours de retard au moment de l'observation sont exclus.
- `resultats` : « le pouvoir discriminant augmente avec l'historique de crédit de l'emprunteur, et cette hausse se fait à un rythme décroissant ». La hausse « cesse d'être statistiquement significative de façon régulière après six mois ». Entreprises : forte hausse au 2e mois, « plus de 25 % en KS et 10 % en AUC », puis gains mineurs. Particuliers : hausses « plus faibles mais régulières pendant les six premiers mois ». Les auteurs proposent une fenêtre de performance de **6 mois**, contre les 12 mois recommandés par Thomas (2000), Liu (2001) et Kennedy et al. (2013). Mesures : AUC et KS.
- `solidite` : **proposition d'auteur non répliquée** (une équipe, une banque). Le texte rapporte que Kennedy et al. (2013) trouvent le meilleur résultat à 12 mois sur des fenêtres de 6, 12 et 18 mois : c'est une seconde équipe sur la même question, mais avec un autre optimum et non lue ici.
- `consulte` : 2026-11-24

### Fiche 2 : comparaison de fenêtres de 6, 12 et 18 mois (rapportée, non lue)

- `reference` : Kennedy K., Mac Namee B., Delany S. J., O'Sullivan M., Watson N. (2013). *A window of opportunity: Assessing behavioural scoring*. Expert Systems with Applications. (Auteurs : à vérifier, cités de mémoire. Titre et revue vus dans les résultats de recherche.)
- `statut` : évalué par les pairs (revue).
- `lien` : https://www.sciencedirect.com/science/article/abs/pii/S0957417412010135
- `lecture` : **non lue**. Contenu connu uniquement par la citation qu'en fait la fiche 1.
- `region` : non vérifiée.
- `echantillon` : non vérifié.
- `donnees` : historique de comportement de compte (scoring comportemental).
- `definition_defaut` : non précisée (non lue).
- `resultats` (selon la fiche 1) : fenêtres de 6, 12 et 18 mois comparées. Meilleure performance avec **12 mois**, mais seulement pour des fenêtres de résultat courtes. Pour des fenêtres de résultat plus longues, il est « plus difficile de trouver une fenêtre optimale ».
- `solidite` : **proposition d'auteur non répliquée**, et rapportée de seconde main.
- `consulte` : 2026-11-24 (page de résultat de recherche seulement)

### Fiche 3 : transactions de compte courant, gain à chaque mois ajouté jusqu'à 5 mois

- `reference` : Tobback E., Martens D. (2019). *Retail credit scoring using fine-grained payment data*. Journal of the Royal Statistical Society, Series A, 182(4), 1227 et suivantes.
- `statut` : évalué par les pairs (revue).
- `lien` : https://doi.org/10.1111/rssa.12469
- `lecture` : **partielle** : page éditeur lue par un outil de synthèse. Méthode et conclusions obtenues, **tableaux et valeurs d'AUC par mois non vus**. À traiter comme un résumé.
- `region` : **hors Afrique** (« grande banque commerciale européenne », pays non précisé).
- `echantillon` : 2,6 millions de clients, 183 millions de transactions, août à décembre 2014 (5 mois).
- `donnees` : transactions de compte courant (paiements par carte en point de vente et virements électroniques), transformées en réseau client-commerçant.
- `definition_defaut` : prêts entrés en défaut en 2015. **Seuil de retard non extrait.**
- `resultats` : selon la synthèse de l'article, « la performance augmente avec chaque mois supplémentaire de transactions ajouté aux variables, la plus forte hausse se situant au début, entre 1 et 2 mois ». La courbe s'aplatit vers 4 à 5 mois. La fenêtre maximale testée est de 5 mois : l'article ne dit rien au-delà.
- `solidite` : **proposition d'auteur non répliquée** sur ce point précis. Elle va dans le même sens que la fiche 1 (rendements décroissants, plateau entre 4 et 6 mois), mais avec d'autres données et une autre cible.
- `consulte` : 2026-11-24

### Fiche 4 : la norme de Bâle sur la longueur des données de calibrage de la PD

- `reference` : Comité de Bâle sur le contrôle bancaire, *Basel Framework*, chapitre CRE36 « IRB approach: minimum requirements to use IRB approach », paragraphes 36.80, 36.83 et 36.84.
- `statut` : rapport d'institution (norme prudentielle BCBS/BRI).
- `lien` : https://www.bis.org/committees/bcbs/basel-framework/81373/chapter-no-footnotes.pdf
- `lecture` : **intégrale** pour les paragraphes cités.
- `region` : **hors Afrique** (norme internationale).
- `echantillon` : sans objet.
- `donnees` : sans objet.
- `definition_defaut` : sans objet ici (défini ailleurs dans CRE36).
- `resultats` : CRE36.80 (entreprises et assimilés) : la période d'observation historique utilisée pour estimer la PD « doit être d'au moins cinq ans pour au moins une source ». CRE36.83 (clientèle de détail) : la période « doit être d'au moins cinq ans ». CRE36.84 : pour certaines expositions de détail, les effets de maturation (« seasoning ») peuvent « culminer plusieurs années après l'octroi ». Les banques sont encouragées à relever leurs PD pour en tenir compte, « afin d'éviter les à-coups liés à des horizons de PD courts ».
- `solidite` : norme établie. **Portée limitée** : elle porte sur l'historique de défauts du **portefeuille**, qui sert à calibrer la PD. Elle ne fixe pas la longueur de l'historique individuel du demandeur. Elle vise l'approche IRB, et je n'ai **pas vérifié** que les banques béninoises (réglementation UMOA/BCEAO) y sont soumises.
- `consulte` : 2026-11-24

### Fiche 5 : saisonnalité des flux de mobile money en milieu rural

- `reference` : Batista C., Vicente P. C. (2019). *Is Mobile Money Changing Rural Africa? Evidence from a Field Experiment*. Document de travail, version préliminaire de décembre 2019, présenté à la conférence AEA 2020.
- `statut` : préprint (document de travail). Publication ultérieure en revue non vérifiée.
- `lien` : https://www.aeaweb.org/conference/2020/preliminary/paper/Kt77f7fk
- `lecture` : **intégrale** (passages méthode et adoption lus).
- `region` : **autre Afrique** (sud du Mozambique, provinces de Maputo, Gaza et Inhambane).
- `echantillon` : 102 zones de dénombrement rurales (51 traitées, tirées au sort) ; données administratives de l'opérateur Carteira Móvel de juillet 2012 à juin 2015.
- `donnees` : transactions de mobile money (données administratives de l'opérateur) et enquêtes auprès des ménages.
- `definition_defaut` : sans objet (pas d'étude de crédit).
- `resultats` : sur la valeur totale des transactions de juillet 2012 à juin 2015, « pas de tendance claire dans le temps, mais deux régularités ». Première régularité : l'usage « tend à augmenter pendant les mois pluvieux de soudure, de décembre à février ». Deuxième régularité : des pics apparaissent dans les mois qui suivent les enquêtes, quand le support client devient plus présent. L'usage moyen baisse de 6,5 transactions par personne la première année à 3,2 la troisième. Donc : les flux de mobile money suivent un **cycle saisonnier**, et ils réagissent aussi à des événements non économiques (contact avec le support).
- `solidite` : **proposition d'auteur non répliquée** pour le constat saisonnier : c'est un constat descriptif, issu d'un seul pays et d'une zone rurale, pas du Bénin.
- `consulte` : 2026-11-24

### Fiche 6 : la pratique au Kenya, 6 mois d'historique M-Pesa

- `reference` : pages produit et prêt de KCB M-Pesa (KCB/Safaricom), Standard Chartered SC Juza, M-Shwari, et des pages de conditions de prêt (comté de Laikipia, Watu Africa) ; article de presse Standard Media sur l'analyse des flux de trésorerie des PME.
- `statut` : **pratique industrielle** (pages commerciales et presse).
- `lien` : https://safaricom.co.ke/media-center-landing/frequently-asked-questions/kcb-m-pesa ; https://sc.com/ke/loans/sc-juza ; https://laikipia.go.ke/basic_content.php?web=26 ; https://www.standardmedia.co.ke/branding-voice/article/2001561376/cash-flow-not-collateral-what-kenyan-banks-want-from-small-businesses
- `lecture` : **résumé seul** (extraits des résultats de recherche, pages non ouvertes).
- `region` : **autre Afrique** (Kenya).
- `echantillon` : sans objet.
- `donnees` : sans objet.
- `definition_defaut` : sans objet.
- `resultats` : selon les extraits, KCB M-Pesa, M-Shwari et SC Juza exigent un compte M-Pesa **actif depuis au moins 6 mois**. Des dossiers de prêt individuel demandent « 6 mois de relevés bancaires ou M-Pesa », comme le crédit immobilier classique.
- `solidite` : pratique observée chez plusieurs acteurs, mais **non lue en source primaire**. Une exigence d'ancienneté du compte n'est pas une preuve empirique que 6 mois valent mieux que 3 : elle peut aussi servir à lutter contre la fraude.
- `consulte` : 2026-11-24

---

## Affirmations clés

1. **Dans la seule étude trouvée qui fait varier la longueur d'historique avec une cible de 90 jours de retard sur 12 mois, la performance continue d'augmenter jusqu'à environ 6 mois chez les particuliers, puis se stabilise.** Niveau : **prouvé** (fiche 1). Limite forte : il s'agit d'un historique de remboursement après l'octroi, pas de transactions de mobile money avant la demande.
2. **Sur des transactions de compte courant, chaque mois ajouté améliore la performance jusqu'à 5 mois, avec des rendements décroissants (le plus gros gain entre 1 et 2 mois).** Niveau : **indice** (fiche 3, lecture partielle, chiffres non vus).
3. **Les deux études convergent vers des rendements décroissants : l'essentiel du gain vient dans les premiers mois.** Niveau : **prouvé** pour la fiche 1, **indice** pour la fiche 3. C'est l'argument qui **empêche** de dire que 90 jours sont inutilisables.
4. **Aucune étude retrouvée ne compare directement 3, 6 et 12 mois de mobile money pour un scoring d'octroi.** Niveau : constat de recherche (voir « Cherché sans trouver »). La conclusion attaquée n'a donc pas de preuve directe pour elle, mais pas non plus contre elle.
5. **Les flux de mobile money ont un cycle saisonnier dans au moins un contexte rural africain (hausse en saison de soudure, de décembre à février, au Mozambique).** Niveau : **prouvé** (fiche 5), avec une seule étude, hors Bénin.
6. **Une fenêtre de 90 jours couvre au plus une saison. Un revenu agricole ou commercial saisonnier peut donc paraître surévalué ou sous-évalué selon le mois de la demande, alors que le crédit se rembourse sur toute l'année.** Niveau : **déduit** (fiches 5 et 1). Aucune mesure de ce biais sur des données de crédit n'a été trouvée.
7. **Au Kenya, la norme commerciale pour le crédit adossé au mobile money est de 6 mois d'ancienneté ou de relevés, pas 3.** Niveau : **indice** (fiche 6, extraits seulement).
8. **La norme de Bâle exige au moins 5 ans de données de portefeuille pour calibrer la PD, et note que le risque de détail peut culminer plusieurs années après l'octroi.** Niveau : **prouvé** (fiche 4). Cela ne règle pas la question de l'historique individuel. En revanche, cela rappelle qu'un modèle construit sur peu de cohortes de défaut aura une PD calibrée de façon fragile, quelle que soit la fenêtre des variables (**déduit**).
9. **La cible (plus de 90 jours de retard pendant la vie du crédit) se constate des mois après l'octroi. Dans la fiche 1, la valeur de l'historique se stabilise à 6 mois pour une fenêtre de résultat de 12 mois, et Kennedy et al. (fiche 2) signalent que l'optimum devient plus difficile à trouver quand la fenêtre de résultat s'allonge.** Niveau : **prouvé** pour la fiche 1, **indice** pour la fiche 2 (de seconde main).

---

## Pistes à suivre

- Kennedy et al. (2013, *Expert Systems with Applications*) : lire le texte. C'est la seule comparaison 6/12/18 mois repérée.
- Djeundje et al. (2021), cité par la fiche 1 sur la « période suffisante » en scoring comportemental (référence exacte à retrouver dans la bibliographie de la fiche 1).
- Statut de publication de Muñoz-Cancino et al. (2022) : vérifier sur Semantic Scholar (l'API a renvoyé une erreur 429).
- Tobback & Martens (2019) : récupérer les valeurs d'AUC mois par mois (version auteur ou dépôt KU Leuven / Université d'Anvers).
- Björkegren & Grissen (2020, *World Bank Economic Review*), sur les données de téléphonie et le remboursement : vérifier la durée d'historique utilisée et s'ils testent plusieurs fenêtres. Référence citée de mémoire, non vérifiée ici.
- Travaux sur la **manipulation stratégique** des scores fondés sur le téléphone ou le mobile money (par exemple Björkegren, Blumenstock et Knight, « manipulation-proof machine learning », référence de mémoire, **non vérifiée**). Non cherchés faute de budget.
- FinRegLab (2019) sur le « cash-flow underwriting » aux États-Unis : nombre de mois de relevés utilisés par les prêteurs. Non cherché.
- Étude de la saisonnalité des revenus et des flux de mobile money **en Afrique de l'Ouest** (soudure, campagne du coton, Tabaski, rentrée scolaire), idéalement au Bénin, sur des données d'opérateur (MTN MoMo, Moov Money).
- Réglementation UMOA/BCEAO : approche standard ou IRB pour les banques béninoises, et exigences sur les données des modèles de notation.

---

## Cherché sans trouver

- **Étude comparant 3, 6 et 12 mois de transactions de mobile money pour un scoring d'octroi** : rien trouvé avec la requête large sur la longueur d'historique (requête 2). Les deux études qui font varier la fenêtre portent sur l'historique de remboursement (fiche 1) et sur des transactions de compte courant européennes, avec 5 mois au maximum (fiche 3). Aucune ne porte sur l'Afrique de l'Ouest.
- **Saisonnalité des flux de mobile money en Afrique de l'Ouest** : la requête 5 n'a rendu aucun travail ouest-africain. La seule source lue est mozambicaine (fiche 5). Le « pic après la récolte » annoncé par le résumé du moteur de recherche est **faux** au regard du texte.
- **Mesure du biais d'une fenêtre de 3 mois sur l'estimation du revenu ou de la volatilité** (instabilité des statistiques sur peu d'observations) : pas de requête dédiée faute de budget. Rien d'établi ici.
- **Manipulation du comportement avant la demande (« window dressing »)** : **non cherché** (budget épuisé). L'argument reste une hypothèse non sourcée.
- **Norme BCEAO sur la durée d'historique** : non cherchée.

---

## Verdict

**La conclusion est affaiblie, pas renversée.**

**Argument contraire le plus fort.** La seule étude trouvée qui mesure l'effet de la durée d'historique avec exactement la même cible (plus de 90 jours de retard, sur 12 mois) montre que les particuliers gagnent régulièrement en pouvoir discriminant pendant les **six premiers mois** d'historique. Les gains ne cessent d'être significatifs qu'après 6 mois (Muñoz-Cancino et al., 2022, fiche 1). Sur des données de transactions de compte courant, Tobback & Martens (2019, fiche 3) trouvent que chaque mois ajouté améliore la performance jusqu'à la limite testée de 5 mois. Une fenêtre de 3 mois se situe donc **avant le plateau** dans les deux cas. S'y ajoutent deux éléments. D'une part, les flux de mobile money suivent un cycle saisonnier (Batista & Vicente, 2019, fiche 5). D'autre part, au Kenya, la norme de marché pour le crédit adossé au mobile money est de 6 mois (fiche 6, pratique industrielle). Une fenêtre de 90 jours peut donc mal représenter un revenu annuel saisonnier, alors que le crédit se rembourse sur plusieurs saisons.

**Pourquoi ce n'est pas renversé.**
1. Les deux études empiriques montrent des **rendements décroissants** : le plus gros gain arrive dans les un ou deux premiers mois. Trois mois apportent donc une part importante de l'information.
2. Aucune étude ne porte sur des exports de mobile money, en Afrique de l'Ouest, pour un scoring d'octroi.
3. L'exigence de Bâle (5 ans) porte sur le calibrage du portefeuille, pas sur l'historique du demandeur.

**Conditions étroites sous lesquelles 90 jours pourraient tenir (déduit, à tester)** :
- montants et durées courts, avec des plafonds qui montent par paliers selon le remboursement observé ;
- contrôle de la saisonnalité, par exemple avec le mois de la demande en variable ou une comparaison entre secteurs d'activité ;
- validation hors temps sur des cohortes couvrant au moins un cycle annuel complet ;
- comparaison empirique, sur les données du pilote, entre 3 mois et des fenêtres plus longues, dès que les clients peuvent les exporter.

Sans cette comparaison, l'affirmation « 90 jours suffisent » reste une hypothèse de travail, pas un résultat.
