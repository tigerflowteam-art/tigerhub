# Versions de TigerHub

Le site publié est le fichier `index.html` à la racine. Chaque publication
écrase le précédent, mais **rien n'est perdu** : chaque publication est un
commit, et le fichier exact de chaque version reste récupérable.

## Comment revenir à une version précédente

1. Ouvrir le commit de la version voulue (lien dans le tableau ci-dessous)
2. Cliquer sur **Browse files** en haut à droite
3. Ouvrir `index.html`, puis **Raw**, puis enregistrer la page
4. Reverser ce fichier avec **Add file → Upload files → Commit changes**

## Historique

| Version | Commit | Date | Taille | Contenu |
|---|---|---|---|---|
| **v67** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 30 déc. 2026 | — | Revue des 21 modules : boutons morts, recherche, notifications |
| **v66** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Import de fichiers réel |
| **v65** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Détail de l'activité par commercial |
| **v64** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Briefing par commercial |
| **v63** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Vue commercial allégée : 12 → 9 écrans |
| **v62** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Périmètre du commercial arrêté |
| **v61** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Aperçu de la vue commercial |
| **v60** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Correction : trois modules écrasés par du code mort |
| **v59** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Groupes de navigation repliables |
| **v58** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Tout construit — plus aucune section vide |
| **v57** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Success client, Priorités, Secteurs |
| **v56** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Visibilité fondatrice, Veille, Semaine |
| **v55** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Équipe & ressources, Centre IA, Versions livrées |
| **v54** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Cockpit de lancement : Accueil, Lancements, OKR |
| **v53** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | — | Numéro de version visible, anti-cache |
| **v52** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | 921 228 o | Plein écran, palette nettoyée |
| **v51** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | 921 183 o | Navigation à une colonne, dates recalées |
| **v50** | [`à venir`](https://github.com/tigerflowteam-art/tigerhub/commits/main) | 29 déc. 2026 | 916 641 o | Interface alignée sur TigerFlow, menu filtré |
| **v49** | [`31e0f33`](https://github.com/tigerflowteam-art/tigerhub/commit/31e0f335e56392f284cc7aeef7ff68a90fb214a1) | 29 déc. 2026 | 919 670 o | Commissions, Finances, publication multi-réseau |
| **v46** | [`270477a`](https://github.com/tigerflowteam-art/tigerhub/commit/270477a) | 25 août 2026 | 800 826 o | Clients gagnés — en ligne pendant 4 mois |

### v67 — 30 décembre 2026

**Revue de tous les modules, bouton par bouton.** 593 éléments
cliquables passés au crible : 5 boutons de création ne faisaient rien,
et trois éléments de la barre du haut — présents sur *tous* les écrans —
non plus.

**La recherche cherche vraiment.** ⌘K (ou Ctrl+K) ouvre une recherche
sur les prospects, leads, clients, devis, contrats, rendez-vous,
contenus, commerciaux et apprentissages — par nom, contact, ville,
téléphone ou numéro de devis. Flèches pour naviguer, Entrée pour
ouvrir la fiche. Ce qui porte le terme dans son nom passe devant.

**Les notifications sont calculées**, plus écrites en dur : relances
dépassées, rendez-vous du jour, devis qui expirent, leads à attribuer,
commissions à payer, contenus non publiés. La pastille compte pour de
bon et se met à jour à chaque changement.

**Le bouton + ouvre un menu de création** adapté au rôle : un
commercial n'y voit que ce qu'il a le droit de créer.

**Cinq formulaires de création réels** : prospect, commercial, segment,
expérimentation, apprentissage. Ils créent vraiment, refusent les
champs vides, et signalent les doublons — y compris quand l'entreprise
est déjà arrivée en lead, en indiquant où elle se trouve et qui la suit.

**Bugs corrigés en chemin :**

Les raccourcis de navigation visaient des noms de sections qui
n'existaient pas (`salesProspects` au lieu de `prospects`) : un clic sur
un résultat de recherche menait à un **écran blanc**. 21 corrections. Un
filet de sécurité a été ajouté : un identifiant inconnu retombe
désormais sur la première section du module au lieu de ne rien afficher.

Huit icônes portaient un nom inexistant. Elles s'affichaient en
**coche** — le symbole « c'est fait » — sans que rien ne le signale. Le
repli est devenu neutre, pour que l'erreur se voie la prochaine fois.

Les fenêtres pouvaient se superposer : ouvrir la recherche par-dessus
une fiche laissait les deux à l'écran. Une seule à la fois désormais,
et Échap ferme.

### v66 — 29 décembre 2026

**L'import de listes devient réel.** Il était entièrement simulé : une
alerte, aucun fichier. Lire un fichier se fait entièrement dans le
navigateur, c'est l'une des rares choses qui fonctionnent sans serveur.

Le fichier CSV est vraiment lu : séparateur détecté automatiquement
(point-virgule, virgule ou tabulation), guillemets et accents gérés, les
colonnes reconnues par leur intitulé en français comme en anglais.

La vérification écarte trois catégories : les lignes sans nom
d'entreprise, celles sans téléphone ni email — on ne peut pas les
appeler — et les doublons, qu'ils soient déjà dans vos prospects ou en
double dans le fichier lui-même.

La répartition se fait par rotation, par zone géographique, ou pas du
tout. Les prospects sont **réellement créés**, à l'étape « À contacter »,
avec « Premier appel » comme prochaine action.

**Les commerciaux peuvent importer** : le bouton est dans Prospects, et
un commercial ne peut attribuer qu'à lui-même.

Les autres sources sont documentées avec ce qu'elles exigent : un export
CSV suffit pour SIRENE ou pour quitter un autre outil ; une connexion
permanente à un CRM demande un serveur.

### v65 — 29 décembre 2026

**Détail de l'activité par commercial.** Le briefing a trois onglets.

*Son activité en détail* — le relevé brut, jour par jour : chaque appel
avec son résultat, la note écrite et la suite prévue ; chaque visite avec
sa tournée et son adresse ; chaque rendez-vous avec son compte rendu ;
chaque devis avec son montant, sa remise et ses relances ; chaque contrat.
Filtrable par type. Chaque ligne ouvre le prospect concerné.

*Son portefeuille* — ses dossiers un par un : l'étape, le nombre d'appels,
de rendez-vous et de devis, la date du dernier contact, la prochaine
action et son retard éventuel, la valeur. Les dossiers perdus affichent
leur motif.

Et une alerte sur les dossiers **sans prochaine action** : c'est le
premier point à faire corriger.

### v64 — 29 décembre 2026

**Briefing par commercial.** Dans Commerciaux, cliquer sur une fiche
ouvre tout ce qu'il faut savoir avant de lui parler.

Ses chiffres situés par rapport à la moyenne de l'équipe. **Ce qui
marche** et **ce qui ne marche pas**, déduits de son activité réelle :
l'origine qui lui convertit le mieux, son résultat d'appel dominant, ses
motifs de perte récurrents, ses dossiers qui dorment, ses devis sans
réponse depuis trois semaines.

Ses commissions par état, avec le **montant menacé** : les commissions en
attente dont le client présente un risque de départ élevé. Un lien direct
vers les clients fragiles, et le bouton de création du lot de paiement.

Ses dernières actions, lues dans le journal d'audit non modifiable.

Et une liste numérotée de points à aborder, qui commence par ce qui
marche.

### v63 — 29 décembre 2026

**Vue commercial allégée — douze écrans deviennent neuf.**

Trois sections retirées à un commercial, sans rien perdre de son travail :
Contrats, parce qu'il ne peut ni envoyer ni signer et que l'état est déjà
visible dans le pipeline et ses clients ; Performances, parce que son
tableau de bord affiche déjà son activité et ses taux ; Leads entrants,
parce que ses nouveaux leads remontent désormais en bandeau sur son
tableau de bord, avec l'alerte quand le délai de deux heures est dépassé.

Il lui reste : tableau de bord, prospects, prospection, pipeline,
rendez-vous, devis, clients, commissions, documents et scripts.

### v62 — 29 décembre 2026

**Périmètre du commercial arrêté.** Un commercial freelance a accès à
douze sections de Prospection : son tableau de bord, ses leads, ses
prospects, sa prospection, son pipeline, ses rendez-vous, ses devis, ses
contrats, ses clients, ses commissions, ses performances et les documents
et scripts.

Trois sections restent fermées : les paramètres, parce qu'il y changerait
ses propres taux ; la vue d'équipe ; et le journal d'audit, qui reste la
trace de la fondatrice.

**Deux cloisonnements manquaient.** Les leads n'étaient pas filtrés : un
commercial voyait toute la réserve, y compris les leads non attribués. Et
la page Performances affichait le tableau de tous les commerciaux. Chacun
ne voit plus que lui.

**Panneau « Votre périmètre »** sur le tableau de bord du commercial : ce
qu'il peut faire, ce qu'il ne peut pas et pourquoi, et ses taux de
commission avec la règle des trois mois. Les règles connues d'avance
évitent les litiges.

### v61 — 29 décembre 2026

**Aperçu de la vue commercial.** En cliquant sur le profil en haut à
droite, on peut voir TigerHub comme le verrait chaque commercial : un
seul module, Prospection commerciale, sans les paramètres, les autres
commerciaux, le journal d'audit ni les leads entrants. Son portefeuille
seul : Thomas voit 6 prospects sur 10, et tous les chiffres suivent.

**Ceci est un aperçu, pas une sécurité.** Masquer des modules dans
l'affichage n'empêche pas d'ouvrir le code de la page. Une vraie
séparation des accès se décide côté serveur. C'est écrit dans l'écran.

**Correction** — `bindEvents` accédait directement à des éléments qui
n'existent plus quand un module est masqué par le rôle. Les 33 accès
tolèrent maintenant l'absence.

### v60 — 29 décembre 2026

**Correction.** Contacts, Partenaires et Journal des décisions
s'affichaient vides. Leurs anciennes fonctions de rendu existaient encore
plus bas dans le fichier : en JavaScript la dernière déclaration gagne,
et c'est l'ancienne — qui lisait des listes vides — qui s'exécutait. Les
trois versions mortes ont été supprimées.

Le test de la v58 avait laissé passer le problème : son seuil comptait le
titre de page comme du contenu. Il mesure maintenant ce qui vient après
l'en-tête. Les 81 sections ont été revérifiées.

**Centre de connaissances** — six notes de référence : la tarification,
le positionnement en une phrase, les trois arguments qui portent,
l'entité et les mentions obligatoires, l'ordre d'ouverture des métiers,
et où trouver la charte.

### v59 — 29 décembre 2026

**Groupes de navigation repliables.** Les 21 modules occupaient 1 434 px
dans un menu de 900 : seuls 11 étaient visibles, et les cinq modules
d'« Organisation de l'entreprise » étaient tout en bas, hors champ. Le
menu paraissait vide alors que les modules existaient.

Chaque groupe se replie maintenant à son titre, avec le nombre de modules
qu'il contient. Seul le groupe du module ouvert est déployé : tout tient
à l'écran, sans défilement. Choisir un module ouvre son groupe et le
ramène dans le champ de vision.

L'interrupteur « sections à venir » disparaît maintenant qu'il n'en
reste aucune.

### v58 — 29 décembre 2026

**Plus aucune section vide.** Les 21 modules et toutes leurs sections ont
été parcourus un par un : chacune affiche quelque chose.

**Contacts** (8 → 1 section) — un annuaire unique qui rassemble les
personnes des autres modules. Rien ne s'y saisit : une fiche se modifie
là où elle vit.

**Partenaires** (5 → 1) — ce qu'ils apportent, ce qu'ils attendent, ce
qu'ils touchent. Les commissions restent dans leur module.

**Centre de connaissances** (7 → 2) — cinq procédures écrites : publier
un post, traiter un lead, faire une démonstration, mettre en ligne une
version, accueillir un client. C'est ce qui sera donné aux stagiaires.

**Journal des décisions** (4 → 1) — chaque décision avec son contexte,
ce qu'on en attendait, et ce qui s'est réellement passé.

**Juridique** (5 → 2) — le registre des documents avec leurs échéances,
et les obligations de conformité, dont la facturation électronique 2027.

**Boîte à idées** (9 → 2) — une idée validée doit aller quelque part.

**Corrections** — la fiche Concurrents et le tableau de bord de la Veille
partageaient un identifiant HTML : le contenu s'affichait dans le mauvais
panneau. Les liaisons de boutons des sections supprimées ont été retirées.

### v57 — 29 décembre 2026

**Success client** (3 → 2 sections) — la frontière avec Prospection est
posée : « Clients gagnés » répond à « est-ce qu'il démarre bien ? », ici
on répond à « est-ce qu'il reste ? ». Un score de risque calculé sur six
règles d'usage, le MRR menacé, et les échéances de renouvellement. La
section Onboarding a été retirée : elle existait déjà dans Clients gagnés.

**Retours clients** (8 → 3 sections) — une section Priorités qui classe
les demandes par nombre de votes divisé par l'effort estimé. Sections
retirées : Votes, Tendances, Suggestions validées, Liens avec Gestion
produit et Paramètres.

**Évolution du produit** (9 → 3 sections) — une section Secteurs avec la
vraie feuille de route : dératisation, assainissement, hottes
professionnelles, nettoyage extrême, chacun avec son périmètre et ce
qu'il reste à faire. Section Versions retirée : elle doublonnait avec
Support & Bugs.

**Correction** — la liste des secteurs annonçait encore Plomberie,
Électricité et Chauffage. Elle correspond maintenant à la feuille de
route réelle.

### v56 — 29 décembre 2026

**Visibilité fondatrice** — votre voix, distincte des pages de la marque.
Trois sujets de publication avec leur angle et la raison de les traiter,
les relais à atteindre (fédérations, presse métier, pairs fondateurs),
et les occasions de prise de parole avec leur coût en temps.

**Veille concurrentielle** (9 → 5 sections) — un comparatif fonctionnel
face à Stann et InterFast, les tarifs avec leur source, les observations
datées, et les opportunités : ce qu'ils ne font pas. Le tableau de bord
lit désormais le comparatif au lieu d'afficher des zéros. Sections
retirées : SEO, Publicités et Marketing, repliées dans le comparatif.

**Planificateur — Cette semaine** — toutes les échéances des modules au
même endroit : recrutements, versions attendues, publications prévues,
relances commerciales, rendez-vous. Rien ne s'y saisit.

### v55 — 29 décembre 2026

**Équipe & ressources** — qui fait quoi et ce que ça coûte. Les
commerciaux ne sont pas ressaisis : ils viennent de Prospection. Une
section Recrutement suit les deux stages de janvier étape par étape. La
liste des outils se **confronte automatiquement** à la ligne « Outils &
abonnements » des dépenses et signale l'écart.

**Centre IA** (8 → 3 sections) — les outils avec leur verdict et la
raison, les prompts qui ont marché, et les usages avec leur limite. Ce
qui a été écarté est conservé **avec le pourquoi**, pour ne pas le
retester dans trois mois.

**Support & Bugs** — les versions livrées par l'agence, avec ce qui doit
être prêt avant la mise en production. Sections retirées : Corrections,
Incidents et Paramètres, qui dupliquaient les bugs ouverts.

### v54 — 29 décembre 2026

**Cockpit de lancement.** Trois modules construits, et des sections
supprimées parce qu'elles faisaient doublon.

**Tableau de bord** (8 → 4 sections) — compte à rebours sur le lancement,
trésorerie, runway, MRR, pipeline, clients manquants. Les décisions de
tous les modules remontées à un seul endroit, les objectifs du trimestre
avec un repère d'avancement du temps, les étapes de mise en production,
le fil d'activité. Sections retirées : Focus du jour, Objectifs & KPI,
Vue personnalisée, Paramètres du Dashboard.

**Gestion des lancements** (6 → 4 sections) — trois lancements planifiés
avec leurs risques, huit étapes de mise en production dont les bloquantes,
la checklist et les résultats. Sections retirées : Marketing et
Communication, qui dupliquaient le module Marketing.

**Objectifs & OKR** (3 → 2 sections) — trois objectifs trimestriels dont
l'avancement est **lu dans les modules** : clients et MRR depuis Finances,
leads depuis Marketing, rendez-vous depuis Prospection. Seules les cibles
se saisissent. Un repère marque l'avancement du temps : une barre derrière
le repère est en retard.

### v53 — 29 décembre 2026

**Le numéro de version s'affiche** sous le nom dans la barre latérale.
Il suffit de le lire pour savoir si le navigateur sert encore une
version périmée.

**En-têtes anti-cache** ajoutés : le navigateur revérifie le fichier à
chaque ouverture au lieu de garder l'ancien.

### v52 — 29 décembre 2026

**Plein écran.** Le contenu était plafonné à 1900 px : sur un écran de
2560 px, 444 px restaient vides à droite. Le plafond est retiré.

**Palette nettoyée.** Dix traces de l'ancien orange `#F97316` et de
l'ancien noir subsistaient dans les ombres, les dégradés de fond et les
états survolés. Toutes remplacées par les couleurs TigerFlow.

### v51 — 29 décembre 2026

**Une seule colonne de navigation**, comme TigerFlow. Les sections du
module deviennent des onglets sous la barre de recherche : 196 px rendus
au contenu. Défilement horizontal avec dégradé quand les onglets
dépassent, et l'onglet choisi se recentre tout seul.

**Barre latérale défilante**, avec l'interrupteur et le profil épinglés
en bas. Avec 21 modules affichés, les derniers étaient inatteignables.

**Dates de démonstration recalées** sur le jour d'ouverture. Elles étaient
figées au 6 novembre : tout paraissait en retard de trois mois et l'outil
semblait en panne. Les vraies données — publications réseaux sociaux,
charges saisies, paramètres — ne sont jamais décalées.

### v50 — 29 décembre 2026

Refonte visuelle et navigation.

**Alignement sur TigerFlow** — tokens relevés dans la landing officielle
- Orange `#FF5A1F`, noir `#101216`, vert `#12B76A`, bordures `#E7E9EE`
- Polices Inter (corps) et Sora (titres), comme la landing
- Navigation : pilule orange pleine, plus aérée
- Icônes de carte dans un carré teinté, tuiles sur fond pastel

**Menu filtré**
- 98 des 148 destinations n'avaient pas d'écran : elles sont masquées
- 21 modules affichés deviennent 15 ; six étaient entièrement vides
- Un interrupteur en bas du menu les fait réapparaître

**Correction** — le coût d'acquisition confondait les dépenses réelles
et la valeur du temps passé. Les deux lignes sont désormais distinctes.

### v49 — 29 décembre 2026

Trois modules livrés d'un coup (v47 et v48 n'ont jamais été publiées
séparément, elles sont incluses ici).

**Commissions** (v47)
- La règle appliquée est figée dans chaque commission : modifier un taux
  n'affecte jamais l'historique
- Lots de paiement par commercial
- Simulateur : coût d'acquisition et mois de rentabilisation

**Finances** (v48) — 9 sections
- Trésorerie, charges mensuelles, runway, résultat du mois
- Point de rentabilité : combien de clients pour couvrir les charges
- Coût d'acquisition réel, consolidé depuis Marketing + Commissions
- Projection de trésorerie sur 12 mois, 3 scénarios
- Aucune double saisie : le MRR vient des clients gagnés, les dépenses
  marketing des campagnes, les commissions de Prospection

**Marketing** (v49)
- Un texte par réseau social : LinkedIn, Facebook et Instagram ont chacun
  leur contenu, leur format et leur statut
- Date prévue distincte de la date publiée, avec l'historique des décalages
- Alerte sur les publications dont la date prévue est passée
- Charte graphique intégrée : couleurs, police, formats, logos, règles
- Les six connexions réseaux sociaux documentées : ce que chacune
  remonterait, ce qu'elle exige, et son délai

### v46 — 25 août 2026

Dernier état avant la reprise de décembre. Marketing complet et Prospection
commerciale jusqu'aux clients gagnés, sans le module Commissions ni Finances.

## Ce que le prototype ne fait pas encore

- **Aucune sauvegarde.** Les données vivent en mémoire : un rafraîchissement
  de la page les efface. Il n'y a pas encore de base de données.
- **Aucune connexion externe.** Meta, LinkedIn, signature électronique,
  banque, email, téléphonie : tout est marqué « à connecter », rien n'est
  simulé. Ces connexions exigent un serveur, qu'une page statique ne peut
  pas fournir.
- **Données de démonstration.** Les clients, contrats et commissions
  affichés sont fictifs, à l'exception des publications réseaux sociaux
  qui reprennent les vraies.
