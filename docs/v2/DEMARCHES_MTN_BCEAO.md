# Démarches auprès de MTN et de la BCEAO

**Fichier de travail**, créé le 30/11/2026. Il n'est pas un livrable du projet : une fois les démarches abouties, ses résultats seront reportés dans la fiche de suivi et dans les rapports concernés, et ce fichier pourra être supprimé.

**Objectif de la semaine :** boucler MTN et la BCEAO. Les quatre autres destinataires suivront selon les réponses obtenues.

---

## 1. Suivi

| # | Destinataire | Canal | Envoyé le | Réponse | Ce que ça tranche |
|---|---|---|---|---|---|
| 1a | **MTN MoMo**, appui à l'idée existante | Communauté développeurs, sujet « Read-only Mobile Money account transaction history API » | **02/12/2026** | | Concentre la demande au lieu de la disperser |
| 1b | **MTN MoMo**, question sur l'authenticité | Communauté développeurs, catégorie MoMo API Production Q&A, étiquettes MoMoAPI, KYC, Security | **02/12/2026** | | La seule question réellement nouvelle : peut-on vérifier qu'un relevé PDF est authentique | Lecture d'historique avec consentement, profondeur au-delà de 90 jours, vérification d'authenticité d'un relevé |
| 2 | **BCEAO** | Formulaire en ligne du site officiel | **02/12/2026, accusé de réception affiché** | | Agrégateurs enregistrés, portée de l'obligation d'interface, normes techniques |
| 3 | ANIP | À définir | | | Une banque peut-elle utiliser le service de vérification d'identité, à quelles conditions et à quel tarif (Q-12) |
| 4 | Creditinfo West Africa | À définir | | | Rapport accessible par interface ? Un prestataire de la banque peut-il le traiter ? |
| 5 | BCEAO, bac à sable (LIF) | À définir | | | Calendrier des appels à candidatures (Q-02) |
| 6 | APDP | À définir | | | Formalité préalable pour traiter des relevés apportés par le client |

**Règle :** une absence de réponse au bout de trois semaines est un résultat. L'inscrire dans la colonne « Réponse » et dans la fiche de suivi.

---

## 2. MTN, portail développeurs

**Site officiel confirmé le 30/11/2026 :** `momodeveloper.mtn.com`. L'inscription et le bac à sable sont gratuits, et le Bénin fait partie des pays couverts. Le parcours complet mène à un compte professionnel avec vérification d'identité et signature de contrat, mais ce n'est pas nécessaire à ce stade.

### Compte créé le 02/12/2026

Le formulaire avait semblé tourner en boucle, mais l'inscription avait abouti. Accès confirmé au portail.

### Constat établi le 02/12/2026 depuis la section Products

Les quatre produits proposés sont exclusivement des produits de paiement :

| Produit | Fonction |
|---|---|
| Collection Widget | Encaissement sur un site web par USSD ou code QR |
| Collections | Encaissement depuis le portefeuille MoMo d'un client vers un compte professionnel |
| Disbursements | Versements groupés, paiements entre entreprises, salaires |
| Remittances | Transferts transfrontaliers |

Le sommaire de la documentation (Introduction, Getting Started, API User & API Key Management, Use Cases, Sandbox Use Cases, Common Error Codes, Callback, Brand Guidelines) ne comporte aucune rubrique d'historique ou de relevé.

**Vérifications complémentaires du 02/12/2026, qui confirment le constat par trois chemins :**

1. **Section Products** : quatre produits, tous de paiement.
2. **Sommaire de la documentation** : aucune rubrique d'historique ou de relevé.
3. **Foire aux questions** (10 questions) : exclusivement techniques (authentification, rappel d'URL, codes d'erreur, support, mise en production). Rien sur l'historique ni sur les relevés.

**Deux détails relevés au passage.**
- Les catégories « Get Consent » et « Identify » du pied de page renvoient vers une page de produits **vide** (« No products found »). Ce sont des intitulés commerciaux sans produit rattaché, au moins pour ce compte et ce pays.
- La question 8 de la foire aux questions cite les familles de codes d'erreur : Common, **Preapproval**, RequestToPay, Transfer et **Validate Account Holder**. Deux interfaces existent donc bien, sans figurer dans la liste des produits : un mécanisme de **pré-approbation** (une forme de consentement du client) et une **validation du titulaire d'un compte**. Aucune ne donne accès à un historique, mais la pré-approbation mérite d'être creusée pour la voie du consentement.

**Conséquence :** l'absence d'interface permettant à un tiers de lire l'historique d'un client est un fait établi depuis la source officielle, vérifié par trois chemins indépendants, et non plus une absence constatée sur le web.

### Demande déjà formulée par d'autres, et restée sans réponse (constat du 02/12/2026)

La recherche dans la communauté officielle des développeurs MoMo a fait apparaître **deux sujets antérieurs qui posent exactement la même question**, tous deux sans réponse de MTN.

| Sujet | Type | Date | Réponses | Vues | Contenu |
|---|---|---|---|---|---|
| « Read-only Mobile Money account transaction history API » | Idée | il y a 4 mois | 1, de l'auteur lui-même | 15 | Demande une interface en lecture seule donnant les transactions entrantes et sortantes, la date, l'identifiant, le montant, les frais, le statut, le solde courant, **le solde après chaque opération**, le type et la contrepartie, avec pagination et filtrage. Accès soumis à l'autorisation explicite du titulaire, sans jamais recevoir son code secret |
| « APIs for transaction history » | Question, groupe MoMo Uganda Developers | il y a 8 mois | **0** | 176 | « Does the momo platform have an api for transaction history where a user can give consent to a third party app to analyze their spending behaviour, similar to how the loan apps like MoKash do it, where they ask an mtn user for consent to have their data shared with a third party **for credit scoring** » |

Un troisième sujet voisin apparaît dans les suggestions : « Additional endpoints for transaction history look up ».

**Ce que cela établit.**
1. **Le besoin est documenté, récurrent et public.** Au moins trois demandes en huit mois, dont une qui nomme explicitement le scoring de crédit comme cas d'usage, exactement celui de ce projet.
2. **MTN n'a jamais répondu.** Une question vue 176 fois reste sans réponse après huit mois. Le silence constitue en lui-même une réponse : il n'existe pas d'interface publique, et aucun projet n'est annoncé.
3. **Mais le mécanisme de consentement existe en pratique**, hors interface publique : l'auteur ougandais cite **MoKash**, produit de prêt qui demande au client son consentement pour partager ses données avec un tiers à des fins de scoring. Cela confirme le constat de la recherche Q21 : ce type d'accès ne s'obtient qu'en partenariat avec l'opérateur, jamais en libre-service.
4. **Conséquence pour le projet :** reposer la question une quatrième fois ne changera rien. En revanche, **personne n'a posé la question de l'authenticité du relevé exporté**, qui devient donc la seule question réellement nouvelle à poser.

**Canal de support officiel**, d'après la question 9 : bouton « contact support », choix du pays, puis groupe WhatsApp de développeurs ou Skype. La plateforme communautaire reste préférable pour obtenir une trace écrite citable.

### Démarches effectuées le 02/12/2026

1. **Appui à l'idée existante** sur la lecture d'historique : « Like » plus un commentaire ajoutant deux exigences que la demande initiale ne mentionnait pas, le **solde après chaque opération** comme indicateur de trésorerie de précaution, et un **moyen de vérifier l'authenticité** d'un relevé.
2. **Question nouvelle posée** : « Verifying the authenticity of a PDF statement exported by a customer », dans MoMo API Production Q&A, étiquetée MoMoAPI, KYC et Security. Aucune question équivalente n'existait dans la communauté.

**Relance prévue :** si aucune réponse au 23/12/2026, passer par le groupe WhatsApp des développeurs du Bénin, puis envisager un dépôt dans la rubrique « MoMo API Ideas » formulé comme une opportunité commerciale pour MTN.

### Message à poster (en anglais, langue du portail)

> **Subject: Reading a customer's transaction history with consent, and verifying statement authenticity (Benin)**
>
> Hello,
>
> I am a data engineer working on a credit scoring tool for banks in the WAEMU region, starting with Benin. The idea is simple: a loan applicant with no credit history shares their own mobile money statement with the bank, and the bank uses it to assess repayment behaviour.
>
> I have gone through the documentation of the Collections, Disbursements and Remittances products. Three questions I could not answer from it:
>
> 1. Is there an API that lets a third party read a customer's transaction history, with that customer's explicit consent? If not, is such a product planned?
> 2. The MoMo app exports a PDF statement limited to 90 days. Can a customer obtain a longer history, for example 12 months, through another channel?
> 3. Is there any way for a third party, such as a bank, to confirm that a PDF statement given by a customer is genuine? For example a reference number, a verification endpoint, or a signed document.
>
> Question 3 matters most to me. The exported PDF carries no signature and no reference number, so a bank currently has no way to tell a real statement from an edited one.
>
> Thank you for any pointer, including to the right team if this is not the correct channel.
>
> Daniela Samo
> Data engineer, Cotonou, Benin

---

## 3. BCEAO

### Coordonnées, vérifiées le 30/11/2026 sur `bceao.int/fr/contact`

| Élément | Valeur |
|---|---|
| Agence principale de Cotonou | Avenue Jean-Paul II, 01 BP 325, Cotonou |
| Téléphone | (229) 21 36 46 00 |
| Télécopie | (229) 21 31 24 65 |
| Horaires | Du lundi au vendredi, 8h à 12h30 et 15h à 18h30 |
| Adresse électronique générale | `courrier.bceao@bceao.int` |
| Formulaire | `bceao.int/fr/contact`, champs nom, téléphone, courriel, institution, pays |

**Deux réserves.**
- Une adresse `courrier.bdn@bceao.int` circule pour la direction nationale, mais elle n'est **pas confirmée** sur le site officiel. Ne pas l'utiliser seule.
- Le Bénin est passé à des numéros à dix chiffres en 2024 et le site n'a peut-être pas été mis à jour. En cas d'appel, essayer en ajoutant le préfixe `01`.

**Voie recommandée :** remplir le formulaire en ligne, et envoyer le même texte à l'adresse générale.

**Correction du 02/12/2026 :** le domaine `bceao.int` sans `www` ne se résout pas. L'adresse qui fonctionne est **`https://www.bceao.int/fr/contact`**. L'erreur rencontrée le 30/11 ne venait ni de la connexion ni d'une panne du site.

### Demande envoyée le 02/12/2026

Formulaire « Pour plus d'informations » soumis avec le sujet « Agrégation de comptes et accès aux données de paiement, Instruction n°001-01-2024 », pays Bénin. Le site a affiché la confirmation suivante : « Nous avons bien reçu votre demande, nous vous reviendrons dans les plus brefs délais. »

**Preuve conservée :** [2026-12-02_bceao_confirmation_formulaire.png](preuves-demarches/2026-12-02_bceao_confirmation_formulaire.png)

**Relance prévue :** si aucune réponse au 23/12/2026, écrire à `courrier.bceao@bceao.int` en rappelant la date de la demande, puis solliciter la direction nationale de Cotonou par téléphone.

### Texte du courrier

> **Objet : demande d'information sur l'agrégation de comptes et l'accès aux données de paiement**
>
> Madame, Monsieur,
>
> Je suis ingénieure en données et je travaille sur un outil d'aide à la décision d'octroi de crédit destiné aux établissements de l'UEMOA, dans le respect du cadre réglementaire de l'Union.
>
> Après lecture de l'Instruction n°001-01-2024 relative aux services de paiement, trois points me semblent utiles à préciser, et je n'ai pas trouvé la réponse dans les textes publiés.
>
> 1. Des prestataires sont-ils aujourd'hui enregistrés pour le service d'agrégation de comptes ou d'information sur les comptes, au sens des articles 22 à 25 ? Si oui, cette liste est-elle consultable ?
> 2. L'obligation faite au teneur de compte d'ouvrir une interface d'accès s'applique-t-elle aux comptes de monnaie électronique, ou seulement aux comptes tenus par les établissements de crédit ?
> 3. Des normes techniques d'interface sont-elles prévues ou en préparation pour la mise en œuvre de cette obligation ?
>
> Ces réponses détermineraient la faisabilité d'un service permettant à un emprunteur de transmettre lui-même son historique de paiement à son établissement, avec son consentement exprès.
>
> Je vous remercie par avance de votre attention et vous prie d'agréer, Madame, Monsieur, l'expression de ma considération distinguée.
>
> Daniela Samo
> Ingénieure en données, Cotonou
> [téléphone et adresse électronique]

---

## 4. Règles à respecter dans toutes ces démarches

- **Ne jamais évoquer** le soupçon de non-conformité du nano-crédit au taux d'usure. Les questions portent sur l'agrégation de comptes et l'accès aux données, rien d'autre.
- **Ne jamais citer** la conversation privée du 28/10/2026 avec le représentant d'une institution de développement, ni la personne, ni son institution.
- **Ne jamais mettre en cause** un acteur nommément.
- **Une à trois questions par courrier**, pas davantage. Un courrier court obtient plus de réponses qu'un courrier complet.
- **Noter la date d'envoi** dans le tableau de suivi, le jour même.
