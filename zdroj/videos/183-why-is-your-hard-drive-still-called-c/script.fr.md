<!-- S01 -->
Sur presque n'importe quel ordinateur sous Windows,
regarde la liste des lecteurs.
Il n'y a pas de lecteur A.
Il n'y a pas de lecteur B.
La liste commence tout simplement à C.

<!-- S02 -->
C'est comme ça sur un portable flambant neuf.
C'est comme ça sur un serveur
dans un data center.
Et c'est sans doute comme ça
sur l'ordinateur qui est sur ton bureau en ce moment.
Alors, où sont passés A et B ?

<!-- S03 -->
La réponse courte : les disquettes.
Quand IBM a lancé son Personal Computer
en 1981, il n'avait pas de disque dur du tout.
Les programmes et les fichiers vivaient sur des disquettes.

<!-- S04 -->
La machine pouvait accueillir deux lecteurs de disquettes.
Le premier, c'était A.
Le second, c'était B.
Un pour ton programme, un pour tes données,
et tu pouvais copier de l'un à l'autre.

<!-- S05 -->
Puis, en 1983, est arrivé l'IBM PC XT,
avec un disque dur intégré de dix mégaoctets.

<!-- S05a -->
Et voici un détail qui échappe à la plupart des gens.
Le XT de base n'avait qu'un seul lecteur de disquettes.
Mais DOS faisait comme s'il y en avait deux.
A et B désignaient le même lecteur,
et pour copier d'une disquette à l'autre,
DOS te demandait tout simplement de les échanger.

<!-- S05b -->
Le disque dur a donc reçu la lettre suivante.
C.

<!-- S06 -->
Ça, c'est l'histoire que la plupart des gens connaissent.
Et elle explique parfaitement la situation de 1983.

<!-- S07 -->
Ce qu'elle n'explique pas,
c'est pourquoi un portable acheté cette année,
qui n'a jamais vu de disquette
et n'en verra jamais,
commence encore à C.

<!-- S08 -->
Les lecteurs de disquettes ont commencé à disparaître
des PC neufs
dès 2003.
Alors pourquoi les lettres n'ont-elles pas été décalées ?
Et pourquoi y a-t-il des lettres, d'ailleurs ?

<!-- S09 -->
Et c'est là que ça devient bizarre.
Windows lui-même
n'y croit pas vraiment.

<!-- S10 -->
Pour comprendre d'où viennent les lettres,
il faut remonter
avant l'IBM PC, jusqu'en 1974.

<!-- S11 -->
Cette année-là, un programmeur
du nom de Gary Kildall
a écrit un système d'exploitation
pour de petits ordinateurs
construits autour de la puce 8080 d'Intel.
Il l'a appelé CP/M.

<!-- S12 -->
CP/M désignait ses lecteurs par des lettres.
Le premier lecteur était A, le deuxième B,
et ainsi de suite.
Tu tapais A:, et tu travaillais
sur le premier lecteur.

<!-- S13 -->
À la fin des années 1970,
CP/M était le système standard
des micro-ordinateurs professionnels,
et une foule de programmes
avaient été écrits pour lui.

<!-- S14 -->
En 1980, Tim Paterson,
chez Seattle Computer Products,
avait besoin d'un système d'exploitation pour le 8086.
CP/M pour cette puce prenait du retard.

<!-- S15 -->
Alors il a écrit le sien,
et a fait exprès de le faire fonctionner comme CP/M,
pour que les programmes CP/M
puissent être portés sans trop d'effort.

<!-- S16 -->
Il l'a appelé QDOS :
« Quick and Dirty Operating System », autrement dit, bricolé à la va-vite.

<!-- S17 -->
Microsoft l'a racheté
et en a fait MS-DOS.
IBM l'a proposé avec son nouveau PC en 1981,
sous le nom de PC DOS.
Les lettres de lecteur sont arrivées
avec tout le reste.

<!-- S18 -->
Donc, la première chose à savoir sur DOS,
c'est qu'il a été conçu pour être compatible
avec quelque chose de plus ancien.
La compatibilité n'est pas un fardeau
qui serait venu s'ajouter plus tard.
Elle était là dès le premier jour.

<!-- S19 -->
Pendant ce temps, une autre idée
existait déjà depuis des années.
Unix, né aux Bell Labs
en 1969,
n'avait aucune lettre de lecteur.

<!-- S20 -->
Tout partait d'une seule arborescence,
avec une seule racine.
Un deuxième disque ne recevait pas de nouveau nom.
Il était simplement rattaché
quelque part dans l'arborescence,
comme si c'était un dossier de plus.

<!-- S21 -->
Linux et macOS fonctionnent toujours ainsi.
Deux réponses différentes
à la même question,
et les deux sont toujours là.

<!-- S22 -->
Donc, en 1983, le disque dur était C.
Mais ce n'était qu'une convention.
Rien dans le matériel ne disait
que le disque dur devait être C.

<!-- S23 -->
Au Japon, on en a la preuve.
Les ordinateurs PC-98 de NEC
ont dominé le marché japonais
des années 1980 jusqu'au milieu des années 1990.
Ils tournaient sous leur propre version de MS-DOS,
et plus tard de Windows.

<!-- S24 -->
Sur un PC-98, A n'était pas réservé aux disquettes.
Si tu démarrais l'ordinateur sur une disquette,
la disquette était A.
Si tu le démarrais sur le disque dur,
le disque dur était A.
Les disquettes venaient après.

<!-- S25 -->
Finalement, le Japon a suivi lui aussi.
Quand le PC-98 a cédé la place
aux PC compatibles IBM,
à la fin des années 1990,
le disque dur est devenu C là-bas aussi.

<!-- S25b -->
Donc C n'a jamais été une loi de la nature.
C'était juste la lettre libre suivante
sur un ordinateur américain.
La vraie question, c'est pourquoi elle est restée.

<!-- S26 -->
Et la réponse, c'est tout
ce qui a été écrit ensuite.

<!-- S27 -->
Pendant les années 1980 et 1990,
d'innombrables programmes, installeurs
et scripts ont été écrits
par des gens qui savaient
que le disque dur était C.
Alors ils ont écrit C: en dur dans le code.

<!-- S28 -->
Installe-toi ici.
Range tes paramètres là.
Cherche ce fichier
dans le dossier Windows sur C.

<!-- S29 -->
En fait, Windows offre aux programmes un moyen
de demander où se trouve le système.
Dans Windows NT, un paramètre
appelé SystemDrive
existe depuis le début des années 1990.

<!-- S30 -->
Mais un programme qui ne pose jamais la question
marche quand même parfaitement,
tant que la réponse est C.
Et pour presque tout le monde, c'était le cas.

<!-- S31 -->
C'est comme ça qu'une habitude devient une dépendance.
Chaque programme qui comptait sur C
rendait un peu plus coûteux
le fait d'avoir un lecteur système autre que C.

<!-- S32 -->
Et quand ce n'était pas C, ça cassait.
À l'époque de Windows XP,
ceux qui installaient Windows
sur une deuxième partition
se retrouvaient souvent avec Windows sur D ou E.

<!-- S33 -->
Windows lui-même s'en sortait.
Beaucoup d'autres logiciels, non.
Des programmes s'installaient
au mauvais endroit,
ou ne trouvaient plus leurs propres fichiers.

<!-- S34 -->
Depuis Windows Vista,
quand tu installes depuis un DVD ou une clé USB,
l'installeur évite discrètement tout ça.
Quelle que soit la partition où Windows atterrit,
Windows verra cette partition comme C.

<!-- S35 -->
Autrement dit, Microsoft a arrêté
de lutter contre la convention
et s'est mis à l'imposer.

<!-- S36 -->
Et les lettres A et B ?
Elles ne sont pas interdites.
Windows te laisse les attribuer
à presque n'importe quel disque.
Certains utilisent discrètement B:
pour leur disque de sauvegarde.

<!-- S37 -->
Mais de lui-même, Windows
les réserve encore aux lecteurs de disquettes,
au cas où il en apparaîtrait un quand même,
et donne à tous les autres disques
une lettre à partir de C.

<!-- S38 -->
Et maintenant, le plus bizarre.
En 1993, Microsoft a sorti
un nouveau système d'exploitation,
conçu à partir de zéro.
Windows NT.

<!-- S39 -->
Toutes les versions de Windows depuis XP,
y compris celle que tu utilises aujourd'hui,
reposent dessus.
Et tout au fond de NT,
les disques n'ont pas de lettre du tout.

<!-- S40 -->
Pour le système lui-même,
ton disque est un périphérique
avec un nom long et terne,
quelque chose comme
\Device\HarddiskVolume3.

<!-- S41 -->
Et C: ?
C: n'est qu'un raccourci.
Un lien symbolique,
rangé dans une liste interne de noms,
qui pointe vers ce périphérique.

<!-- S42 -->
Il est là pour que les programmes
qui attendent des chemins à la DOS
trouvent toujours ce qu'ils cherchent.
La lettre n'est pas le disque.
C'est une étiquette collée à l'extérieur.

<!-- S43 -->
D'une certaine façon, C: est un déguisement.
Windows l'enfile
pour les programmes écrits dans les années 1980,
et pour tout ce qui les a copiés.

<!-- S44 -->
Et comme ce n'est qu'une étiquette,
Windows peut s'en passer.
Depuis Windows 2000,
tu peux monter un disque dans un dossier,
exactement comme le fait Unix.
En partie parce que vingt-six lettres
ne suffisaient tout simplement pas
pour certaines machines.

<!-- S45 -->
Ça marche.
Mais ça ne s'intègre jamais tout à fait.
Certains logiciels supposent encore
que chaque disque a une lettre.

<!-- S46 -->
Demande à un tel programme combien d'espace il reste
dans ce dossier,
et il regarde le début du chemin.
Il voit C.
Alors il annonce l'espace libre sur C,
et non sur le disque où il écrit réellement.

<!-- S47 -->
Alors, pourquoi ton disque dur s'appelle-t-il encore C ?
Pas à cause des disquettes.
Elles expliquent seulement
d'où vient la lettre.

<!-- S48 -->
C'est encore C parce que pendant quarante ans,
les logiciels ont été écrits par des gens
qui partaient du principe que ce serait C.
Tenir cette promesse
ne coûte presque rien à Microsoft.
La rompre coûterait quelque chose à tout le monde.

<!-- S49 -->
C'est comme ça que les vieilles choses survivent
en informatique.
Pas parce que personne ne savait construire
quelque chose de mieux,
mais parce qu'on a tellement construit par-dessus
qu'elles sont discrètement devenues
une partie des fondations.

<!-- S50 -->
Les lecteurs de disquettes ont disparu depuis longtemps.
Mais leurs places, A et B,
sont toujours laissées libres,
comme des sièges gardés pour des invités
qui ont cessé de venir
il y a une génération.

<!-- S51 -->
Alors voici une question pour toi.
Est-ce qu'un de tes lecteurs utilise A: ou B: ?
Et as-tu déjà eu Windows installé
sur un autre lecteur que C: ?
Dis-le-moi dans les commentaires.
