# Changelog

## 0.5.13

**Combats**
- **Un échec critique ne bloque plus le sort** : il coûte toujours ses PA, mais ne compte plus comme un lancer, comme dans la 1.29. Le sort n'entre pas en relance et peut être relancé dans le même tour (un sort de soutien qui rate peut être retenté tout de suite).
- **Le taux de coups critiques réel s'affiche** : à côté du taux du sort ou de l'arme (« 1/50 »), la description donne le vôtre, qui dépend de votre agilité et de vos bonus de coups critiques (« toi 1/31 »). En combat, les bonus du moment comptent aussi. Avec peu d'agilité, il est un peu moins bon que celui du sort, comme dans la 1.29.
- **Le Minotoror lance ses tofus sur les joueurs** : son Lancer de tofu vise la case devant un héros pour le frapper et le repousser, au lieu de jeter des tofus dans le vide.
- **Les héros mis KO gardent leur part** : en Relax, un héros de l'équipe tombé pendant un combat que l'équipe gagne reçoit quand même son expérience, ses kamas, son butin et ses fragments. En Hardcore, un héros qui tombe ne reçoit rien.

**Coop**
- Les règles des combats changent : la 0.5.13 ne peut jouer qu'avec la 0.5.13. Mettez tous le jeu à jour.

## 0.5.12

**Combats**
- **Fini le combat bloqué avec la Sacrifiée du Sadida** : quand la poupée lançait Sacrifice, elle mourait pendant son propre tour et plus rien ne pouvait le finir, il fallait quitter le combat. Son tour se termine maintenant tout seul. C'est vrai aussi pour un héros qui meurt sur un piège pendant son déplacement.
- **Le Coffre Animé de l'Enutrof sert enfin** : s'il est encore en vie à la fin du combat, sa prospection s'ajoute à celle de l'Enutrof, comme dans Dofus, et son sort Prospection l'augmente encore.

**Donjons**
- **Les donjons des rats reprennent les niveaux de la 1.29** : dans les donjons du Rat Noir et du Rat Blanc, chaque salle a ses monstres à un niveau fixe, comme à l'époque (Rats de Marais et Rats Croc niveau 70, Rats Batteurs et Rats Bajoie niveau 80, Rat Noir et Rat Blanc niveau 100). Avant, chaque rat tirait son niveau au hasard jusqu'à 110 ou 140, avec deux fois plus de points de vie. Les rats plus forts sont dans le repaire de Sphincter Cell, qui reprend lui aussi ses salles de la 1.29. Le jeu refait ses données au prochain lancement.

**Île des Aventuriers**
- **Le gardien se voit de loin** : une flamme orange, la couleur du phénix, brûle au-dessus de son groupe, et un point orange le montre sur la minicarte et sur la carte de la zone. Il attend à quelques pas de la statue du phénix.

**Panoplies**
- **Plus de fragments** : un combat en donne à peu près deux fois plus, et la salle du boss d'un donjon en donne 10 de plus au lieu de 5. Les pièces coûtent un peu moins cher.
- Un héros bien plus fort que le contenu garde au moins un quart des fragments, au lieu de n'en recevoir aucun.
- **Les panoplies en or et en diamant sont retirées** : leurs pièces ne donnaient aucun bonus (elles n'ont jamais pu s'obtenir dans le vrai jeu). Le forgeron ne les propose plus, et celles que vous aviez disparaissent.
- Les lignes de Prospection des objets s'affichent enfin dans leur description.

**Raccourcis**
- **Choisir les touches des sorts** : l'onglet Raccourcis des options a dix nouvelles lignes, une par case de la barre. Ctrl (ou Alt) et Maj avec la même touche donnent toujours la barre du milieu et celle du haut.

**Menu**
- Le bouton pour supprimer un personnage est maintenant toujours visible dans la liste, en discret (il n'apparaissait qu'au passage de la souris).

**Coop**
- La 0.5.12 peut jouer avec la 0.5.11, la 0.5.10 et la 0.5.9.

## 0.5.11

**Banque**
- **Fini les objets en double ou perdus** : cliquer très vite sur un objet du coffre pouvait le dupliquer, puis en faire disparaître un au dépôt suivant. Chaque objet ne passe plus qu'une fois. Les sauvegardes touchées sont réparées au lancement : un objet présent en double n'est gardé qu'une fois.
- Le coffre ne remonte plus tout en haut à chaque objet déplacé : il reste là où vous étiez.
- **Onglet Runes** : les runes de forgemagie se rangent dans le coffre du compte, pour les passer d'un personnage à l'autre. Un clic fait passer toutes les runes d'une sorte.

**Grimoire**
- **Voir un sort à chaque niveau** : des boutons de 1 à 6 en haut de la fiche montrent le sort au niveau choisi, sans le monter. L'encadré « Au niveau suivant » reste affiché.
- **Baisser un sort d'un niveau** : un lien sous le bouton de montée rend les points de ce niveau, sans tout réinitialiser.
- **Copier depuis** : copie les barres de sorts d'un autre de vos personnages de la même classe.
- La fenêtre est un peu plus grande.

**Options**
- **Icônes de sorts en couleur** (dans Affichage, décochée par défaut) : le fond des icônes prend la couleur de l'élément du sort, comme dans Dofus 3 (terre, feu, eau, air), et violet pour les sorts à plusieurs éléments.

**Coop**
- La 0.5.11 peut jouer avec la 0.5.10 et la 0.5.9.

## 0.5.10

**Fluidité**
- Fini les petits gels de temps en temps : les faux aventuriers ne préparent plus d'un coup toutes leurs emotes, seulement celle qu'ils jouent, et les personnages comme la minicarte se préparent par petits morceaux, sans bloquer le jeu. C'était surtout visible en qualité HD.
- Le jeu fait beaucoup moins travailler l'ordinateur : il est limité à 60 images par seconde par défaut (il en dessinait autant que l'écran pouvait en afficher, jusqu'à 120 ou 144), et ralentit quand sa fenêtre est cachée ou réduite. Les ventilateurs devraient rester calmes.

**Options**
- **Images par seconde** (dans Affichage) : une barre pour choisir de 30 à 240 images par seconde, 60 par défaut. L'écran ne peut pas en afficher plus que sa propre fréquence.
- **Ralentir en arrière-plan** (dans Affichage, activé par défaut) : quand la fenêtre du jeu est cachée ou réduite, il ne dessine plus que 8 images par seconde. Le jeu continue de tourner et la coop reste connectée.

**Coop**
- La 0.5.10 peut jouer avec la 0.5.9.

## 0.5.9

**Maison**
- **La maison au bord du lac** : la tour blanche près du lac d'Astram est à vendre, 10 000 kamas. Sven Möbelsson, le vendeur de meubles (devant sa maison, à côté du forgeron), vous la propose dans une quête. Un panneau « À vendre » est posé sur sa porte. Elle est livrée avec un lit, une table et une chaise. Si vous aviez déjà meublé votre maison, elle reste à vous.
- **MOBIFUS**, le magasin de meubles en catalogue : 145 meubles rangés en 9 rayons (Chambre, Salon, Cuisine, Jardin…), chacun avec son nom à la suédoise et son prix. On l'ouvre depuis la fenêtre Maison.
- **Trophées** : la première fois que vous battez un monstre, vous recevez sa statue, à poser chez vous. Les amis qui visitent votre maison la voient aussi.

**Monstres**
- Les groupes reprennent les **vraies compositions de Dofus** : chaque groupe est tiré de la liste des monstres de sa zone, comme dans le jeu d'origine, et mélange les espèces (Bouftons blancs et noirs avec des Bouftous, Pissenlits, Roses et Tournesols avec des Tofus, Crabes et Pious au lac…). C'est vrai à Incarnam comme à tous les niveaux de l'île.
- Les groupes comptent de 1 à 5 monstres partout.
- Les monstres qui partagent un même dessin ont maintenant **leurs vraies couleurs** : Pious vert, jaune, rouge, rose et violet, Champas, Koalaks, Dragoss, Dragodindes sauvages…
- L'énergie de l'île compte les monstres vaincus : **20 par niveau** pour faire venir le gardien.

**Faux aventuriers**
- Ils vivent leur vie : ils s'assoient au zaap, se reposent, font des emotes (flûte, santé, bravo…) et vous saluent quand vous passez près d'eux. Ils gagnent parfois un niveau en revenant d'un combat.
- **Habitués** : certains reviennent d'une partie à l'autre, avec quelques niveaux de plus, et disent « Re ! » en vous revoyant.
- De temps en temps, un habitué se souvient d'un de vos héros tombés.

**Options**
- **Nouvelles musiques** (dans Son, décochée par défaut) : les combats jouent au hasard deux nouvelles musiques de RogueFus, Ambush et Skirmish, au lieu de celles de Dofus. Les boss et les donjons gardent la leur.
- **Ordre de jeu** (dans Combat) : la file des tours se place à droite, en haut ou en bas de l'écran.
- **Habitués de l'île** (dans Affichage) : un bouton pour oublier les habitués et voir arriver de nouvelles têtes.

**Héros tombés**
- Sur l'écran d'accueil, une croix au survol d'une tombe la retire, après confirmation.

**Fluidité**
- Moins de petits ralentissements : les images se chargent sans bloquer le jeu, les apparences se préparent plus vite, et les combats sur l'île dessinent bien moins de choses à chaque image.
- Plus d'écran noir au lancement d'un combat, ni de mer seule au retour sur l'île : l'image reste affichée le temps que la suivante soit prête.

**Corrections**
- Le panneau « Niveau supérieur » ne se rouvre plus au retour sur l'île.
- Le forgeron d'Astram a son propre personnage.

**Coop**
- Une partie à plusieurs demande la version 0.5.9 chez tous les joueurs.

## 0.5.8

**Combat**
- **On joue ses invocations** : les créatures des Osamodas, Sadida et autres invocateurs jouent leur tour comme vos héros (sauf celles qui n'ont aucun sort, comme la Cawotte).
- **Nouvelle file de jeu** : une colonne de petites cartes à droite, bleues pour les alliés, rouges pour les ennemis, chacune avec sa barre de vie. Les invocations ont une carte plus petite et le nom de leur invocateur.
- **Fiche des combattants** : au survol d'un monstre, sur le terrain ou dans la file, sa fiche s'ouvre en bas à gauche : vie, PA, PM, résistances (son point faible mis en avant) et effets en cours.
- Les coups portés à un ennemi invisible affichent leurs dégâts.

**Niveaux et notifications**
- **Niveau supérieur** : chaque niveau gagné ouvre un panneau qui montre ce qu'il rapporte : vie, points de sort, points de caractéristique et nouveaux sorts.
- Les notifications sont refaites : un bandeau doré pour les grands moments (succès, quête, donjon terminé…), les gains en bas à droite avec l'icône de l'objet, et une bulle sobre au centre pour les informations et les refus.

**Corrections**
- Le Lancer de tofu du Minotoror fait de nouveau des dégâts.
- La Cawotte ne rejoue plus son apparition en boucle pendant tout le combat, et ne peut plus être invoquée sur une case occupée.

**Coop**
- Une partie à plusieurs demande la version 0.5.8 chez tous les joueurs.

## 0.5.7

**Astuces**
- Un petit panneau d'astuces s'ouvre à l'arrivée sur l'île tant qu'on ne l'a pas vu : le mode héros (plusieurs personnages à la fois), la coop entre amis, les voyages, les options. On le revoit quand on veut dans Options › À propos.

**Donjons**
- Les salles de **14 donjons de plus** sont redessinées autour du terrain : les Canidés, le Dragon Cochon, le Labyrinthe du Dark Vlad, l'Arche d'Otomaï, la Bibliothèque du Maître Corbac, le Kitsoune, Moon, le Tofu Royal, le Minotoror, l'Antre de la Goule, le Laboratoire du Tynril, le Bworker, l'Antre de l'Infortuné et la Salle du Minotot. Le terrain de combat ne change pas.
- Les salles se refont toutes seules au lancement du jeu, pendant qu'on joue.

**Installation**
- L'installation est plus rapide : environ 23 minutes au lieu de 30 sur la même machine.

## 0.5.6

**Donjons**
- Les salles de **20 donjons de plus** sont redessinées autour du terrain, comme celles d'Incarnam : chaque donjon continue tout autour et remplit l'écran, avec son propre décor. Les Champs, l'Ensablé, les Bouftous, les Tofus, les Squelettes, Nowel, les Blops, la Grotte Hesque, les Larves, les Forgerons, les Bulbes, les Scarafeuilles, les Bworks, les Gelées, le Château Wa, le Koulosse, le Bateau du Chouque, le Rat Blanc, le Rat Noir et les Wabbits. Le terrain de combat ne change pas.
- Les salles se refont toutes seules au lancement du jeu, pendant qu'on joue (en HD si les images HD sont choisies). Elles se fabriquent aussi plus vite qu'avant.

## 0.5.5

**Le Dofus Englouti : la fin de la campagne** (chapitres V à X, niveaux 60 à 135)
- Six nouveaux chapitres : les lumières sous la mer, un aventurier égaré au cimetière, la mémoire d'un dragon, l'invasion d'Astram, Incarnam avant la Chute, et la descente dans le sanctuaire englouti jusqu'au Léviathan des Oubliés. Le Dofus Englouti se gagne à la fin.
- Trois nouveaux personnages : Balthus le pêcheur (plage du sud), l'Égaré (cimetière) et Néris, la dernière gardienne.
- **Combats à défendre** : des instruments, des gardiens ou des sceaux à protéger. S'il en tombe un, la défense échoue, mais personne ne meurt : on recommence quand on veut.
- **Rémanences** : des combats contre les souvenirs de vos propres héros tombés, qui se battent avec leurs sorts. Il y en a autant que de héros dans l'équipe (trois au plus).
- **Visions** : des cinématiques racontent ce que le Dofus a gardé en mémoire.
- Chaque combat de la campagne a été joué par toutes les classes, en solo, pour vérifier qu'il se gagne : les boss restent durs, mais aucun n'est imbattable.

**Équipe**
- Jusqu'à **8 personnages** combattent ensemble en solo (4 avant).

**Donjons**
- Les salles du donjon d'Incarnam sont redessinées autour du terrain : la grotte continue tout autour (paroi, dalles, stalagmites, herbes) et remplit l'écran, au lieu des bandes noires. Le terrain de combat ne change pas.
- **Vue normale** dans les donjons : le bouton ▦ du combat (à côté de ▼) enlève le plateau semi-tactique. On joue alors sur une grille posée sur le sol, et le décor (poteaux, herbes, stalagmites…) passe devant ou derrière les personnages, comme dans Dofus. La vue semi-tactique reste celle par défaut.

**Corrections**
- L'affichage pouvait se casser (seule la mer restait visible) quand Astram libérait des images du sol encore montrées par un combat dans la zone.
- Les Pandawas ivres n'apparaissent plus dans les groupes du niveau III de l'île : Dofus Retro n'a pas leur image.

## 0.5.4

**Launcher**
- Un bouton **Vérifier les fichiers** (sur l'accueil et dans Paramètres) : chaque fichier du jeu est contrôlé. S'il en manque un ou qu'un est abîmé, le bouton **Réparer** retélécharge la version et la réinstalle, sans toucher aux personnages ni aux données du jeu.
- Un **correctif** publié sur une version déjà sortie est maintenant reconnu : le launcher le propose (ou l'installe tout seul si la mise à jour automatique est activée), au lieu de croire le jeu à jour.
- La barre d'installation ne recule plus pendant une étape (elle repartait au début de l'étape à chaque nouvelle série de fichiers).
- Passer les images en **HD** demande maintenant une confirmation (c'est long et ça prend près de 4 Go).
- Fermer le jeu arrête l'installation en cours (elle continuait sans fenêtre) : elle reprend au lancement suivant.

## 0.5.3

**Montée de niveau**
- Un niveau gagné fait monter une **colonne de lumière dorée** autour du personnage, avec des étincelles, « Niveau N ! » au-dessus de sa tête et le son de montée de niveau du client 1.29. En combat à la victoire, et sur l'île (contrats, quêtes…).

**S'y rendre**
- Un bouton **➜ S'y rendre** dans les suivis de quête et dans le livre de quêtes : le héros marche seul jusqu'au lieu de l'étape (un personnage à qui parler, un élément à examiner, le groupe d'un combat de quête, la sous-zone d'une chasse…). Si l'étape demande de parler à quelqu'un, le dialogue s'ouvre à l'arrivée. À la chasse, il s'arrête à côté du groupe : le combat reste votre choix.

**Auras**
- Les auras des niveaux 100 et 200 ne s'affichent plus que quand le personnage est immobile (toujours désactivables dans Options → Affichage).

**Corrections**
- Le familier suit de nouveau le personnage sur Astram (il restait à l'endroit d'arrivée).
- Quand une étape « parler à quelqu'un » se valide, le dialogue reste ouvert (il se fermait aussitôt, avec un petit saut de l'écran).
- La mise à jour en 0.5.2 pouvait échouer à l'étape « Données du jeu » (« la commande a échoué ») : il manquait un fichier de langue des cartes, maintenant téléchargé.

## 0.5.2

**Le niveau de l'île** (nouveau)
- Astram se souvient du monde d'où elle est tombée : l'île a maintenant **7 niveaux**, comme les niveaux du monde de Diablo. À partir du niveau II, ses terres de chasse font apparaître les **vrais monstres de Dofus 1.29**, en groupes tirés des sous-zones d'origine, aux niveaux où on les y croisait.
- Les niveaux : I Les Échos d'Incarnam (niv. 1 à 25), II Souvenirs d'Amakna (20 à 55), III Mirages de Cania (50 à 90), IV Terres sauvages (85 à 130), V Jungles d'Otomaï (125 à 170), VI Le Krosmoz déchiré (165 à 200), VII Les Spectres de Grobe (190 à 200).
- On les ouvre un par un : les combats gagnés au niveau le plus haut remplissent une jauge d'énergie. Jauge pleine, un **gardien de l'île** attend près de la statue du phénix ; le battre ouvre le niveau suivant.
- À la **statue du Phénix** (dans la Clairière), on choisit le niveau de l'île parmi ceux ouverts, plus bas aussi, ou on le laisse suivre le niveau du héros.
- La progression est celle du compte, séparée en Hardcore et en Relax. Les niveaux que vos personnages ont déjà le niveau d'atteindre sont ouverts d'office.
- Les Spectres de Grobe : les fantômes Pandawas de l'Île de Grobe, moins nombreux mais bien plus forts.

**Archimonstres** (nouveau)
- De temps en temps, un **archimonstre** prend la place d'un monstre de son espèce dans un groupe de l'île. Une petite **flamme bleue** au-dessus du groupe le signale.
- Il rapporte deux fois l'expérience de son monstre.

**Livre de quêtes** (nouveau)
- Touche **L** : les quêtes du personnage (accueil, trame du Dofus Englouti, contrats du jour), en cours ou terminées, sur le modèle de la fenêtre Quêtes du client 1.29 : l'étape en cours, ses objectifs, ses récompenses, et la liste des étapes.
- Une case **Suivre** par quête : les quêtes suivies s'affichent en haut à droite de l'écran.

**Interfaces dans la charte 1.29**
- Toutes les fenêtres reprennent les couleurs et les formes du client 1.29 : boutons orange, onglets bruns, listes alternées, infobulles noires, dialogues des PNJ, écran titre, combat. Les thèmes (Sombre, Ambre, Bonta, Brâkmar) restent disponibles.
- Les tables du Tripot (blackjack, dés, crash) sont refaites : tapis aux couleurs du thème, vraies cartes et vrais dés dessinés.

**Corrections**
- En arrivant sur l'île, le sol n'apparaît plus en retard.
- Le suivi de quête ne passe plus par-dessus les fenêtres du village.

## 0.5.1

**Les ailes se gagnent en Hardcore**
- Les ailes en bois ne viennent plus des points de succès du compte : chaque personnage gagne les siennes avec les succès qu'il accomplit **lui-même en Hardcore** (un succès déjà obtenu sur le compte compte aussi s'il est refait en Hardcore).
- Un personnage Hardcore qui tombe garde le grade d'ailes atteint, mais ne monte plus en Relax. Un personnage créé en Relax n'en porte pas.
- Les personnages Hardcore d'avant la mise à jour gardent leurs ailes.

**Nouveaux titres**
- Les points de succès du compte donnent un titre à chaque palier, en Relax comme en Hardcore : Aventurier Prometteur, Baroudeur, Explorateur Aguerri, Pilier d'Astram, Chasseur de Gloire, Héros Reconnu, Légende des Douze, Champion du Krosmoz, Gardien des Douze, Mythe d'Astram.
- Titres réservés au Hardcore, par niveau : Sans Filet (20), Survivant (50), Increvable (100), Nargue-la-Mort (150), Fléau de la Faucheuse (200). Un personnage tombé en Relax garde ceux du niveau atteint avant sa chute.
- La fenêtre des succès montre le prochain titre à gagner.

**Le phénix d'Astram**
- Après une défaite, on se relève près de la statue du phénix, dans la Clairière, au lieu de l'endroit du combat.

## 0.5.0

**Astram, une seule grande île** (nouveau)
- Incarnam est tombée sur Amakna : l'île née de la Chute s'appelle **Astram**. Le village, la Prairie, les Champs et l'ancienne île du hub forment maintenant une seule carte, reliée par un banc de sable.
- On arrive par le bateau, au ponton au nord de l'île. L'île des aventuriers disparaît : le zaap mène aux autres zaaps d'Astram.
- Un village reconstruit après la dévastation : chemins entre les maisons, place autour du zaap, plage, reflets du soleil sur l'eau.
- Les PNJ sont placés là où on les attend, avec la petite icône du client au-dessus de leur tête pour voir de loin qui fait quoi.
- Des aventuriers se baladent sur l'île : ils vont aux boutiques, récoltent, pêchent, attaquent des monstres et discutent.
- Derrière une maison, le toit devient transparent pour voir son personnage.

**Cartes**
- **Minimap** en haut à droite (molette : zoom, clic : y aller), désactivable dans les options.
- **Carte de la zone** en entier : touche **N** (clic : y aller).

**Nouvelle trame : Le Dofus Englouti**
- Une nouvelle intro illustrée et racontée (voix et sous-titres) : la Chute d'Incarnam.
- Une quête d'accueil pour découvrir Astram et ses services, puis les chapitres I à IV de la campagne (sur X, du niveau 1 au niveau 150) : Bienvenue à Astram (niv. 1), Les Échos du Monde (niv. 15), Un souvenir imparfait (niv. 30), Ce que le monde a oublié (niv. 45). La suite arrive dans les prochaines versions.

**Mode Relax** (nouveau)
- À la création, on choisit le mode : **Hardcore** (par défaut, le jeu est pensé pour lui) ou **Relax** (une défaite ne coûte ni le personnage ni son équipement).
- Un personnage Hardcore qui tombe au combat continue en Relax, pour toujours (une stèle garde son nom). Hardcore et Relax ne jouent pas ensemble.

**Eliotrope** (nouveau, en bêta)
- Une nouvelle classe : elle ouvre des portails sur le champ de bataille et y fait passer ses sorts, plus forts à chaque traversée.

**Donjons : le campement** (nouveau)
- Entre deux combats d'un donjon, on attend au **Campement** : une clairière de Pandala, la nuit, autour d'un feu. On s'y déplace (souris, ZQSD / WASD) avec sa barre d'icônes et le chat.
- Tamaya, l'éclaireuse pandawa, montre les monstres de la salle suivante et lance le combat. On peut aussi quitter le donjon et le reprendre plus tard.
- Pas de soins gratuits : on mange depuis l'inventaire (onglet 🍞, double-clic).
- La fenêtre des donjons est redessinée : la salle du boss en image, les salles en vignettes, des cartes de difficulté plus lisibles.

**Le boulanger**
- Xavier le Boulanger remplace le maître de chasse (les chasses sont au tableau des contrats) : il donne **5 pains par jour**.

**Divers**
- Auras des niveaux 100 et 200 hors combat, comme dans Dofus 1.29 (désactivables dans les options).
- La musique d'Astram est la musique d'Amakna.
- Fin de l'intro plus douce : fondu au noir, puis la musique, l'île chargée pendant le noir.
- Installation du mode HD corrigée.
- Meilleures performances sur la grande carte.

**Multijoueur**
- Tout le groupe doit avoir la 0.5.0 pour jouer ensemble.

## 0.4.3

**Images HD** (nouveau)
- Nouvelle option **Qualité des images** dans le launcher (à l'installation ou dans Paramètres) : **Normale** ou **HD**.
- En HD, les personnages, monstres, sorts, cartes et maisons sont deux fois plus fins : bien plus nets sur les grands écrans et quand on zoome. Installation plus longue, environ 2 fois plus de place (près de 4 Go).
- Changer de qualité refait les images au prochain lancement (une mise à jour des fichiers).

**Dragodindes sauvages**
- Cliquer sur une dragodinde sauvage d'Incarnam ouvre sa fiche : niveau, sexe, ce qu'elle donne, son talent, et si un filet de capture est en main. Puis **Tenter la capture** ou **Ne pas combattre**.
- Le combat se fait contre la dragodinde seule (plus de monstres du coin avec elle).
- Capturée, elle garde le sexe et le talent annoncés sur sa fiche.
- En combat, elles ont la couleur de leur robe (Amande, Rousse, Dorée).

**Talent Caméléone** (nouveau)
- Une dragodinde Caméléone prend les couleurs de son cavalier. Il se trouve sur les dragodindes sauvages et se transmet par les croisements, comme les autres talents.

**Multijoueur**
- Tout le groupe doit avoir la 0.4.3 pour jouer ensemble.

## 0.4.2

**Incarnam en multijoueur** (nouveau)
- On explore Incarnam à plusieurs : chaque joueur du groupe voit les autres se déplacer et parler, et les mêmes groupes de monstres (ils ne se baladent plus quand on est en groupe).
- Un joueur attaque un groupe ou une dragodinde sauvage : après « Prêt ? », tout le groupe entre dans le combat, sur place. Le groupe battu disparaît pour tout le monde.
- Le zaap du village mène à Incarnam même en groupe. Les combats de la trame se jouent toujours seul.

**Ornements d'ailes** (nouveau)
- Les points de succès débloquent les ailes en bois des mercenaires, en 10 paliers (de 50 à 2 500 points). On choisit celles qu'on porte dans la fenêtre des succès ; elles s'affichent au-dessus du nom, aussi chez les autres joueurs.

**Eau et puits**
- L'eau se puise dans les puits d'Incarnam (3 à 6 par puisage) au lieu de s'acheter.

**Combats**
- Le lancement d'un combat dans Incarnam est fluide : plus d'écran qui clignote.
- Abandonner : une croix rouge à côté des petits boutons, sous le portrait.
- Les challenges sont en haut à gauche. Le chat est dans tous les combats, en bas à gauche, à côté de la barre de sorts (plus étroit s'il manque de place).
- Le portrait du héros n'est plus écrasé (Crâ…).

**Interface**
- Infobulle des groupes façon Dofus : le niveau puis les monstres, leurs noms en jaune.
- La barre de fenêtres d'Incarnam a tous les boutons du village ; icônes centrées, sans lettre de raccourci dessous.
- Les équipiers sont collés au bandeau du héros.
- La bulle de dialogue du zaap montre le zaap ; Ysolde attend un peu plus loin, à droite du zaap.
- Nouvelle image pour le Dofus Englouti.

**Métiers** (simplifiés)
- Une seule ressource par métier, comme à Incarnam : le **Blé** pour le Paysan, le **Frêne** pour le Bûcheron, le **Goujon** pour le Pêcheur. Les autres arbres, cultures et coins de pêche restent sur la carte, en décor.
- Tous les métiers montent au niveau 30 (paliers aux niveaux 10, 20 et 30).
- Les recettes suivent : farine de blé, pains (Pain d'Amakna, Pain au Blé Complet), planches en frêne, goujons vidés et en tranches.
- La récolte se revend selon le niveau du métier : 1 k pièce au niveau 1, 6 k au niveau 10, 46 k au niveau 30. Un ancien stock d'autres ressources se revend toujours.
- **Animations de récolte** : le héros fauche ou coupe le bois (comme avec la faux et la hache de Dofus) et lance sa ligne pour pêcher.

## 0.4.1

**Incarnam**
- L'interface du village est maintenant aussi dans Incarnam : le bandeau du héros, le chat et la barre de fenêtres (caractéristiques, sorts, équipement, compendium, héritage, métiers), avec les mêmes raccourcis. La barre du haut (groupes, niveaux des métiers) disparaît ; on rentre sur l'île par le zaap.
- On traverse le blé et les autres cultures, les herbes et les fleurs au lieu d'en faire le tour.
- Les zaaps décoratifs de la sortie du temple, qui ne menaient nulle part, sont retirés.
- L'ambiance sonore n'a plus de vagues ni de mouettes (Incarnam flotte dans le ciel) : du vent dans les herbes et des oiseaux.
- La trame indique bien qu'Ysolde attend près du zaap d'Incarnam, là où l'on arrive.

**Interface**
- Le bouton du chat se clique de nouveau, et il est dans le coin inférieur gauche, à la hauteur de la barre de fenêtres.

## 0.4.0

**Trame principale : le Dofus Englouti** (nouveau)
- Une enquête dans Incarnam abandonnée, en un prologue et dix chapitres (niveaux 1 à 100). On la commence en parlant au tavernier Alakarte, puis à l'archéologue Ysolde Varech, près du zaap d'Incarnam. Les esprits, les inscriptions draconiques et Silas Corvanne racontent ce qu'est devenu le Dofus volé par Octave Marémont.
- Les décors d'Incarnam deviennent des éléments de quête : barque échouée, puits, tombes du cimetière, statue du dragon… Un « ! » flotte au-dessus de ce que l'étape demande.
- Chaque chapitre a ses combats : un groupe de quête posé sur la carte (crabes, pilleurs, Chafers, rats, brèches pleines de créatures marines…), jusqu'au Gardien des Marées.
- La trame avance pour le compte : la mort d'un personnage ne fait pas perdre l'enquête. Chaque chapitre demande le niveau du personnage joué et rapporte des kamas et de l'expérience.
- Récompense finale, le **Dofus Englouti** : +100 Vitalité, +20 Sagesse, +5 % de résistance dans tous les éléments. Son passif **Dernière Marée** donne, sous 25 % de vie, un bouclier de 15 % des PV max pendant 2 tours (une fois par combat). Une fois la trame finie, chaque autre personnage peut affronter de nouveau le Gardien pour obtenir le sien.
- **Anna Liste, l'annaliste du comptoir** (à la place d'Atcham) tient la chronique de l'enquête : un « ! » au-dessus de sa tête, elle montre le chapitre en cours et ses étapes. Dans Incarnam, l'étape à faire s'affiche en haut à droite.

**Dragodindes sauvages** (comme dans Dofus)
- Capture à l'officielle : un **Filet simple de capture** en main (vendu 500 k par Dindo l'Éleveur) donne le sort « Apprivoisement de monture ». La dragodinde sauvage combat avec ses gardiens : lancer le sort, puis l'achever tant qu'il agit, et elle est capturée à la fin du combat (le filet se déchire). Tuée sans cela, elle est perdue.
- Seules les couleurs sauvages du jeu vivent dans Incarnam : Amande, Rousse, et Dorée au cimetière. Les autres naissent des croisements.

**Incarnam**
- Vue semi-tactique au choix (bouton ▦ du HUD de combat, retenu dans les options) : le plateau opaque des donjons monte sur la carte et les décors passent dessous (plus aucun arbre ne cache un combattant). Par défaut, la grille sur le terrain comme avant.
- Le pont suspendu de la Prairie : la crevasse continue sous le pont (au lieu d'un sol de roche), et il se traverse aussi au clavier et à la manette (les passages d'une case en biais ne bloquent plus).
- **Plus fluide** : un combat lancé dans Incarnam s'ouvre aussitôt (environ 0,15 s au lieu de près de 2 s la première fois), sans à-coup. Le jeu prépare le prochain combat pendant qu'on se promène. L'entrée dans Incarnam ne fige plus l'image une demi-seconde.

**Métiers**
- Chaque métier s'arrête là où s'arrête son contenu : Paysan et Bûcheron niveau 50, Pêcheur, Boulanger et Poissonnier niveau 30. Expérience des métiers ×3 au lieu de ×5 (environ 1 h pour le niveau 50).
- Incarnam a maintenant toutes les essences de bois du Frêne à l'Orme (une nouvelle tous les 5 niveaux, les plus rares au fond des bois) et quatre sortes de poissons.
- Une ressource bien en dessous du niveau du métier rapporte encore de l'expérience. **Récoltes exceptionnelles** : de temps en temps, deux fois plus de ressources et d'expérience (5 %, +2 % tous les 10 niveaux).
- **Paliers** tous les 10 niveaux : des kamas (1 000 au niveau 10, 5 000 au niveau 50) et, pour le Boulanger et le Poissonnier, une nourriture qui soigne 15 % de plus. Un succès et un titre pour chaque métier monté au maximum.
- Les ressources se revendent moins cher (le Lin 21 k au lieu de 81 k) : récolter ne rapporte plus plus qu'un donjon, sans aucun risque.

**Village**
- Toucher un PNJ en marchant n'ouvre plus son dialogue : un clic dessus (ou A à la manette).
- Caméra un peu plus éloignée par défaut dans le village et dans Incarnam (la molette règle toujours le zoom).
- **Zaap** : au milieu du cercle de pierres levées de l'île, relié au zaap d'Incarnam (devant le temple). On arrive et on repart d'Incarnam par lui.

**Fenêtres** (nouvelle présentation)
- Options, succès, métiers et donjons : une liste à gauche, le détail à droite. Les options ont une recherche. Les succès ont des points, comme dans le Dofus actuel. Les donjons montrent leurs trois difficultés côte à côte.
- Caractéristiques : on saisit le nombre de points à investir d’un coup. Le récapitulatif PV / PA / PM / PP tient en quatre pastilles.
- Le héros en haut à gauche dans un bandeau façon 1.29 : portrait carré, PV écrits dans leur barre, expérience, kamas. Les points à dépenser s’affichent sur les boutons Caractéristiques et Sorts. Le chat est plus large et montre plus d’historique ; les émotes se choisissent par son bouton ☺ (le menu Émotes disparaît). Les challenges de combat passent en bas à gauche.
- Les métiers ne listent que les ressources qui poussent vraiment dans le jeu. Les sauvegardes de secours ne sont plus dans les options.
- Multijoueur : deux cartes, Héberger et Rejoindre, et l’avertissement sur une ligne. Héritage façon livre de sorts : un onglet par branche, les objectifs dans le leur.
- **Thèmes** : le Sombre reprend le style du menu principal, et trois nouveaux s’ajoutent : Ambre (l’ancien sombre), Bonta et Brâkmar.
- Le chat montre aussi ce qu’on dit en jouant seul, et le replier ne l’agrandit plus. Maj + clic sur un « + » des caractéristiques : 10 points d’un coup.
- **Sorts** façon livre 1.29 : un onglet par sorte (classe, spéciaux, maîtrises d’armes), les sorts en grille d’icônes, et à droite le sort choisi avec ses niveaux, ses effets, ce que donne le niveau suivant et le bouton pour le monter.
- **Banque** : le sac et le coffre du compte côte à côte, en grilles ; on glisse un objet d’un côté à l’autre (ou un clic), « Tout déposer » / « Tout retirer ».
- **Forgemagie** : l’objet sur l’enclume, la rune à côté et « Frapper » ; une jauge par caractéristique, les chances en une barre, le reliquat et l’over en jauges. Objets et runes se glissent sur l’établi.
- **Éleveur** : les familiers en vitrine de cartes, filtrés par caractéristique, avec « Adopter ». **Maison** : sa vignette et son état, les maisons des amis en cartes.
- **Dragodindes** : on ne vend plus d’œufs. Les sauvages se capturent dans Incarnam, les autres couleurs naissent des croisements. L’écurie tient en lignes sur deux colonnes, avec peu de texte (le détail au survol).
- Le **chat** est replié par défaut en bulle, en bas à gauche, avec le nombre de messages non lus ; un clic ou Entrée le déplie.
- Comptoir du Tripot : moins de texte ; la vitrine est marquée « Apparence » (seulement le look pour la garde-robe, aucune caractéristique).
- Le tavernier n’envoie plus à Incarnam (on y va par le zaap) et les chasses rapides disparaissent : on monte de niveau en tapant les monstres d’Incarnam. Le tavernier donne maintenant les contrats du jour, dont les chasses se font dans Incarnam (la difficile : au Cimetière). Joris et Atcham quittent le Tripot : Kerubim fait jouer à tout (blackjack, Crash, dés).

**Équilibrage**
- Héritage : Fureur héritée +2 % de dommages par rang (au lieu de 5 %), Peau d’Ancien +1 % de résistances par rang (au lieu de 2 %).
- À dragodinde, on court plus vite qu’à pied aussi au clavier et à la manette (avant : la même vitesse).
- Plus de nom de lieu en haut de l’écran ; les options s’ouvrent par l’engrenage seul.
- **La Tour sans Fin est retirée.** Le Marteau de Moon se débloque en finissant le Donjon de Moon. Les points des parchemins déjà achetés restent.

**Création de personnage**
- Sur l'illustration du menu principal, au lieu du fond marron.
- **Intro en BD** à la création d'un personnage : l'histoire de l'île (le Dofus englouti, le zaap vers Incarnam) en deux cases illustrées (clic, Espace ou Entrée ; Échap ou « Passer » pour la sauter).

## 0.3.3

**Anglais** (nouveau)
- RogueFus se joue aussi en anglais : choix Français / English dans les Paramètres du launcher et dans les options du jeu. Sorts, objets et monstres gardent leurs noms anglais officiels (téléchargés avec les autres fichiers de Dofus Retro). En multijoueur, chacun garde son choix : un joueur en français et un joueur en anglais jouent ensemble.

**Installation**
- RogueFus s'installe avec **Dofus Retro** (gratuit dans l'Ankama Launcher) : son dossier d'installation, ou un zip de ce dossier. Un client Dofus 1.29 marche toujours.
- La base du jeu (`game.sql`) est fournie avec le jeu : plus besoin de la chercher.

**Launcher**
- RogueFus s'ouvre sur son launcher : actualités, notes de version, état du jeu et gros bouton JOUER.
- Première installation guidée en trois étapes (récupérer Dofus Retro, montrer son dossier ou son zip, installer), avec la progression.
- Mise à jour automatique depuis GitHub (désactivable dans Paramètres) ; les fichiers du jeu à refaire sont refaits tout seuls.
- Paramètres : ouvrir ou non le launcher au démarrage, réinstaller les fichiers, rechercher une mise à jour.

**Forgemagie** (refaite selon les règles officielles)
- Quatre résultats : succès critique (la rune passe), succès neutre (elle passe, d'autres caractéristiques baissent), échec neutre (rien ne se passe), échec critique (rien ne passe, d'autres baissent). La fenêtre affiche les chances des quatre.
- Densités officielles des runes (une rune Vi donne 3 Vitalité pour 1 de densité, une rune Ini 10 Initiative, une rune So pèse 20). Une perte retire autant de densité que la rune, de préférence sur des caractéristiques de densité proche.
- Reliquat (puits) : la densité perdue en trop est gardée par l'objet et les échecs suivants y puisent d'abord (sauf pour les runes PA, PM, PO et Cri). Porter l'objet vide son reliquat.
- Over et exo : 101 de densité au plus par caractéristique et pour tous ensemble (pas de 2ᵉ PO sur un objet qui en a déjà une, un seul PA ou PM exo). Une exo de plus de 20 de densité (PA, PM, PO…) passe à 1 %. Un personnage ne compte qu'un PA, un PM et une PO exotiques, quel que soit son équipement.
- Concasseur : 3 runes d'un palier s'assemblent en 1 rune du palier supérieur.

**Niveau 200**
- Les personnages montent jusqu'au niveau 200 (l'expérience jusqu'au niveau 100 ne change pas). Après 100, chaque niveau demande un peu plus, comme les monstres rapportent plus.
- L'équipement va jusqu'au niveau 200 (coffres, butin, panoplies) ; quatre nouveaux coffres de 105 à 200.
- Nouveaux succès : niveaux 150 et 200.

**Donjons** (refaits d'après les guides 1.29)
- 50 donjons au lieu de 21 : Tofus, Gelées, Rat Blanc, Rat Noir, Sphincter Cell, Bateau du Chouque, Moon, Dark Vlad, Arche d'Otomaï, Goulet du Rasboul, Laboratoire du Tynril, Canopée du Kimbo, Abraknydes, Chêne Mou, Maître Corbac, Blop Multicolore, Pandikazes, Firefoux, Dragoeufs, Skeunk, Bworker, Fungus, Minotot, Kralamoure Géant, Goule, Jorbak et les trois donjons de Nowel.
- Quatre salles par donjon, comme dans le Dofus d'aujourd'hui : trois salles prises le long du donjon du jeu, puis celle du boss.
- Chaque donjon donne les niveaux et la taille d'équipe du guide, et un « Guide » qui explique ses salles et son boss.
- Les salles comme dans le jeu : certaines ont plusieurs versions (Maître Corbac, Gelées Royales, Blops Royaux, caverne du Koulosse…), une seule est tirée à chaque partie ; les salles de chemin (jungle de Moon, labyrinthes du Dark Vlad et du Minotoror, Firefoux, Nowel…) tirent leur groupe parmi les monstres de la carte, comme le jeu.
- Bosses complétés : la Shin Larve finit le donjon des Larves, le Déminoboule et le Mominotor attendent avant le Minotoror.
- Dofus comme en 1.29 : le Cawotte dans le donjon des Wabbits, l'Émeraude sur le Dark Vlad, le Pourpre sur le Minotoror et le Minotot.
- **Compendium des donjons** (fenêtre du village, ou bouton dans la fenêtre des donjons) : pour chaque donjon, ses salles et leurs monstres, son boss (vie, résistances, sorts), la stratégie des guides et son Dofus.

**Sorts des monstres** (vérifiés un par un dans les donjons)
- « Tue la cible » : le Gobage du Papa Nowel et du Père Fwetar, le Festin de la Poupée Mortelle, le Kackitu du Rat Noir (tout ce qui est collé à lui), le coup critique du Moon et des Wobots ; les monstres qui explosent meurent vraiment (Coquille Explosive, Bomberfu, Aiguille).
- Le Fauchalak tue d'un coup au contact et laisse un Fantôme d'Aventurier ; le Père Fwetar change ses jouets cassés en marionnettes.
- Canopée du Kimbo : le Disciple pose une glyphe en damier sur toute la carte, qui tue qui y commence son tour ; le Kimbo n'y perd ses résistances que s'il y commence le sien.
- Peste Noire (soigner l'infesté le blesse), Hallucination de l'Ougah (soigné à chaque coup), Silf le Rasboul (gagne les PA qu'on lui retire), Vulnérabilité du Kralamoure (seul moment où on le blesse).
- Aussi : multiplicateurs de dommages (Abrakleurs, Kitsounes), renvoi de dommages (Champmanes), malus de soins (Blop Multicolore), vol de vitalité (Gloutoblop), jets minimisés (Vampire Dupyr), glyphes des Blops Royaux.
- Une glyphe ne disparaît plus à la fin du tour où elle est posée (le tour de pose ne compte pas, comme les bonus).

**Héritage** (fenêtre du village)
- Ce que le compte accomplit, même avec des personnages disparus, donne des points d'héritage : chaque donjon terminé dans chaque difficulté, les paliers de niveau, la Tour sans Fin, les monstres vaincus, les challenges, les contrats.
- Ils achètent les talents d'un arbre à trois branches (Combat, Fortune, Lignée), pour tous les personnages du compte : vitalité, initiative, résistances, dommages, expérience, kamas, prospection, soins, personnages qui commencent plus haut, expérience en plus pour rattraper son meilleur niveau. Réinitialisation gratuite.

**Classes**
- Plus de classe débloquée par un donjon : le compte gagne des points de classe et débloque les classes qu'il veut. Un point aux niveaux 50, 100, 150 et 200 (la première fois), et un pour le premier Donjon Bouftous, Dragon Cochon, Minotoror, Chêne Mou et Kralamoure Géant terminé : 9 points pour les 9 classes à débloquer. Les classes déjà débloquées le restent.

**Incarnam** (nouveau)
- Toute la zone d'Incarnam reconstruite à partir des cartes du client : 47 cartes réunies en une seule grande île à parcourir (temple, village, prairie, champs, forêt, clairière, lac, cimetière).
- Elle remplace les chasses : des groupes de monstres y rôdent en liberté, et un clic sur un groupe lance le combat. Monstres d'Incarnam pour les jeunes héros, monstres de votre niveau ensuite ; tranquilles dans la Prairie et les Champs, plus coriaces dans la Forêt, la Clairière et au Lac, redoutables au Cimetière.
- Après un combat, on reprend l'exploration là où on était ; les groupes battus ne reviennent qu'à la prochaine expédition.
- Plus aucune coupure entre les cartes : l'île est dessinée d'un seul tenant et flotte dans un ciel bleu. Les obstacles ont été revus partout (on ne traverse plus un arbre ou une caisse au bord d'une carte).
- Un seul temple à l'arrivée, adossé à la falaise (il était dessiné deux fois par deux cartes du client).
- Trois fois plus de groupes de monstres. Ils se baladent, on voit tous les monstres du groupe, et le survol montre le niveau du groupe et chaque monstre, comme dans Dofus.
- Combats sur place : le plateau est découpé dans la zone autour de la rencontre, bordé d'un contour bien visible, le reste s'assombrit en fondu.
- On y part en parlant au PNJ des chasses, au village. En solo pour l'instant : en multijoueur, les chasses rapides restent.

**Élevage** (refait)
- Les dragodindes sauvages se capturent dans Incarnam : Rousses, Amandes et Dorées dans les prés, Ébène, Indigo, Pourpre ou Orchidée dans certains coins (Clairière, Forêt, Lac, Cimetière). Il faut la maîtriser en combat pour qu'elle rejoigne l'écurie, parfois avec un talent.
- Talents : Robuste, Vive, Sage, Fouineuse, Précoce, Féconde. Croiser un mâle et une femelle donne un œuf qui mêle leurs couleurs et leurs talents (deux au plus, et parfois un nouveau). Un œuf éclot après quelques combats gagnés (couveuse de l'éleveur), qui vend aussi des œufs des couleurs sauvages.

**Multijoueur**
- La fenêtre Multijoueur le rappelle : jouez en ligne uniquement avec des personnes de confiance. Les ordinateurs des joueurs sont reliés directement entre eux, chacun peut donc voir l'adresse IP des autres.

**Inventaire**
- Au village, la fenêtre Équipement peut ouvrir le sac d'un autre personnage du compte à côté du sien : on glisse les objets d'un sac à l'autre (ou double-clic).

**Tripot** (nouveau)
- Les jeux du village se jouent avec des **jetons**, une monnaie à part : un gros gain ne peut plus remplir le compte en kamas.
- Jetons : 20 achetables par jour contre des kamas (le prix suit le niveau de votre meilleur héros), et quelques-uns à chaque donjon fini (plus dans les difficultés hautes).
- Comptoir du Tripot : uniquement du cosmétique. Une vitrine d'apparences pour la garde-robe (coiffes, capes, boucliers, familiers), renouvelée chaque lundi, et des titres à afficher.
- Blackjack, Crash et Dés refaits : tables, cartes, jetons à miser.

**Village**
- Parler à un PNJ ouvre un dialogue en bas de l'écran (portrait, texte, réponses au clavier avec 1, 2, 3…, Échap pour partir).
- Les fenêtres des jeux s'ouvrent au centre de l'écran.

**Donjons**
- Le Flib (Arche d'Otomaï) rend invisible son équipe, plus les héros.

**Multijoueur**
- Plus de liste des parties ouvertes : on rejoint une partie seulement avec son code, que l'hôte donne à ses amis. Le jeu ne se connecte plus aux inconnus qui cherchaient une partie (en pair-à-pair, chacun voyait l'adresse IP des autres).
- L'appli ne montre plus les adresses du réseau local du PC aux autres joueurs.

**Équilibrage**
- Objets de maître du jeu retirés de la boutique, des coffres et du butin (Amulette de Jiva, Annobusés de Maître Jarbo, Divhugalch).
- Les monstres bien plus hauts que le héros ne rapportent plus des kamas sans limite : leur part liée au niveau compte au plus 20 niveaux au-dessus du héros. Les salles des Firefoux, du Chêne Mou, du Kimbo ou du Kralamoure rapportaient trois à cinq fois plus que les autres donjons de leur niveau.

## 0.3.2

**Coop**
- Chaque joueur tire désormais son propre butin (avant, tout le monde recevait les mêmes objets).
- L'écran de fin de combat montre aussi l'expérience, les kamas, les objets et les fragments gagnés par les autres joueurs.

**Combat**
- Un malus de portée n'empêche plus un monstre (ou un joueur) de frapper au corps à corps : la portée ne descend jamais sous 1 case pour un sort qui l'atteignait, ni sous sa portée minimale.
- Challenges visant un monstre (« Tuer … en dernier », « en premier ») : survoler le challenge met ce monstre en évidence.
- Le Chaton de l'Ecaflip attaque enfin ses ennemis avec Chatataque (un soin ou un coup, une fois sur deux, comme dans le jeu d'origine).
- Le Fouet de l'Osamodas ne se lance plus que sur une invocation, alliée ou ennemie.

**Donjons**
- Les salles de donjon peuvent donner une pièce de panoplie du niveau du donjon (plus souvent dans la salle du boss et en difficulté élevée).
- Fragments et pièces dépendent de l'écart de niveau : tout est gagné jusqu'à 10 niveaux au-dessus du contenu, de moins en moins ensuite, plus rien à partir de 40 niveaux au-dessus (fini le farm d'Incarnam en Mythique).
- Ordre des donjons : Champs et Ensablé passent avant les Bouftous.
- Donjon Ensablé : Mob l'Éponge n'est plus présent deux fois dans la salle du boss.

**Objets et artisanat**
- Forgemagie : « Briser plusieurs » permet de choisir plusieurs objets (non portés) et de les briser d'un coup.
- Forgeron : les panoplies se trient par type d'objet (arme, coiffe, cape, amulette, anneau, ceinture, bottes, bouclier).
- Les infobulles passent au-dessus des fenêtres en combat (les jets d'équipement de l'inventaire étaient cachés) et les plus longues (bonus de panoplie) s'affichent sur deux colonnes, sans être coupées.

**Familiers et dragodindes**
- Un familier ou une dragodinde, plus les deux : équiper un familier renvoie la dragodinde à l'écurie, utiliser une dragodinde range le familier dans le sac.
- Les dragodindes se démantèlent chez l'éleveur : leurs caractéristiques deviennent des runes de forgemagie (plus elles sont de haut niveau, plus il y en a).
- Guide d'élevage chez l'éleveur : chaque couleur pure, ce qu'elle donne, et quelles couleurs croiser pour l'obtenir.


## 0.3.1

**Combat**
- Challenge Zombie : il échoue désormais si un personnage finit son tour sans bouger ou se fait tacler (il demande un PM, pas un de plus ni un de moins). Il ne sort plus avec Statue.
- Sur dragodinde : le son Pandi Spell se joue enfin, et seulement sur les sorts qui font des dégâts.

**Dragodindes**
- Les dragodindes courent avec leur vraie animation de course, cavalier en selle.
- Monter et descendre de sa dragodinde se fait tout de suite, sans temps d'attente.

**Village**
- Retouches de la Taverne des âmes et de l'île.


## 0.3

Cette version réunit les nouveautés des 0.2.7 et 0.2.8.

**Arène des âmes**
- Nouvelle Taverne des âmes : le soleil à côté du panneau des contrats y mène. Ilyzaelle, la maîtresse des âmes, y vend les pierres d'âme du jeu (petites, moyennes et grandes ; hasardeuses, normales et heureuses).
- Capture comme dans Dofus : une pierre d'âme en main, lancez le sort « Capture d'âmes » pendant un combat de chasse, de donjon ou de la Tour. À la victoire, tentez votre chance sur chaque monstre vaincu avec une pierre assez puissante pour son niveau (sinon : « Pierre d'âme de niveau supérieur requise »). La pierre est utilisée même si l'âme s'échappe ; les chances sont celles de la pierre plus le bonus du sort, moitié moins contre un boss.
- Bestiaire : jusqu'à 60 âmes, avec leur grade, leur niveau et leurs sorts.
- Combats d'âmes : une équipe de 3 âmes contre des âmes de son niveau (facile, normal, difficile), sur le plateau des combats, avec les vrais sorts des monstres. Une âme vaincue est seulement K.O. ; les victoires rapportent des kamas et font monter les âmes de grade (jusqu'à 5). Pas de capture dans l'arène. En solo pour l'instant.
- Les pierres d'âme achetées en 0.2.8 deviennent des Petites Pierres d'âme dans le sac.

**Combat**
- Fin de combat comme dans Dofus : durée et nombre de tours, challenges réussis ou échoués, tableau des gagnants et des perdants (niveau et barre d'expérience, XP gagnée, kamas, objets gagnés), puis le journal (niveaux, sorts, succès).
- Défaite : le même tableau, puis une stèle pour chaque personnage mort, avec le portrait de sa classe.
- Placement sans fenêtre : le bouton de fin de tour sert de « Prêt ». En coop, on l'annule pour bouger encore, et les épées croisées de Dofus apparaissent au-dessus des joueurs prêts.
- Ordre de jeu fidèle à Dofus : les équipes jouent chacune leur tour, et l'ordre s'affiche dès le placement.
- IA : les monstres blessés se battent jusqu'au bout, ceux qui frappent au corps à corps ne restent plus à distance, et un glyphe n'est traversé que s'il n'y a pas d'autre chemin (plus de monstres qui refusent d'attaquer).
- Niveau des combattants dans leur fiche, et au survol pendant le placement.
- Durées des effets : le tour où on se lance un sort ne compte plus (Mot de Prévention 1 tour tient jusqu'à la fin du tour suivant).
- Sorts qui ne touchent que certaines cibles : l'Épée Divine ne blesse plus les alliés, et ainsi de suite pour tous les sorts concernés.
- Ennemis invisibles vraiment invisibles : ni silhouette, ni son, ni fiche ou portée au survol, et ils ne bloquent plus la ligne de vue ; marcher sur l'un d'eux arrête le personnage : « Quelque chose bloque le passage ».
- « Fin du tour » pendant une action : le tour passe une fois l'action finie.
- Animations de sorts corrigées : Flèche Enflammée, Destructrice, Punitive et une vingtaine d'autres ; Couper et plusieurs effets ne se rejouent plus en boucle.
- Sons : coup critique et échec critique remis à l'endroit, sons des attaques sur dragodinde et de l'arc du Crâ.
- Icônes d'effets juste au-dessus des têtes ; la file d'attente ne coupe plus le combattant actif.

**Équilibrage**
- Monstres et personnages tels que dans Dofus : plus de monstres affaiblis quand on est peu nombreux, plus de monstres renforcés dans la Tour, et la vie des classes redevient celle d'origine (fin des bonus de vie du Féca et du Pandawa).
- Chasses : on dose le combat par la composition du groupe, dont le niveau total suit celui des personnages (le niveau de groupe de Dofus), selon la difficulté choisie. La fenêtre de chasse indique le niveau des monstres.
- Tour sans Fin : elle se durcit par la composition de ses étages, plus par les caractéristiques des monstres.
- Donjons : tels que dans le jeu de base en difficulté normale (Héroïque et Mythique gardent leurs monstres renforcés).
- Expérience : une salle de donjon ou un étage de la Tour rapporte toujours plus qu'une chasse difficile de son niveau.

**Village et donjons**
- La barre d'icônes ne mène plus aux PNJ : on va voir le forgeron, la chasse, les donjons et l'arène des âmes sur l'île. Icônes de Dofus pour l'Équipe, les Succès, le Multijoueur et les Émotes.
- Cliquer sur un soleil fait changer de lieu, comme dans Dofus.
- Course sur les longs trajets, et en tenant Maj (LT à la manette) en déplacement libre.
- Soin complet entre chaque salle de donjon et chaque étage de la Tour.
- Dragodindes : le cavalier porte sa coiffe, sa cape et son équipement, et les autres joueurs le voient monté.
- Toujours pleine vie au village (un malus de vitalité ne retire plus de PV).

**Objets**
- Pierres d'âme : tenues en main à la place de l'arme, elles donnent le sort « Capture d'âmes ».
- Résistances fixes (Amulette de l'Homme Ours…) et prospection prises en compte (la prospection augmente les chances de butin).
- Sacs à dos : portés à la place de la cape et dessinés sur le personnage ; certains complètent une panoplie (Sac-Cawotte du Wabbit…).
- Les pièces de panoplie qui ne donnent rien seules (Ceinture du Bouftou, Ceinture en Mousse…) se trouvent de nouveau, pour compléter leur panoplie.
- Retirés du jeu : la panoplie du Champion, les armes éthérées et les objets qui ne donnaient rien (hors panoplie).

**Interface**
- Plus aucune fenêtre du navigateur : les confirmations (supprimer un personnage, duel à mort, réinitialiser, restaurer une sauvegarde…) s'ouvrent dans le style du jeu.


## 0.2.6

**Combat**
- Menu du personnage en bas à droite (caractéristiques, sorts, équipement), modifiable pendant le placement uniquement, en solo comme en coop.
- Icônes des effets au-dessus des combattants (bonus en bleu, malus en rouge), masquables.
- Clic sur un combattant : sa fiche reste épinglée (buffs, poisons, états).
- Survol de la file d'attente : le combattant est mis en évidence sur le plateau.
- Montrer une case à l'équipe : Alt + clic ou bouton ▼.
- Duels à mort, avec confirmation des deux côtés, et trois succès.
- Partie privée : elle n'apparaît plus dans la liste, on la rejoint avec son code.
- Abandon : une chance sur deux de perdre tout l'équipement porté, sinon le personnage meurt.
- Temps par tour fixé à 60 s.
- Manette : le curseur reste dans les cases de déplacement.

**Village**
- Ambiance sonore (vagues, vent, oiseaux), avec son propre réglage.
- Un clic pendant la marche change la destination.
- Barre d'icônes repliable (animée à l'ouverture et à la fermeture), au style de l'encadré du personnage.
- Points de capital et de sort à dépenser : icônes à côté de l'encadré.
- Forgeron : panoplies triées par niveau, filtre ± 10 niveaux, filtres par bonus (agilité, PA…).
- Coffres refaits : objets hors panoplie, la rareté fixe la qualité des jets, et un légendaire peut gagner une ligne bonus (1 % +1 PA, 2 % +1 PM, 3 % +1 PO).
- Kamas : un combat rapporte bien plus quand le groupe ennemi est de haut niveau, et les donjons et la Tour sans Fin rapportent toujours plus que les chasses (bonus à chaque salle, doublé contre un boss).
- Mort définitive renforcée : restaurer une ancienne sauvegarde ne ramène plus un personnage mort.
- Barres de sorts : retirer un sort, éditeur affiché à la demande.
- Fenêtres déplaçables à la souris.

**Interface**
- Mise à jour en un clic depuis le jeu (écran titre ou Options) : téléchargement, installation, redémarrage. Personnages et fichiers du jeu gardés.
- Échap ou Start ouvre les Options : son, raccourcis (onglet à part), retour à l'écran titre, quitter.
- Boutons Musique / Sons / Ambiance retirés de l'écran (ils sont dans les Options).
- Thème sombre : chat, menu de la manette et barre d'icônes harmonisés.

**Corrections**
- Objets de maître de jeu (MJ) retirés du jeu et des sauvegardes (+300 dans toutes les caractéristiques au niveau 1…).
- Apparence (coiffe, bouclier, « objet porté ») fausse au village.
- Molette du village qui sautait des crans.
- Bande sombre en bas de l'écran du village.
- Musique du village parfois absente au premier passage.
