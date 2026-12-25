<!-- S01 -->
En novembre 2026,
Microsoft avait une bonne nouvelle
pour les utilisateurs de Windows 11.
L'Explorateur de fichiers, disait-il,
était devenu nettement plus rapide.

<!-- S02 -->
L'entreprise avait enfin découvert
pourquoi il n'arrêtait pas de se figer,
de ramer et d'afficher
des indicateurs de chargement sans fin.

<!-- S03 -->
Et la solution ?
Une bonne partie des opérations qui peuvent nécessiter
le réseau ou le disque
ont été retirées du thread
qui fait tourner l'interface utilisateur.

<!-- S04 -->
Attends.
Ils faisaient vraiment ça
dans le thread de l'interface ?

<!-- S05 -->
Apparemment, oui.
Vérifier si un fichier était disponible
sur OneDrive pouvait bloquer
le thread même qui dessine la fenêtre
et répond à tes clics.

<!-- S06 -->
Pour la plupart des programmeurs
qui créent des applications graphiques,
c'est l'une des toutes premières règles
qu'ils apprennent.

<!-- S07 -->
Alors comment l'une des plus grandes
entreprises de logiciels au monde
en arrive-t-elle à corriger ça en 2026,
dans l'un de ses programmes les plus utilisés ?
Et pourquoi la solution n'est-elle pas aussi simple que
« il suffit d'utiliser un autre thread » ?

<!-- S08 -->
Commençons par les bases.
La plupart des applications graphiques
ont un seul thread principal
pour l'interface utilisateur.

<!-- S09 -->
Il gère les clics de souris,
la saisie au clavier et les événements de fenêtre,
et il tient à jour
ce que tu vois à l'écran.

<!-- S10 -->
Tu cliques sur un dossier.
L'application doit détecter le clic,
ouvrir le dossier, afficher son contenu,
et rester prête pour ce que tu feras ensuite.

<!-- S11 -->
Tout ça passe par le thread d'interface.
Et un thread ne peut faire
qu'une chose à la fois.

<!-- S12 -->
S'il se met à attendre quelque chose de lent,
il ne peut pas réagir à ta souris
pendant qu'il attend.
La fenêtre est toujours là,
mais elle ne réagit plus.

<!-- S13 -->
Tu cliques.

<!-- S13b -->
Rien ne se passe.

<!-- S13c -->
Tu cliques encore.

<!-- S13d -->
Toujours rien.

<!-- S14 -->
Au bout d'environ cinq secondes,
Windows décide
que la fenêtre ne répond pas,
et l'indique dans sa barre de titre.

<!-- S15 -->
Ton processeur est peut-être presque inactif.
Ton SSD va peut-être parfaitement bien.
Peu importe.
Le seul thread qui te parle
est occupé à attendre.

<!-- S16 -->
C'est pourquoi l'une des premières règles
pour concevoir une interface graphique est :
ne jamais faire attendre le thread d'interface
pour quoi que ce soit qui pourrait être lent.

<!-- S17 -->
Un disque lent. Un lecteur réseau.
Un serveur distant. Un gros calcul.
Ce travail-là a sa place ailleurs,
dans un thread en arrière-plan,
ou dans un appel asynchrone.

<!-- S18 -->
Que tu aies commencé avec C++ Builder,
Qt ou une appli Android,
tu es tombé sur cette règle très tôt.

<!-- S19 -->
Android vérifie même qu'elle est respectée.
Si le thread principal d'une appli ne répond pas
aux commandes pendant environ cinq secondes,
le système propose de fermer l'appli.

<!-- S20 -->
Parce que les utilisateurs se fichent
de l'importance du travail en cours.
Si un clic ne fait rien,
l'application paraît cassée.

<!-- S21 -->
Alors pourquoi ne pas simplement déplacer
toutes les opérations longues vers un autre thread
et en finir ?

<!-- S22 -->
Parce que le thread en arrière-plan
peut trouver la réponse,
mais il ne peut pas simplement intervenir dans la fenêtre
et la modifier.
Il doit renvoyer le résultat
au thread d'interface.

<!-- S23 -->
Et le temps que la réponse arrive,
elle n'est peut-être plus utile.
Tu es peut-être déjà
dans un autre dossier.
Le programme doit s'en rendre compte,
et jeter l'ancienne réponse.

<!-- S24 -->
Pendant ce temps, l'interface
doit afficher quelque chose.
Un espace réservé. Une roue de chargement.
Un élément de menu qui dit « chargement ».

<!-- S25 -->
Déplacer le travail vers un autre thread,
c'est la partie facile.
Le plus dur, c'est de prévoir
ce qui se passe
quand tu ne connais pas encore la réponse.

<!-- S26 -->
Garde ça en tête,
parce que c'est exactement
là que l'Explorateur de fichiers a coincé.

<!-- S27 -->
L'explication est venue d'Ian LeGrow,
vice-président de Microsoft
chargé du cœur de Windows,
qui répondait à des questions à Microsoft Ignite.

<!-- S28 -->
Par exemple, une question
que l'Explorateur n'arrêtait pas de se poser.
Selon les mots de LeGrow :
« Oh, ce fichier OneDrive,
il est disponible ou pas ?
Je vais vérifier ça sur le réseau. »

<!-- S29 -->
Réfléchis à ce que ça veut dire.
Tu ouvres un dossier.
Certains des fichiers qu'il contient
n'existent peut-être que dans le cloud.

<!-- S30 -->
Pour le savoir, il peut falloir passer par le réseau.
Et si cette vérification tourne sur le thread d'interface,
toute la fenêtre attend la réponse.

<!-- S31 -->
LeGrow a aussi mentionné des vérifications de disque
et d'autres opérations
qui peuvent devoir accéder
au stockage ou au réseau.

<!-- S32 -->
La même chose se produisait
dans le menu contextuel.
Certains de ses éléments
affichaient « chargement, chargement,
chargement, chargement »,
parce qu'ils allaient chercher des choses
sur le réseau.

<!-- S33 -->
Comme l'a décrit
le site tech Windows Latest,
le menu grandissait
et se décalait sous le curseur
à mesure que ces éléments se chargeaient,
si bien que les gens cliquaient sur le mauvais.

<!-- S34 -->
C'est la partie difficile de tout à l'heure.
Le menu est apparu
avant de savoir ce qu'il contenait,
puis s'est réorganisé
sous ton curseur.

<!-- S35 -->
Ce n'est pas seulement lent.
C'est désagréable à utiliser.

<!-- S36 -->
LeGrow a décrit la correction
comme un grand nettoyage.
Beaucoup de choses qui peuvent nécessiter
le réseau ou une vérification du disque
ont été déplacées vers des threads séparés.

<!-- S37 -->
Microsoft affirme que ça a éliminé
environ 80 %
des causes de blocage dans l'Explorateur.

<!-- S38 -->
Note bien ce que ce chiffre veut dire.
Il ne signifie pas que l'Explorateur
est 80 % plus rapide.
Il signifie que 80 %
des causes de blocage
ont disparu.

<!-- S39 -->
Il reste donc des blocages.
Et pour l'instant, personne hors de Microsoft
n'a mesuré
à quel point ça aide vraiment.

<!-- S40 -->
Mais regarde en quoi consiste la correction.
Pas un nouveau moteur de rendu.
Pas un nouveau système de fichiers.
Juste sortir les opérations longues du thread
qui maintient la fenêtre en vie.

<!-- S41 -->
Alors comment ce travail
s'est-il retrouvé là au départ ?
Pas besoin de deviner.
LeGrow l'a dit directement :

<!-- S42 -->
« Ce qui s'est passé avec le temps,
c'est que des choses ont été ajoutées au thread d'interface
alors qu'elles n'auraient pas dû y être. »

<!-- S43 -->
Avec le temps.
Personne n'a décidé un beau jour
que l'interface
attendrait le réseau.

<!-- S43b -->
Une entreprise avec autant d'argent
et d'expérience
n'a pas simplement oublié une règle
que les débutants apprennent très tôt.
Elle s'en est éloignée,
un petit ajout après l'autre.

<!-- S44 -->
L'Explorateur de fichiers a des décennies d'histoire.
Ce n'est pas juste une fenêtre
qui montre les fichiers de ton SSD.

<!-- S45 -->
Il gère les emplacements réseau,
le stockage cloud, les aperçus,
les détails des fichiers, les menus contextuels,
et beaucoup d'autres parties de Windows.

<!-- S46 -->
Chacune a été ajoutée
par quelqu'un, à un moment donné,
et chaque ajout
semblait sans doute inoffensif à lui seul.

<!-- S47 -->
On prend un raccourci.
Une dépendance devient permanente.
Un composant qui était simple au départ
finit par être responsable
de dix choses sans rapport entre elles.

<!-- S48 -->
Un composant en appelle un autre.
Celui-ci interroge encore autre chose.
Et quelque part plus loin dans la chaîne,
un appel d'apparence innocente
attend le réseau.

<!-- S49 -->
Tout fonctionne encore
la plupart du temps,
alors personne ne veut prendre le risque
d'y toucher.

<!-- S50 -->
Et les gens l'avaient bien remarqué.
En 2021, avant même la sortie de Windows 11,
un testeur sur les forums de Microsoft
disait que les dossiers OneDrive dans l'Explorateur
mettaient une éternité à s'ouvrir,
et se figeaient parfois.

<!-- S51 -->
Microsoft a bien essayé
de rendre l'Explorateur plus rapide en apparence.
En 2025, l'entreprise a commencé à tester
le chargement de l'Explorateur en arrière-plan,
avant même que tu l'ouvres.
Et en juin 2026,
une mise à jour a accéléré son lancement.

<!-- S52 -->
Ça fait apparaître la fenêtre plus tôt.
Mais ça n'aide pas
quand tu fais un clic droit sur un fichier
et qu'un élément du menu part chercher
quelque chose sur le réseau.

<!-- S53 -->
Il y a une différence
entre faire en sorte qu'une application
ait l'air plus rapide,
et éliminer la cause
de ses blocages à répétition.

<!-- S54 -->
Et c'est là que l'histoire devient
plus intéressante qu'une affaire de threads.
Il n'y a rien de mal à ce que
l'Explorateur de fichiers connaisse OneDrive.

<!-- S55 -->
Afficher une petite icône de nuage
à côté d'un fichier, c'est de l'intégration.
C'est ce qu'on attend
d'un gestionnaire de fichiers moderne.

<!-- S56 -->
Le problème commence
quand le fait que OneDrive réponde ou non
décide si l'Explorateur
peut te répondre.
Ce n'est plus de l'intégration.
C'est de la dépendance.

<!-- S57 -->
Un gestionnaire de fichiers peut travailler
avec un service cloud.
Il ne devrait pas avoir besoin de ce service
juste pour ouvrir un dossier
ou afficher un menu.

<!-- S58 -->
Interroge le cloud, bien sûr.
Mais ne l'attends pas.
Montre ce que tu sais déjà,
et complète le reste
quand la réponse arrive.

<!-- S59 -->
Si le réseau est lent,
l'icône de nuage peut apparaître
un instant plus tard.
La fenêtre, non.

<!-- S60 -->
Le vrai problème, donc,
ce n'était pas que Microsoft
ne savait pas comment rendre
l'Explorateur de fichiers rapide.

<!-- S61 -->
Microsoft fait Windows,
les outils que les gens utilisent
pour créer des applications Windows,
et la documentation
qui leur dit
de ne pas bloquer le thread d'interface.

<!-- S62 -->
Le problème, c'est
qu'une règle d'ingénierie de base
n'a pas été appliquée systématiquement
à mesure que le logiciel évoluait.

<!-- S63 -->
Une interface réactive
ne devrait pas être quelque chose qu'on annonce
comme une amélioration des performances.
Ce devrait être une exigence
que chaque nouvelle fonction doit respecter.

<!-- S64 -->
Parfois, la meilleure amélioration
n'est pas une fonction de plus.
Pas un assistant de plus,
un panneau de recommandations de plus,
ou un menu redessiné de plus.

<!-- S65 -->
Parfois, il s'agit simplement de s'assurer
que quand quelqu'un clique sur un dossier,
l'application ne passe pas
les trois secondes suivantes
à attendre le réseau.

<!-- S66 -->
Microsoft affirme
l'avoir désormais fait en grande partie pour l'Explorateur.
Si ça se confirme, c'est une bonne nouvelle.
On verra ce que ça donne à l'usage
quand ça arrivera chez tout le monde.

<!-- S67 -->
Mais la leçon dépasse
un simple gestionnaire de fichiers.
Un logiciel ne reste pas bon
juste parce que chaque fonction marche.
Il reste bon quand les règles
s'appliquent à la centième fonction
autant qu'à la première.

<!-- S68 -->
Alors voici une question pour toi.
Quel programme sur ton ordinateur
se fige encore quand il ne devrait pas,
et à ton avis,
qu'est-ce qu'il attend ?
Dis-le-moi dans les commentaires.
