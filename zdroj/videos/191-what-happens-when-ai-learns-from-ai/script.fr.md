<!-- S01 -->
Ce paragraphe parle de clochers d'églises.
Qui les a construits dans l'Angleterre médiévale,
et comment.

<!-- S02 -->
Des chercheurs ont donné un texte comme celui-ci
à un petit modèle d'IA
et lui ont demandé de continuer à écrire.

<!-- S03 -->
Puis ils ont entraîné un nouveau modèle
sur ce que le premier avait écrit.
Puis un autre,
sur ce qu'avait écrit le deuxième.

<!-- S04 -->
Neuf générations plus tard,
face au même paragraphe,
le modèle a écrit ceci.

<!-- S05 -->
Lièvres à queue noire.
Lièvres à queue blanche.
Lièvres à queue bleue.
Lièvres à queue rouge.
Lièvres à queue jau...
et l'extrait s'arrête là, au milieu d'un mot.

<!-- S06 -->
Pour être honnête, le premier modèle
n'était pas terrible non plus.
Il est minuscule,
et il se trompait sur les églises
dès le départ.

<!-- S07 -->
Mais les erreurs ne sont pas le sujet.
Le sujet, c'est la dérive.
Chaque génération a appris
de la précédente,
et à chaque fois,
quelque chose s'est perdu.

<!-- S08 -->
Alors pourquoi un modèle oublie-t-il
ce qu'il savait autrefois ?
Et qu'est-ce qu'il oublie en premier ?

<!-- S09 -->
Il ne devient pas fou du jour au lendemain.
D'abord, il oublie discrètement
les choses rares.

<!-- S10 -->
Les statisticiens appellent les valeurs rares
aux extrémités d'une distribution
« les queues ».
Avec tous ces lièvres,
c'est une coïncidence.
Mais ça tombe bien.

<!-- S11 -->
Pour voir à quelle vitesse ça arrive,
on a fait une simulation simple
du même mécanisme.
Pas l'expérience de l'article.
Juste l'idée qui est derrière.

<!-- S12 -->
Prends 10 000 mots.
Quelques-uns sont courants,
la plupart sont rares.
Écris un texte de 100 000 mots,
en utilisant chaque mot aussi souvent
qu'il apparaît vraiment.

<!-- S13 -->
Puis construis une nouvelle liste de mots
à partir de ce texte uniquement,
et sers-t'en pour écrire le texte suivant.

<!-- S14 -->
Après une seule génération,
14 % du vocabulaire
avait disparu.
Tous les mots disparus
étaient des mots rares.

<!-- S15 -->
Et voici pourquoi personne ne s'en apercevrait.
Dans un texte ordinaire, les mots perdus
ne représentent qu'environ 2 %
de tous les mots utilisés.

<!-- S16 -->
Dans cette simulation,
dès qu'un mot sort des données,
il ne peut plus être transmis.
La génération suivante ne le voit jamais,
donc elle ne l'apprend jamais.

<!-- S17 -->
Voilà tout le problème
en une seule phrase.
Un modèle ne voit jamais qu'un échantillon,
et un échantillon ne montre jamais tout.

<!-- S18 -->
Voici la façon la plus claire de le voir.
La forme la plus célèbre des statistiques,
la courbe en cloche.
La plupart des valeurs sont au milieu,
et de moins en moins vers les extrémités.

<!-- S19 -->
Tires-en 100 points.
Calcule une nouvelle courbe à partir de ces points.
Tire 100 nouveaux points
de cette courbe.
Et recommence.

<!-- S20 -->
À chaque fois,
la nouvelle courbe est
un peu trop large,
ou un peu trop étroite.
Du pur hasard.
Ça devrait s'équilibrer.

<!-- S21 -->
Eh bien non.
Après 50 générations,
dans un essai typique,
les valeurs éloignées du milieu
étaient devenues plus de 20 fois plus rares
qu'au départ.

<!-- S22 -->
Après 100 générations,
la variance de la courbe
n'était plus qu'à un peu plus d'un tiers
de sa valeur de départ.

<!-- S23 -->
Et maintenant, le plus étrange.

<!-- S24 -->
On a lancé le tout
10 000 fois.
Et si tu fais la moyenne de la variance
sur tous ces essais,
elle reste exactement là où elle a commencé.

<!-- S25 -->
Ce n'est pas une bizarrerie de notre simulation.
Pour ce genre d'échantillonnage répété,
c'est mathématiquement garanti.
Et pourtant, presque tous les essais
sont en train de s'effondrer.

<!-- S26 -->
Essai après essai,
les courbes se resserrent.
Et chacune dérive ailleurs.
L'une finit par ici.
Une autre, par là.

<!-- S27 -->
La moyenne reste stable
parce qu'une poignée d'essais
s'élargissent énormément
et compensent
tous ceux qui rétrécissent.

<!-- S28 -->
Après 1 000 générations,
96 essais sur 100
étaient tombés sous un dixième
de leur variance de départ.

<!-- S29 -->
Pour ce modèle simple,
des chercheurs ont démontré
comment ça se termine.
Avec une probabilité de un,
la variance tend vers zéro.
Chaque essai devient un pic unique et étroit.
Juste un pic différent à chaque fois.

<!-- S30 -->
Donc la moyenne ne ment pas, à proprement parler.
Elle décrit un monde
où aucun essai ne finit par se retrouver.

<!-- S31 -->
Et c'est pour ça que c'est si difficile à repérer.
Chaque génération ressemble
presque exactement à la précédente.
Chaque pas est minuscule,
et pourrait aller dans un sens comme dans l'autre.

<!-- S32 -->
Mais les pas ne s'annulent pas.
Ils s'additionnent.
Et les extrémités partent en premier.

<!-- S33 -->
Voilà donc le mécanisme.
La vraie question, c'est
de savoir si cette boucle se produit vraiment.

<!-- S34 -->
Les entreprises d'IA entraînent leurs modèles
sur d'immenses instantanés du web.
Et le web se remplit
de textes écrits par l'IA.

<!-- S35 -->
Une analyse a porté sur 55 000
articles en anglais
tirés de l'une de ces archives publiques du web.
En 2025, environ la moitié des nouveaux articles
étaient écrits en majeure partie par l'IA.

<!-- S36 -->
Mais ça n'augmente plus.
Depuis environ un an,
ça tourne autour de la moitié.
Et les détecteurs d'IA signalent parfois
aussi des textes écrits par des humains,
alors prends le chiffre exact avec prudence.

<!-- S37 -->
Tu as peut-être entendu un chiffre plus élevé.
Jusqu'à 90 % de tout ce qui est en ligne
pourrait être généré par l'IA d'ici 2026.

<!-- S38 -->
Il venait d'un rapport de 2022
d'Europol, l'agence de police de l'UE.
Le chiffre reposait sur une note de bas de page
renvoyant à un livre.

<!-- S39 -->
Dans une version révisée de 2024,
la phrase a disparu.
Le rapport dit seulement
que le chapitre a été mis à jour.
Et nous sommes en 2026.

<!-- S40 -->
Autre chose à savoir.
Nous n'avons trouvé aucun cas documenté
d'un modèle d'IA commercial
qui se serait dégradé à cause de textes d'IA
sur le web.

<!-- S41 -->
Et l'expérience du début
de cette vidéo était modeste.
Un modèle minuscule, réentraîné neuf fois.
L'effondrement complet en un seul pic
a été démontré sur des modèles mathématiques plus simples.

<!-- S42 -->
Donc l'effondrement des modèles existe bel et bien
en tant que mécanisme.
Savoir s'il touche
l'IA que tu utilises aujourd'hui
reste une question ouverte.

<!-- S43 -->
La règle évidente serait donc :
tenir les textes écrits par l'IA à l'écart de l'entraînement.
Sauf que certaines entreprises d'IA
font exactement l'inverse.

<!-- S44 -->
En décembre 2024,
Microsoft a publié un modèle appelé Phi-4.
40 % du texte
sur lequel il a été entraîné
avait été écrit par d'autres modèles d'IA.

<!-- S45 -->
Exprès.
Et ça a marché.
Dans les tests de Microsoft, des passes en plus
sur le même texte écrit par l'IA
ont fait mieux que l'ajout de nouveaux textes
du web.

<!-- S46 -->
Donc l'IA peut apprendre de l'IA.
Le problème n'est pas là.

<!-- S47 -->
Ça ne veut pas dire que 40 %
soit un chiffre sûr pour tout le monde.
Ça a marché grâce à la façon
dont ce texte a été produit.

<!-- S48 -->
Il a été écrit par un modèle plus puissant
que celui qu'on entraînait.
Il a été filtré et vérifié.
Il partait de textes écrits par des humains.
Et les données humaines
sont toujours restées dans le corpus.

<!-- S49 -->
Compare ça avec la boucle
de l'article de Nature.
Là, chaque génération apprenait
de la précédente.
Rien n'était vérifié,
et dans sa version la plus radicale,
l'original était jeté.

<!-- S50 -->
Et c'est ce dernier point
qui s'avère le plus important.

<!-- S51 -->
En 2024, une autre équipe
a refait la boucle avec un seul changement.
Au lieu de remplacer les anciennes données
par les nouvelles,
l'équipe a tout gardé
et a continué d'en ajouter.

<!-- S52 -->
Quand les données étaient remplacées,
les erreurs ne cessaient de croître,
génération après génération.
Quand les données s'accumulaient,
les erreurs se stabilisaient.
D'après leurs calculs,
l'erreur ne pouvait même pas doubler.

<!-- S53 -->
Notre petite simulation va dans le même sens.
Il suffit de garder 10 nouvelles valeurs
sur 100,
et la courbe ne s'est toujours pas effondrée
après 1 000 générations.

<!-- S54 -->
La part de données d'IA utilisable sans risque
fait encore débat.
Certains chercheurs disent que ça peut être la majorité,
si elles sont filtrées.
Un article théorique soutient
que dans certains cas,
même 1 % peut nuire.

<!-- S55 -->
Mais sur un point, ils sont d'accord.
Si on écarte les données humaines d'origine,
les extrémités disparaissent.

<!-- S56 -->
Et les extrémités, ce ne sont pas que des chiffres.
Les auteurs de l'article de Nature soulignent
que les événements rares sont souvent ceux
qui comptent pour les groupes marginalisés.

<!-- S57 -->
Les textes écrits par l'IA ne disparaîtront pas
d'eux-mêmes.
Si les textes écrits par des humains doivent durer,
quelqu'un doit les conserver
et garder la trace de leur provenance.

<!-- S58 -->
Alors, si l'IA peut apprendre
de ses propres créations,
comment s'assurer
qu'elle ne finira pas par oublier
le monde qui l'a créée ?

<!-- S59 -->
Alors voici une question pour toi.
Les données générées par l'IA
devraient-elles un jour remplacer les données humaines
dans l'entraînement ?
Et si oui, où placerais-tu la limite ?
Dis-le-moi dans les commentaires.
