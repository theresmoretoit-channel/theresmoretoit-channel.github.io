<!-- S01 -->
Peu après 8 h 30,
un jour férié,
un plan de vol est arrivé
dans un ordinateur du sud de l'Angleterre.

<!-- S02 -->
Il n'avait rien d'anormal.
C'était un vol de ligne ordinaire,
de Los Angeles à Paris.

<!-- S03 -->
Moins de 20 secondes plus tard,
l'ordinateur s'était arrêté.
Et son système de secours aussi.

<!-- S04 -->
Ces deux machines traitaient
les plans de vol
de tout l'espace aérien britannique.

<!-- S05 -->
On estime à 700 000
le nombre de passagers touchés
par ce qui a suivi.

<!-- S06 -->
Ce n'était pas une cyberattaque.
Et la compagnie avait
tout rempli correctement.

<!-- S07 -->
Alors, comment un simple plan de vol
a-t-il paralysé le ciel de tout un pays ?

<!-- S08 -->
La réponse commence par trois lettres.

<!-- S09 -->
Quand une compagnie prépare un vol,
elle décrit la route
par une liste de points de cheminement.
Des points sur la carte,
chacun avec un code court.

<!-- S10 -->
Cette route passait par DVL.
C'est Devils Lake, dans le Dakota du Nord.

<!-- S11 -->
Mais il existe un autre DVL.
Deauville, sur la côte française,
à plus de 3 500 milles nautiques
du premier.

<!-- S12 -->
C'est moins négligent qu'il n'y paraît.
Dans le monde,
plus de 3 000 points
partageraient leur code
avec un autre.

<!-- S13 -->
En général, la solution
est de les garder très éloignés.
Deux points sur deux continents,
personne ne devrait les confondre.

<!-- S14 -->
Mais ce vol était assez long
pour passer par les deux.

<!-- S15 -->
Le système britannique
n'avait qu'une tâche.
Prendre cette longue route
et en découper la partie
qui traverse l'espace aérien britannique.

<!-- S16 -->
Pour ça, il lui fallait deux points.
Celui où l'avion entre
et celui où il sort.

<!-- S17 -->
Il disposait de deux listes.
Une courte :
la route déposée par la compagnie.
Et une longue :
la même route, avec des points en plus
ajoutés par un système européen.

<!-- S18 -->
Pour l'entrée, c'était facile.
Ce point figurait sur les deux listes.

<!-- S19 -->
Pour la sortie, non.
Le point de sortie n'était
que sur la longue liste.
C'est permis,
et le logiciel savait quoi faire.

<!-- S20 -->
Il a essayé le point suivant.
Absent de la liste courte, lui aussi.

<!-- S21 -->
Alors il a essayé celui d'après.
DVL.
Et il y était.

<!-- S22 -->
Sauf que celui qu'il cherchait
était en France.
Et celui qu'il avait trouvé
était dans le Dakota du Nord.

<!-- S23 -->
D'après l'ordinateur,
cet avion quittait le Royaume-Uni
des heures avant d'y arriver.

<!-- S24 -->
Et là, le logiciel
a fait quelque chose de sensé.
Il n'y a pas cru.

<!-- S25 -->
Mettez-vous à sa place.
Vous avez sous les yeux une route
qui ne peut pas être vraie,
et le prochain à la voir
sera un contrôleur aérien.

<!-- S26 -->
Vous pourriez deviner.
Mais une fausse route sur cet écran
peut être pire que pas de route du tout.

<!-- S27 -->
Vous pourriez l'ignorer.
Mais il y a un vrai avion
en chemin,
et quelqu'un doit le savoir.

<!-- S28 -->
Et il y a plus inquiétant.
Et si le problème ne venait pas du plan ?
Et s'il venait de vous,
et que vous alliez mal lire
tous les plans suivants ?

<!-- S29 -->
Il a donc fait ce pour quoi sont souvent
conçus les systèmes de sécurité.
Il s'est arrêté et a donné l'alerte.

<!-- S30 -->
C'est ce qu'on appelle une mise en sécurité.
Et côté sécurité, ça a marché.
Aucun incident de sécurité
directement lié n'a été signalé.

<!-- S31 -->
Puis le système de secours a pris le relais.

<!-- S32 -->
C'était un vrai système de secours.
Une machine distincte,
dans une salle distincte,
avec sa propre alimentation.

<!-- S33 -->
Si la première avait pris feu,
celle-ci était là pour continuer.

<!-- S34 -->
Mais rien n'avait pris feu.
Le système de secours a reçu
le même plan de vol.
Il utilisait le même logiciel.
Et il est arrivé à la même conclusion.

<!-- S35 -->
Alors il s'est arrêté aussi.

<!-- S36 -->
Et l'avion à l'origine de tout ça ?
D'après son plan, il survolait encore le Canada,
à environ quatre heures
de l'espace aérien britannique.

<!-- S37 -->
Alors, y avait-il une faille ?
Oui. Mais pas parce que personne
ne l'avait vue venir.

<!-- S38 -->
Les documents de conception
décrivaient précisément ce cas.
Mais au fil d'un projet
aussi long et complexe,
cette étape n'est jamais passée
dans le code.

<!-- S39 -->
Il y avait aussi eu un filet de sécurité.
D'anciennes versions faisaient
un contrôle à part, qui aurait transmis
ce plan à un humain.

<!-- S40 -->
En 2021, une partie du code a été réécrite,
et ce contrôle n'a pas été repris.

<!-- S41 -->
Et rien ne semblait manquer.
La nouvelle version a traité sans accroc
plus de 400 000
plans de vol d'essai.
Certains avaient même des codes en double.

<!-- S42 -->
En presque cinq ans de trafic réel,
le système a traité
environ 15 millions de plans.

<!-- S43 -->
Pour passer dans cette faille,
un plan devait réunir six conditions
en même temps.

<!-- S44 -->
Vous les avez déjà vues à l'œuvre.
Deux fois le même code,
un de chaque côté du Royaume-Uni.
Le mauvais sur la liste courte.
Le bon, absent de cette liste.

<!-- S45 -->
Enlevez une seule des six,
et le plan passe sans problème.
Le même vol avait déjà eu lieu
sans le moindre souci.

<!-- S46 -->
On ne peut pas tester toutes les routes
qu'un avion pourrait suivre un jour.

<!-- S47 -->
Mais tout cela n'explique
que les 20 premières secondes.
Le système est resté en panne
presque six heures.

<!-- S48 -->
Au début, les contrôleurs avaient encore
ce qu'il leur fallait.
Les vols des quatre heures suivantes
sont toujours gardés en mémoire.

<!-- S49 -->
Mais les vols changent sans arrêt.
Donc, dès la première minute,
ces données commençaient à dater.

<!-- S50 -->
Les techniciens ont tenté le plus évident.
Ils l'ont redémarré.

<!-- S51 -->
Mais le même plan de vol
attendait toujours d'être transmis.
À chaque redémarrage du système,
il recevait de nouveau ce plan.
Et s'arrêtait de nouveau.

<!-- S52 -->
Ils avaient même suspendu la file d'attente
des plans entrants.
Mais celui-ci se trouvait
dans une autre file,
et personne ne l'y avait repéré.

<!-- S53 -->
Le spécialiste d'astreinte
a essayé d'aider à distance.
Quand ça n'a pas marché,
il lui a fallu une heure et demie
pour arriver sur place.

<!-- S54 -->
Pendant ce temps, on saisissait
des plans de vol à la main.
On arrivait
à environ 60 par heure.
L'ordinateur pouvait en traiter 800.

<!-- S55 -->
Le seul choix sûr qui restait,
c'était moins d'avions.
À 13 h, la limite
pour tout l'espace aérien britannique
était tombée à 30 vols par heure.

<!-- S56 -->
Au bout d'environ quatre heures,
ils ont appelé l'entreprise
qui avait construit le système.

<!-- S57 -->
Elle savait comment ces deux files
étaient liées.
D'après sa propre estimation,
elle avait une solution
en moins d'une demi-heure.

<!-- S58 -->
Ils ne savaient toujours pas
pourquoi ce plan posait problème.
Ils savaient seulement
quel message déplacer.

<!-- S59 -->
Alors ils l'ont mis de côté.
Un seul plan de vol.
Et les autres ont commencé à passer.

<!-- S60 -->
Juste avant 14 h 30,
le système fonctionnait de nouveau.

<!-- S61 -->
Pour les passagers, ce fut plus long.
Les derniers voyages réacheminés
ne se sont terminés
que le week-end suivant.

<!-- S62 -->
Plus tard, une enquête indépendante a conclu
que le système aurait dû être
mieux protégé
contre un plan comme celui-ci.
Par exemple en le mettant de côté
et en continuant avec les autres.

<!-- S63 -->
Elle a aussi pointé le système de secours.
Avec le même logiciel
sur les deux machines,
une seule faille pouvait arrêter les deux.

<!-- S64 -->
Mais ce système de secours visait
surtout les pannes matérielles.
Et pour ça, c'était logique.

<!-- S65 -->
Car une machine peut vous lâcher
de deux façons.

<!-- S66 -->
Elle peut tomber en panne.

<!-- S66b -->
Alors, une copie exacte vous sauve.

<!-- S67 -->
Ou elle peut rencontrer quelque chose
qu'elle ne comprend pas.
Et là, une copie exacte
ne le comprendra pas non plus.

<!-- S68 -->
Ce jour-là, le Royaume-Uni n'avait pas besoin
d'un deuxième ordinateur
qui pensait pareil.
Ce qui aurait pu aider,
c'est un ordinateur qui pensait autrement.

<!-- S69 -->
Alors, une question pour vous.
Quand un système rencontre quelque chose
qu'il ne comprend pas,
doit-il s'arrêter,
ou le mettre de côté et continuer ?
Dites-le-moi dans les commentaires.
