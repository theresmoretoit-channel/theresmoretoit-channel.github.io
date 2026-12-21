<!-- S01 -->
En novembre 2026, une rumeur a circulé en ligne.
Un des grands labos d'IA, disait-elle,
aurait discrètement cassé RSA,
l'un des plus vieux verrous
qu'Internet utilise encore.

<!-- S02 -->
Elon Musk a répondu :
«J'ai entendu ça de plusieurs personnes.»
Un informaticien réputé a écrit
qu'il était «pratiquement certain»
que les labos détenaient des découvertes explosives
pour la cryptographie.

<!-- S03 -->
Puis, le 2 décembre,
la Maison-Blanche, la NSA et la CISA
ont publié une déclaration commune.
Des entreprises américaines d'IA, disait-elle,
avaient signalé des découvertes
qui touchent une partie de la cryptographie
utilisée aujourd'hui.

<!-- S04 -->
Quelle cryptographie ?
Elles ne l'ont pas dit.

<!-- S05 -->
Alors, l'IA est-elle encore loin
de casser le chiffrement d'Internet ?
Commençons par la partie
qu'on peut vraiment mesurer.

<!-- S06 -->
En septembre 2026,
un record public est tombé.
Un chercheur qui utilisait Claude,
le modèle d'IA d'Anthropic,
sur les ordinateurs d'Anthropic,
a décomposé le plus grand nombre RSA
jamais décomposé publiquement.

<!-- S08 -->
Pour comprendre ce que veut dire ce record,
il faut voir ce qu'est vraiment RSA.

<!-- S09 -->
Prends deux nombres premiers
et multiplie-les entre eux.
C'est facile.
Un téléphone le fait avec des nombres énormes
en une fraction de seconde.

<!-- S10 -->
Maintenant, fais-le à l'envers.
Voici le produit.
Trouve les deux nombres premiers.

<!-- S11 -->
Pour 15, c'est 3 fois 5.
Pour un nombre de 617 chiffres,
personne ne connaît de moyen rapide.

<!-- S11b -->
Pourquoi faut-il des nombres premiers ?
Un nombre premier ne peut pas se décomposer
en un produit de nombres plus petits.
Donc le produit de deux grands nombres premiers
ne se décompose que d'une seule façon :
en ces deux-là, justement.
Il n'y a aucun petit facteur à trouver d'abord.

<!-- S11c -->
Et tu ne peux pas simplement tous les essayer.
Le nombre de nombres premiers de cette taille
est environ un 1 suivi de 305 zéros.
C'est bien plus qu'il n'y a d'atomes
dans tout l'univers.

<!-- S12 -->
Voilà toute l'astuce.
Le grand nombre est public.
Les deux nombres premiers restent secrets.
Celui qui les connaît peut signer en ton nom
et lire ce qu'on t'a envoyé.

<!-- S13 -->
Un nombre de 617 chiffres comme celui-là
s'appelle RSA-2048.
Des clés de cette taille servent encore tous les jours,
par exemple dans beaucoup de certificats
avec lesquels les sites web prouvent qui ils sont.

<!-- S14 -->
Donc le moyen le plus direct de casser RSA,
c'est de décomposer ce nombre public
en ses deux nombres premiers.
C'est là-dessus que portent les records.

<!-- S15 -->
Les gens essaient
depuis près de cinquante ans.
Et il existe un classement tenu à jour :
une liste de nombres publiés comme défis,
chacun plus grand que le précédent.

<!-- S16 -->
En février 2020,
une équipe de six chercheurs
a décomposé un nombre de 829 bits.
Ça a demandé l'équivalent
de 2700 ans de calcul
sur un seul cœur de processeur,
le tout réparti sur de nombreuses machines.

<!-- S17 -->
Puis plus rien.
Pendant six ans,
ce record a tenu.

<!-- S18 -->
Le 3 septembre 2026,
il est tombé.
Eric Lu,
avec un agent d'IA appelé Devin,
a décomposé un nombre de 862 bits.

<!-- S19 -->
Seize jours plus tard,
il est tombé de nouveau.
Steve Weis, avec Claude,
en a décomposé un de 896 bits.

<!-- S20 -->
Six ans de rien,
puis deux records en seize jours,
tous les deux avec l'IA.

<!-- S21 -->
Si tu ne regardes que ça,
la suite paraît évidente.

<!-- S22 -->
Mais regarde ce que l'IA a vraiment fait.

<!-- S23 -->
Les deux records reposent sur la même méthode :
le crible algébrique général.
C'est le meilleur moyen connu
de décomposer un grand nombre,
et ça l'est depuis les années 1990.

<!-- S24 -->
Aucune des deux IA n'en a trouvé de nouvelle.
Lu a écrit qu'il n'y avait
pratiquement aucune avancée algorithmique.
Weis a écrit que le travail n'avait pas
vraiment amélioré la méthode elle-même.

<!-- S25 -->
Ce que l'IA a fait, c'est de l'ingénierie.
Elle a réécrit le logiciel
pour qu'il tourne sur des puces graphiques
au lieu de processeurs ordinaires.

<!-- S26 -->
Puis elle a lancé le calcul
dans les temps morts entre d'autres tâches,
sur des machines qui, sinon,
seraient restées inutilisées.

<!-- S27 -->
Weis a utilisé jusqu'à 2048 puces,
pendant une dizaine de jours.
Le calcul de Lu aurait coûté
environ 400 000 dollars au prix du marché.

<!-- S28 -->
C'est un vrai progrès.
Dans les deux cas, un chercheur et une IA
ont adapté un logiciel spécialisé
à du nouveau matériel,
et battu un record vieux de six ans.

<!-- S29 -->
Mais c'est la même vieille méthode,
qui va juste plus vite.
Et à force d'aller plus vite, on se heurte à un mur.

<!-- S30 -->
Chaque bit en plus
n'ajoute pas une quantité fixe de travail.
Le travail augmente beaucoup plus vite
que le nombre lui-même.

<!-- S31 -->
Passer de 896 bits à 1024
rend la tâche environ 30 fois plus dure.
Lu a estimé que décomposer
un nombre de 1024 bits aujourd'hui
coûterait environ 30 millions de dollars.

<!-- S32 -->
Et passer de 1024 à 2048,
la taille qui protège vraiment le web,
la rend encore
environ un milliard de fois plus dure.

<!-- S33 -->
Un milliard de fois 30 millions de dollars.
C'est des centaines de fois
l'économie mondiale tout entière.

<!-- S34 -->
Les deux chercheurs l'ont dit clairement.
Leurs records ne menacent pas
les clés standard de 2048 bits d'aujourd'hui.

<!-- S35 -->
Donc, selon ce critère,
l'IA en est encore très loin.

<!-- S36 -->
Mais il y a deux hics.

<!-- S37 -->
Le premier, ce sont les vieilles clés.
Weis a écrit que son calcul montre
que les clés de 1024 bits sont désormais à la portée
de beaucoup d'organisations
qui ont des parcs de puces graphiques
à l'échelle d'un centre de données.

<!-- S38 -->
Ces clés ont été retirées il y a des années.
Mais retirées, ça ne veut pas dire disparues.
Certains vieux appareils et systèmes
les utilisent encore,
et on ne peut pas toujours les mettre à jour.

<!-- S38b -->
Si tu utilises encore toi-même une clé de 1024 bits,
par exemple une vieille clé de connexion SSH,
c'est le bon moment pour la remplacer.

<!-- S39 -->
En novembre 2026,
Google DeepMind a annoncé
que des agents d'IA avaient trouvé de nouvelles façons
d'attaquer justement ces clés.

<!-- S40 -->
L'une s'en prenait à la façon dont RSA signe,
sans même décomposer le nombre.
Sur le papier, elle rendait la falsification d'une signature
environ 1600 fois moins chère,
dans un cas bien particulier.
Mise en pratique, sur un test connu,
elle a divisé le travail
par trois et demi environ.

<!-- S41 -->
L'autre s'en prenait bien aux nombres.
Quand tu décomposes déjà
beaucoup de clés de cette taille,
en décomposer une de plus coûterait
environ 30 fois moins cher.
Là encore, seulement sur le papier.

<!-- S42 -->
Aucune des deux ne touche aux clés de 2048 bits.
Mais remarque ce qui a changé.
Cette fois, l'IA ne s'est pas contentée
de faire tourner plus vite une vieille méthode.
Elle a trouvé une meilleure approche mathématique.
Sur le papier, du moins.

<!-- S43 -->
Et c'est ça, le deuxième hic.

<!-- S44 -->
Tout ce qu'on a mesuré jusqu'ici
suppose que la méthode reste la même.
Seul le matériel s'améliore.

<!-- S45 -->
Personne n'a jamais prouvé
que décomposer de grands nombres est difficile.
On sait seulement que personne
n'a encore trouvé de moyen rapide.

<!-- S46 -->
Et on a déjà été surpris.

<!-- S47 -->
En 1977, les trois inventeurs de RSA
ont lancé un défi dans Scientific American :
un message verrouillé avec un nombre
de 129 chiffres.

<!-- S48 -->
L'un d'eux, Ron Rivest,
a estimé que décomposer
un nombre à peu près de cette taille prendrait
40 millions de milliards d'années.

<!-- S49 -->
Dix-sept ans plus tard,
c'était fait.

<!-- S50 -->
En 1994,
environ 600 bénévoles ont travaillé ensemble.
Le calcul lui-même a pris huit mois.
Le message caché disait :
«Les mots magiques sont squeamish ossifrage.»

<!-- S51 -->
Les ordinateurs étaient devenus plus rapides, oui.
Mais surtout, la méthode avait changé.
L'estimation ne s'est pas juste trompée de quelques bits.
Elle s'est trompée
parce que quelqu'un a eu une meilleure idée.

<!-- S52 -->
Donc «loin» ou «près»,
ça ne se mesure pas vraiment en bits.
Une meilleure méthode
n'est ni un bit plus près, ni un bit plus loin.
Soit elle existe,
soit elle n'existe pas.

<!-- S53 -->
Et c'est là que la rumeur revient.

<!-- S54 -->
Le scientifique qui avait dit
«pratiquement certain»
a ajouté plus tard que ce dont il était sûr
restait bien en deçà d'un moyen rapide
de factoriser de grands nombres.
Une rumeur, a-t-il écrit,
est une rumeur est une rumeur.

<!-- S55 -->
Mais le 5 décembre,
Anthropic et OpenAI
ont publié une déclaration commune.

<!-- S56 -->
Des chercheurs des deux entreprises,
chacun de leur côté,
avaient trouvé des failles
«dans une partie de la cryptographie
qui protège Internet»,
en testant des modèles
qui ne sont pas encore publics.

<!-- S56b -->
Ils les avaient signalées
au gouvernement américain.
C'étaient les découvertes
à l'origine de la déclaration du 2 décembre.

<!-- S57 -->
Ces failles, ont-ils écrit,
«sont dans les mathématiques sous-jacentes
et ont toujours existé».

<!-- S58 -->
Ils ont dit que ces découvertes
ne sont pas une menace immédiate pour le public,
et qu'elles ne touchent pas
les nouvelles normes post-quantiques,
qui «reposent sur d'autres principes mathématiques
qui n'ont pas les mêmes failles».

<!-- S58b -->
Ils n'ont pas dit
quelle cryptographie est concernée.
Et ils ne rendront pas leur méthode publique.

<!-- S59 -->
Ils ont dit encore une chose.
Les deux entreprises avancent
le passage de leurs propres systèmes
à la cryptographie post-quantique,
conçue pour résister aux futurs ordinateurs quantiques.
Il était prévu dans plusieurs années,
ce sera au premier semestre 2027.

<!-- S59b -->
Et les ordinateurs quantiques, là-dedans ?
En 1994, un mathématicien, Peter Shor,
a trouvé un moyen rapide de décomposer les grands nombres.
Mais il faut un grand ordinateur quantique,
et personne n'en a encore construit d'assez grand.

<!-- S59c -->
La cryptographie post-quantique, ce sont de nouveaux verrous,
fondés sur d'autres maths,
qu'aucune méthode connue ne permet de crocheter vite,
quel que soit le type d'ordinateur.

<!-- S60 -->
Rien de tout ça ne dit que RSA est cassé.
Ça nous dit seulement ce que les deux entreprises
font de leurs propres systèmes.

<!-- S63 -->
Alors, l'IA est-elle encore loin
de casser le chiffrement d'Internet ?

<!-- S64 -->
Par la force brute,
c'est hors de portée, et de loin.
Avec une nouvelle idée,
personne en dehors des labos ne le sait.

<!-- S65 -->
Donc la vraie question n'est pas
à quel point le verrou est dur à crocheter aujourd'hui.
C'est à quelle vitesse on peut changer les verrous,
une fois que quelqu'un aura trouvé l'idée.

<!-- S66 -->
Alors voici une question pour toi.
Si un labo trouvait un moyen
de casser le chiffrement que tout le monde utilise,
devrait-il publier la méthode
ou la garder secrète ?
Dis-le-moi dans les commentaires.
