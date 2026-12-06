# GTAxel

Un jeu d'action en 3D, dans un grand pays inspiré de celui de **GTA 5**, mélangé à **Wolfenstein**. Tu es **B.J. Blazkowicz**, ou sa fille **Jess**.

**▶ Jouer en ligne : https://jlehen.github.io/GTAxel/**

Dans GTAxel, tu peux :

- parcourir Los Santos, les collines, le désert et les montagnes ;
- voler des voitures, des bateaux, des avions et des hélicoptères, et échapper à la police ;
- prendre le bus des pistes pour dévaler les pentes enneigées du mont Gordo à ski, en snowboard ou en luge, en faisant des figures sur les bosses (ou tout remonter en skis de rando) ;
- acheter des armes, attaquer le bunker nazi du Kommandant à Fort Zancudo, et affronter le boss final, **Hitler**, dans le château Wolfenstein, sur le mont Chiliad ;
- braquer un musée, une bijouterie et une grande banque, dans une voiture blindée façon **Mad Max** ;
- prendre d'assaut un **camp militaire** dans une grosse armure en ferraille, comme la toute première d'Iron Man ;
- regarder le soleil se coucher et la **nuit** tomber, toute noire, puis dormir dans une de tes **villas** pour voir le jour se lever ;
- partir dans la **DeLorean**, à 88 miles à l'heure, vers les **chapitres** suivants, où tu deviens **Iron Man**, **Batman**, **Superman** puis **Spiderman** !

## Sommaire

- [Jouer](#jouer) : lancer le jeu, le menu, sur un téléphone
- [Les touches](#les-touches)
- [Véhicules](#véhicules) : avion, hélicoptère, heavy robot, armure, ski
- [Super-héros](#super-héros) : Superman, Batman, Spiderman, Iron Man
- [Le pays](#le-pays) : les villes, la montagne, le jour et la nuit, tes villas, la carte
- [Vie, armes et police](#vie-armes-et-police)
- [Voitures](#voitures) : dégâts, accidents, cascades
- [Les missions du chapitre 1](#les-missions-du-chapitre-1) : braquages, camp militaire
- [Les chapitres de super-héros](#les-chapitres-de-super-héros) : la DeLorean, Malibu, Gotham, Metropolis, New York
- [Les codes de triche](#les-codes-de-triche)
- [Modifier le jeu](#modifier-le-jeu)

## Jouer

Ouvre **https://jlehen.github.io/GTAxel/**, ou ouvre `index.html` dans un navigateur (double-clic). Il faut une connexion Internet : le moteur 3D ([Three.js](https://threejs.org)) est chargé en ligne.

### Le menu

| Dans le menu | Ce que tu choisis |
|---|---|
| **Langue** | **Français**, **Deutsch**, **English** ou **Züritüütsch**. Même les enseignes des magasins changent de langue. |
| **Personnage** | **B.J.**, le garçon tout en muscles, ou sa fille **Jess**, en jupe et talons hauts. Le menu te le montre de face. |
| **Cheveux** | Blonds, châtains, bruns, noirs, roux, roses, bleus ou verts. |
| **Piétons** et **voitures** | Combien vivent autour de toi : **Peu**, **Normal**, **Beaucoup** (au départ) ou **Énorme**. Si le jeu rame, prends moins de monde. Pour voir ce que ça change, appuie sur **P** pendant le jeu : le compteur de performances te dit combien d'images par seconde le jeu dessine (plus il y en a, plus c'est fluide : 60, c'est parfait ; moins de 25, ça rame). Le jeu n'en dessine jamais plus de 60, même sur un écran plus rapide (120 ou 144 Hz) : ça suffit, et l'ordinateur chauffe moins (le réglage `imagesParSeconde`, dans ⚙ Réglages : 0 = autant que l'écran). Et si ta carte graphique n'arrive pas à suivre, le jeu dessine tout seul l'image un peu moins fine (un peu plus floue) pour rester fluide, puis la remet quand tout va bien : le compteur te montre la finesse du moment (« finesse 1,25 (auto) »). |
| **Qualité** | La qualité des images : **Basse**, **Moyenne** ou **Haute**. Au départ, c'est Haute (le jeu tel qu'il est ; sur un téléphone ou une tablette, Basse), avec deux effets sur toute l'image, comme dans GTA 5 : le halo des lumières, qui débordent doucement la nuit (lampadaires, phares, fenêtres allumées, explosions, réacteurs d'Iron Man), et l'ombre des coins à l'écran, discrète, là où deux choses se touchent presque. Si le jeu rame encore, prends Moyenne, puis Basse. Moyenne : plus d'effets d'image, les ombres du soleil en une seule carte, un peu plus floues, et plus d'ombre au-delà de 90 m environ (en Haute, elles sont en trois « étages » : très nettes près de toi, et jusqu'à 750 m devant toi), les bâtiments et les arbres visibles jusqu'à 700 m au lieu de 900, 4 lampadaires qui éclairent vraiment la nuit au lieu de 8, les voitures dessinées d'un seul bloc dès 45 m au lieu de 60, et une image un peu moins fine sur un écran Retina. Basse : plus d'ombres du soleil du tout, des bords un peu en escalier (sans anticrénelage), une vue jusqu'à 500 m, 2 lampadaires, les voitures d'un seul bloc dès 30 m, des textures 2 fois moins fines (les murs, les enseignes, les visages un peu flous de tout près, mais 4 fois moins de mémoire dans la carte graphique), et sur un écran Retina, un point d'image par point d'écran. |
| **Pouvoirs** | **Montrer** (au départ) ou **Cacher** la [barre des pouvoirs](#la-barre-des-pouvoirs), en bas de l'écran. Pas sur un téléphone ou une tablette, où les boutons des héros la remplacent. |
| **Chapitre** | Retourner dans un chapitre que tu as déjà ouvert. |
| **↺ Nouvelle partie** | Tout effacer pour recommencer au chapitre 1. |
| **⚙ Réglages** | Tous les nombres du jeu, à changer sans toucher au code (voir [Modifier le jeu](#modifier-le-jeu)). |
| **🎮 Codes de triche** | Tous les codes de triche du jeu. |

- Le navigateur se souvient de ta langue, et de **ta partie** : ton chapitre, tes missions, ton argent et tes armes.
- Pour changer la qualité, le jeu recharge la page (pendant une partie, il te demande d'abord : tu gardes ton argent, tes armes et tes missions réussies, mais tu repars du départ, comme avec F5 : la mission en cours recommence, et tes codes de triche s'éteignent). Le navigateur se souvient de ton choix.
- La qualité change d'un coup plusieurs cases de **⚙ Réglages** (elles deviennent jaunes) : si tu en changes une toi-même, la qualité devient « personnalisée » (c'est ta case qui compte), et **Tout remettre** revient à Haute.
- Tu peux changer de personnage quand tu veux, même en pause (Échap).
- Sous le menu, la liste des touches est celle du chapitre où tu es : à Malibu, celles de l'armure d'Iron Man ; à Gotham, celles de Batman, et ainsi de suite (sur un téléphone, c'est la liste des boutons : voir juste en dessous).
- En allemand et en anglais, les touches pour se déplacer sont W A S D (et l'armure d'Iron Man s'appelle avec Q W E au lieu de A Z E).

### Sur un téléphone ou une tablette

Ouvre la même adresse dans le navigateur du téléphone. Le jeu se met tout seul en qualité **Basse**. Touche le bouton jaune **Touche ici pour jouer**, et tiens le téléphone **en largeur** (debout, le jeu attend et te dit « Tourne ton téléphone » ; une tablette, elle, se joue aussi en hauteur).

| Où | Ce que tu touches | C'est comme |
|---|---|---|
| À gauche | Pose le pouce n'importe où : un **joystick** apparaît. Pousse-le pour marcher (un peu : doucement ; à fond : tu cours) ou pour conduire | Z Q S D |
| Ailleurs | Fais glisser un doigt pour regarder | La souris |
| En bas à droite | **Clic gauche** (le gros) : tirer ou frapper ; garde le doigt dessus et fais-le glisser : tu vises en tirant | Clic gauche |
| | **Clic droit** : viser (touche encore pour arrêter ; en voiture, garde le doigt dessus) | Clic droit |
| | **Espace**, **Maj**, **C**, **E** | Les mêmes touches |
| En haut à gauche | **Pause** ; **M**, la carte (un doigt la déplace, deux doigts zooment, touche « Légende + » pour la légende, **M** la ferme) ; **Tab**, le petit menu (touche une ligne) | Échap, M, Tab |
| En haut à droite | Le nom de ton arme : l'arme suivante | La molette |
| En bas au milieu | Les **boutons des héros**, seulement quand ils servent : la lettre de la touche, et dessous ce qu'elle fait (**G** Grappin, **F** Voler, **H** Costume…) | Ctrl, H, F, A, G, X, R, B, K, O, I, L, 9 |

- Chaque bouton porte le nom de la touche qu'il remplace : quand le jeu dit « Appuie sur **E** », touche le bouton **E**. Le joystick, le regard et un bouton marchent en même temps (deux pouces, et un doigt de plus).
- Les codes de triche : dans le petit menu (**Tab**), « Codes de triche » ouvre la liste des codes. Touche un code pour l'allumer (il devient jaune), retouche-le pour l'éteindre ; ce qu'il fait s'écrit juste en dessous. **MISSION** et **CHAPITRE** te demandent leur numéro.
- La pause : le bouton pause, ou tout seul quand tu quittes le jeu (un appel, une autre appli). Touche le bouton jaune pour continuer. Le menu de pause liste tous les boutons.
- Le jeu prend tout l'écran (sur Android). Sur un **iPhone**, ce n'est pas possible depuis Safari : touche le bouton de partage, puis **Sur l'écran d'accueil** ; ouvert depuis l'écran d'accueil, le jeu prend tout l'écran.
- Les boutons des héros apparaissent quand tu peux t'en servir : **H** quand tu as gagné ton costume ou ton armure, **G** Grappin quand tu es Batman, **X** Gel quand tu l'as acheté chez Lucius Fox, **R** Voler dans la Batmobile… Garde le doigt sur **G** Toile pour te balancer, sur **A** et **E** pour les répulseurs d'Iron Man. Un bouton jaune, c'est que c'est allumé (la vision de détective, la super-vitesse).
- Devant une devinette du Sphinx, touche ta réponse. Dans la DeLorean, touche son tableau de bord pour changer de destination.

## Les touches

### Les touches de base

| Touche | Action |
|---|---|
| Z Q S D ou flèches | Se déplacer / conduire |
| Souris | Regarder |
| Clic gauche | Tirer / frapper |
| Clic droit | Viser (zoom ; avec le fusil de sniper, la lunette) |
| Maj | Courir |
| Espace | Sauter (en voiture : frein à main) |
| C ou Ctrl | S'accroupir (on se fait moins toucher) |
| E ou F | Monter / descendre, et tout le reste : voir [La touche E](#la-touche-e) (en Superman et dans l'armure d'Iron Man, F fait voler) |
| 1 à 8 ou molette | Changer d'arme |
| 9 | Les armes des codes de triche : voir [La touche 9](#la-touche-9) |
| M | Carte de tout le pays (molette : zoom ; souris ou flèches : se déplacer) |
| Tab | Le petit menu : changer de vue, la DeLorean, un code de triche, le compteur de performances… Tape le chiffre de la ligne : voir [Le petit menu](#le-petit-menu) |
| Échap | Pause |
| Q S D, 3 fois de suite | Danser comme Michael Jackson : voir [La danse](#la-danse) |

- **Sur une échelle** : avance vers le mur pour grimper, recule pour descendre, Espace pour lâcher.
- **Astuce** : pour s'accroupir, préfère **C**. Certains navigateurs ferment l'onglet avec Ctrl+W.

### La touche E

**E** (ou **F**) sert à :

- **monter** dans une voiture, un bateau, un avion, un hélicoptère, le heavy robot, une armure, des skis, un snowboard, une luge ou des skis de rando, et **en descendre** (en marche, ou en plein accident, tu sautes et tu tombes par terre) ;
- prendre l'**ascenseur**, le bus « SKI SHUTTLE », un **télésiège** ou la **télécabine** (et en sauter en route !) ;
- à Gotham, monter dans le **monorail**, dans une gare, quand il attend (et en descendre à une autre gare) ; à New York, dans le **métro** (sur le quai, en bas de l'escalier d'une gare, ou en haut de l'ascenseur du métro aérien) et dans le **téléphérique** ; dans les missions de Batman, prendre ton **premier costume** (dans la Batcave), **brouiller les antennes** du Pingouin, **désamorcer les bombes** de Double-Face, **sauter du Bat** et **monter sur le Batpod** ;
- **acheter** à l'armurerie (et dans les magasins des super-héros : Stark Industries à Malibu, Lucius Fox à Gotham, S.T.A.R. Labs à Metropolis, la tour des Avengers à New York), parler au **garagiste** ;
- à New York, **vendre tes photos** à J. Jonah Jameson, au Daily Bugle ;
- **voler le butin**, poser la **perceuse** ou l'**explosif** ;
- **éjecter le pilote** du heavy robot ;
- appuyer sur le **bouton rouge** du camp militaire ;
- **dormir** près du lit de ta villa (ou chez Michael, chez Franklin) ;
- au chapitre d'Iron Man, dans ton armure, **prendre dans tes bras** quelqu'un à sauver : les gens de la tour en feu, Pepper Potts ou Tony Stark.

Dans l'armure d'Iron Man, s'il n'y a rien de tout ça à faire là, **E** tire de la main droite (pas quand quelqu'un à sauver attend tout près : approche-toi de lui).

En [Superman](#superman) (avec le code `SUPERMAN`, ou à Metropolis en costume) et dans l'armure d'Iron Man, **F** fait voler : pour monter en voiture, c'est **E**. À Metropolis, en civil, **F** fait comme **E** (et s'il n'y a rien à faire là : « Mets ton costume (H) pour voler »).

### La barre des pouvoirs

Sur un ordinateur, en bas de l'écran, sous l'objectif : les pouvoirs de ton héros qui servent **à ce moment**, chacun avec sa touche. Batman en costume, par exemple : « **H** Costume · **G** Grappin · **X** Gel · **B** Batmobile · **K** Fumigène · **O** Détective ». Elle change toute seule : en civil, en voiture, dans l'armure d'Iron Man, quand tu achètes un gadget au magasin… Un pouvoir allumé (la vision de détective, la super-vitesse, Krypto, les ailes de la Batmobile, le drone de Spiderman) est en jaune. À New York, quand ton sens d'araignée picote, **Ctrl** Esquive apparaît, en jaune : vite ! Pour la cacher : **Pouvoirs : Cacher**, dans le [menu](#le-menu). Sur un téléphone ou une tablette, il n'y a pas de barre : les boutons des héros la remplacent.

### Le petit menu

Ce qu'on fait rarement est rangé dans un petit menu, au milieu de l'écran : appuie sur **Tab**, puis tape le chiffre de la ligne (1, 2, 3…). Le jeu continue pendant ce temps : tu peux marcher. **Tab** encore le ferme, et il se ferme tout seul au bout de 8 secondes. Sur un [téléphone](#sur-un-téléphone-ou-une-tablette), touche le bouton **Tab**, en haut à gauche, puis la ligne.

| Chiffre | Où | Ce qu'il fait | Sa touche |
|---|---|---|---|
| **1** | Partout | Changer de vue : 1re ou 3e personne (en voiture : la vue de dedans ou de dehors) | **V** |
| **2** | Partout | La [DeLorean](#la-delorean) : dans un chapitre fini, la faire venir ; dedans, choisir le chapitre où aller | **T** |
| **3** | Partout | Taper un [code de triche](#les-codes-de-triche) (**Entrée** pour valider) | **Entrée** |
| **4** | Partout | Le compteur de performances, en bas à droite de la mini-carte (encore : il s'éteint) : les images par seconde, le temps de calcul et de dessin de chaque image, les appels de dessin et les triangles, et la finesse de l'image. Pratique pour voir ce qui fait ramer le jeu | **P** |
| **5** | [Malibu](#le-magasin-de-stark-industries) | Choisir une autre de tes armures (**H** la fait venir) | **J** |
| **5** | [Gotham](#le-magasin-de-lucius-fox), [Metropolis](#le-magasin-de-star-labs), [New York](#le-magasin-de-la-tour-des-avengers) | Changer de costume (en costume, tout de suite ; en civil, **H** le met) | **J** |
| **6** | [Malibu](#iron-man) | Lever ou baisser ton masque | **L** |
| **6** | [Gotham](#le-magasin-de-lucius-fox) | Choisir une autre de tes Batmobiles, le Bat ou le Batpod (**B** le fait venir) | **N** |
| **6** | [New York](#les-photos-du-daily-bugle) | Ton appareil photo : le poser, ou le reprendre | **I** |

Après « changer d'armure », « de costume » ou « de Batmobile », le menu reste ouvert : tape encore le chiffre pour passer au suivant. Chaque ligne a sa touche, qui marche toujours sans ouvrir le menu : c'est un raccourci.

### Les autres touches

Elles changent selon ce que tu pilotes et le héros que tu es (**J**, **N**, **L** et **T** sont dans [le petit menu](#le-petit-menu)) :

| Touche | Où | Ce qu'elle fait |
|---|---|---|
| **F** | [Armure du camp militaire](#larmure-du-camp-militaire) | Les 10 fusées téléguidées |
| **F** | [Iron Man](#iron-man) | Voler (F encore : arrêter de voler) |
| **F** | [Superman](#superman) : à Metropolis en costume, ou avec le code `SUPERMAN` | Voler (F encore : arrêter de voler) |
| **R** | [Skis de rando](#skis-de-rando) | Coller ou enlever les peaux |
| **R** | [Batmobile](#la-batmobile) | Déployer les ailes et s'envoler, ou se poser |
| **R** | [Le Bat](#le-bat) | Décoller, ou se poser |
| **R** | [Le Batpod](#le-batpod) | Le câble : il renverse la voiture juste devant toi |
| **R** | [Les autres Batmobiles](#le-magasin-de-lucius-fox) | Leur pouvoir : le turbo (celle de *The Batman*), le saut (le Tumbler), et avec Q ou D, le virage au grappin (celle de 1989) |
| **R** | [Iron Man](#iron-man) | Le rayon du plastron (dans **War Machine** : la mitrailleuse d'épaule, tant que tu gardes R enfoncé) |
| **R** | [Metropolis](#le-magasin-de-star-labs), en costume, à pied | La super-vitesse (si tu l'as achetée) : avec **Maj**, tu cours à 108 km/h ; R encore : tu l'arrêtes |
| **R** | [La Spider-Mobile](#le-magasin-de-la-tour-des-avengers) | La toile du capot : elle s'accroche à un immeuble devant toi, et la Spider-Mobile bondit en avant ! |
| **G** | [Batman](#batman) | Lancer le grappin sur le bâtiment que tu vises, même avec une autre arme en main |
| **G** | [Spiderman](#spiderman) | Y lancer une toile (garde G enfoncé pour te balancer) |
| **G** | [Iron Man](#iron-man) | Les mini-missiles (si tu les as achetés) |
| **G** | [Metropolis](#la-super-force), en costume | La super-force : tu soulèves la voiture la plus proche, même un bus ! **Clic gauche** : tu la lances ; **G** encore : tu la reposes. Tout près de la [kryptonite](#la-kryptonite) : tu la prends (ou tu l'arraches de l'armure de Lex Luthor) |
| **Clic gauche** | [Metropolis](#metropolis-chapitre-4), en costume | Un missile de Lex Luthor dans les mains (4e mission) : tu le lances vers le ciel. La [kryptonite](#la-kryptonite) dans ta main : tu la lances au loin. La lance de kryptonite à la main (11e mission) : tu la plantes dans Doomsday, de tout près |
| **B** | [Batman](#batman), à pied | Rappeler la Batmobile (à Gotham : celle que tu as choisie, dès la 2e mission, ou le [Bat](#le-bat), dès la 8e, même quand tu nages, ou le [Batpod](#le-batpod), dès la 10e) |
| **B** | [Metropolis](#le-magasin-de-star-labs), en costume | Le super-cri (si tu l'as acheté) : tout ce qui est devant toi vole |
| **B** | [New York](#le-magasin-de-la-tour-des-avengers), en costume, à pied | La Spider-Mobile arrive à côté de toi (si tu l'as achetée) |
| **1**, **2**, **3** | [Gotham](#gotham-chapitre-3) | Devant une devinette du Sphinx : ta réponse (ça ne change pas ton arme) |
| **O** | [Gotham](#le-magasin-de-lucius-fox), en costume | La vision de détective : tu vois les ennemis à travers les murs (si tu l'as achetée) |
| **O** | [Metropolis](#le-magasin-de-star-labs), en costume | La vision à rayons X : tu vois les méchants à travers les murs (si tu l'as achetée) |
| **O** | [New York](#le-magasin-de-la-tour-des-avengers), dans le costume de Miles Morales | Le camouflage : 6 secondes, les méchants ne te voient plus |
| **K** | [Gotham](#le-magasin-de-lucius-fox), en costume | Un fumigène à tes pieds (si tu en as acheté) |
| **K** | [Metropolis](#le-magasin-de-star-labs) | Krypto, le super-chien (si tu l'as acheté) : il vient, ou il rentre à la maison |
| **K** | [New York](#le-magasin-de-la-tour-des-avengers) | Le drone araignée (si tu l'as acheté) : il vient, ou il rentre à la tour des Avengers |
| **A** et **E** | [Iron Man](#iron-man) | Tirer de la main gauche (A) ou de la main droite (E) ; dans la **Mark 50** : A, le bouclier ; E, le canon |
| **A**, **Z**, **E** (vite) | [Iron Man](#iron-man), avec le code `IRONMAN` | L'armure arrive en volant, pièce par pièce, ou tu en sors |
| **H** | [Iron Man](#iron-man) | Appeler ton armure, ou en sortir |
| **H** | [Gotham](#gotham-chapitre-3) | Mettre ton costume (tu deviens Batman, ou Batgirl), même en l'air, ou repasser en civil (les pieds par terre). Ton premier costume, tu le trouves à la 1re mission |
| **H** | [Metropolis](#metropolis-chapitre-4) | Mettre ton costume (tu deviens Superman, ou Supergirl), même en l'air, ou repasser en civil (les pieds par terre). Ton premier costume, tu le trouves à la 1re mission, dans la Forteresse de Solitude. En civil, tu ne voles pas et tu n'as pas tes yeux laser |
| **H** | [New York](#new-york-chapitre-5) | Mettre ton costume (tu deviens Spiderman, ou Spider-Gwen ; tu le couds à ta 1re mission), à pied (pas en voiture, ni dans le métro ou le téléphérique), ou repasser en civil (les pieds par terre). En civil, ni toile, ni murs |
| **X** | [Iron Man](#iron-man) | Le laser des bras (si tu l'as acheté) |
| **X** | [Gotham](#le-magasin-de-lucius-fox), en costume | Le gel explosif (si tu l'as acheté) : X, tu en projettes là où tu vises ; X encore, boum ! (ça, même en civil ou en voiture) |
| **X** | [Metropolis](#le-magasin-de-star-labs), en costume | Le souffle glacé (si tu l'as acheté) : tout ce qui est devant toi gèle |
| **X** | [New York](#le-magasin-de-la-tour-des-avengers), dans le costume de Miles Morales | La décharge de venin : les méchants tout autour de toi sont paralysés |
| **Ctrl** | [New York](#le-sens-daraignée), en costume | Quand ton sens d'araignée picote (ou quand Venom ou Carnage se dresse pour frapper) : tu esquives d'un bond, et ça te rate ! (le reste du temps, **Ctrl** ou **C** : t'accroupir) |
| **I** | [New York](#les-photos-du-daily-bugle) | Poser ton appareil photo (I encore, tout près : le reprendre) |

### La danse

Tape **Q S D** trois fois de suite (A S D sur un clavier QWERTY) : B.J. met son chapeau et fait le moonwalk, tourne sur lui-même en poussant son petit cri, puis prend la pose de Michael Jackson, la main entre les jambes : « Who's bad ? ». Bouge pour l'arrêter.

**Une astuce cachée** (elle n'est dans aucune liste de touches du jeu) : tape **Maj** 3 fois de suite, très vite. Tu t'envoles comme [Superman](#superman), dans tous les chapitres, sans code de triche ! Encore 3 fois : tu arrêtes de voler… et tu tombes. (À Metropolis, en civil : d'abord **H**, ton costume.)

## Véhicules

Pour les voitures, les touches de base suffisent : voir aussi [Voitures](#voitures).

### Avion

- **Z** : accélérer ; **S** : ralentir (et freiner au sol).
- L'avion va là où tu regardes avec la souris (ou **Q D** pour tourner, **Espace** et **C** pour monter et descendre).
- **Décoller** : quand il va assez vite sur la piste, regarde vers le haut !
- **Se poser** : descends doucement, bien à plat.
- **Les figures**, en l'air : garde **Maj** enfoncé. Avec Q ou D, un tonneau ; avec Espace, un looping (avec C, un looping vers le bas), si tu voles assez vite (115 km/h). Fais-les haut dans le ciel : si une aile touche le sol, l'avion explose !

### Hélicoptère

- **Espace** : monter ; **C** : descendre.
- **Z Q S D** : avancer, reculer et aller sur le côté ; la souris pour tourner.
- On ne descend qu'une fois posé.

### Le heavy robot

Celui de la police, à 5 étoiles (voir [La police](#la-police)) :

- **Z Q S D** : marcher (**Maj** : plus vite) ; la souris pour viser ;
- **clic gauche** : la mitrailleuse ; **clic droit** : les roquettes ;
- **E** : descendre.

Il écrase les gens et les voitures sur son chemin !

### L'armure du camp militaire

Elle attend devant la porte nord du [camp militaire](#le-camp-militaire) :

- **Z Q S D** : marcher (**Maj** : plus vite) ; la souris pour viser ;
- **clic gauche** : la grosse mitrailleuse ;
- **clic droit** : les deux lance-flammes (jusqu'à 20 m) ;
- **F** : les 10 petites fusées partent d'un coup et vont toutes seules sur les ennemis que tu vois ; il faut ensuite 5 secondes pour les recharger ;
- **E** : sortir.

Ses armes ne manquent jamais de munitions. Tout ce qu'on te tire dessus, c'est elle qui l'encaisse (1 000 points, la barre dorée) : à 0, elle casse !

### Ski, snowboard et luge

Pas de moteur : c'est la pente qui te fait avancer. On ne glisse que sur la neige : plus bas, il n'y en a plus que sur les pistes.

- **Z** : pousser sur le plat (à ski avec tes bâtons, en snowboard avec le pied arrière) ;
- **S** : freiner. Pour ralentir, tourne aussi en travers de la pente ;
- **Q D** : tourner ;
- **Espace** : sauter (un mètre, et bien plus haut sur une bosse).

**Déraper** : garde **Maj** enfoncé en tournant (Q ou D). Tes skis se mettent en travers, tu tournes bien plus sec, tu freines et la neige vole. Maj + S : le freinage en travers, comme au hockey.

**Les bosses** : saute (Espace) sur une bosse, une vague ou un kicker **pendant que ça monte** sous tes skis : « Pop ! », et tu décolles très haut (jusqu'à 10 m). Après le sommet, c'est trop tard.

**Les figures**, en l'air :

| Touche | Figure |
|---|---|
| Q ou D | Une vrille (180, 360, 540…) |
| S | Un backflip |
| Z | Un frontflip |
| S + Q ou D | Un cork |
| Z + Q ou D | Un misty |
| Clic gauche ou clic droit | Un grab (safety et mute à ski, indy et mute en snowboard) : plus tu le tiens, plus il rapporte |

- Lâche les touches avant d'arriver : B.J. finit son tour tout seul.
- Si tu te reçois droit, le nom de ta figure s'affiche avec tes points (« CORK 720 ! »). Sur la tête... tu tombes (dans la neige, ça ne fait presque pas mal) !
- Après un 180, tu glisses à l'envers (en switch) : refais un 180 pour te remettre à l'endroit.

### Skis de rando

- **R** colle les peaux sous tes skis (mode montée) ou les enlève (mode descente). B.J. s'arrête, et on le voit faire, un ski après l'autre.
- Avec les peaux, **Z** te fait grimper la montagne, le talon libre, même dans une pente très raide. En descente, tu glisses encore, mais lentement (29 km/h au plus).
- Sans les peaux, ce sont des skis comme les autres : pense à les enlever en haut !

## Super-héros

Tu deviens un super-héros avec son [code de triche](#les-codes-de-triche), ou pour de bon dans [les chapitres 2 à 5](#les-chapitres-de-super-héros).

### Superman

Le code `SUPERMAN` t'habille en Superman, avec une cape qui flotte au vent. **F** : tu t'envoles ; **F** encore : tu arrêtes de voler. À Metropolis, c'est pareil, en costume (en civil : d'abord **H**, ton costume ; voir [Metropolis](#metropolis-chapitre-4)).

- **Z Q S D** : voler là où tu regardes ; **Espace** : monter ; **C** ou **Ctrl** : descendre.
- **Maj** : chaque appui te fait aller plus vite, jusqu'à 360 km/h. Espace bien les appuis : 3 fois trop vite et tu arrêtes de voler !
- Lâche toutes les touches pour t'arrêter et repartir doucement.
- **Les figures** : garde **Maj** enfoncé. Avec Q ou D, tu fais un **tonneau** (tu tournes sur toi-même) ; avec Espace, un **looping** (avec C, un looping vers le bas) : plus tu voles vite, plus la boucle est grande. Garde les touches pour enchaîner les tours ; lâche-les, et tu finis ton tour.
- **Clic gauche** : tirer en volant (pas les coups de poing).
- **Se poser** : descends jusqu'au sol, sur un toit, sur une voiture (même une voiture qui roule : elle t'emporte !) ou dans l'eau, pour te poser en douceur.

Le code te donne aussi deux super-pouvoirs :

- **Les yeux laser** : touche **9**, puis garde le clic gauche enfoncé. Deux rayons rouges partent de tes yeux, sans jamais manquer de munitions.
- **La chute qui écrase** : tombe de haut, ou arrête de voler en plein ciel. Tu ne te fais pas mal, tu te reçois sur un genou comme un super-héros, les gens et les voitures autour de toi sont écrasés, et le sol se fissure. De très haut, tu passes à travers le toit et les planchers des immeubles où l'on entre. Attention : si tu fonces vers le sol après avoir appuyé sur Maj, tu écrases tout ce qu'il y a dessous !

Superman n'est pas invincible : les balles lui font mal.

À Metropolis, en costume, tu as en plus la [super-force](#la-super-force), et les pouvoirs du [magasin de S.T.A.R. Labs](#le-magasin-de-star-labs). Mais attention à la [kryptonite](#la-kryptonite) !

### Batman

Le code `BATMAN` t'habille en Batman (cagoule aux oreilles pointues, cape noire), et la **Batmobile** apparaît à côté de toi. À Gotham (le chapitre 3), tu commences en civil : **H** met ton costume (voir [Gotham](#gotham-chapitre-3)).

- **Le grappin** : tu l'as en main. Vise un bâtiment et clique (ou appuie sur **G**, même avec une autre arme en main) : le crochet part, et le câble te tire jusque sur le toit (**Espace** pour lâcher en route).
- **La cape** : saute dans le vide et garde **Maj** enfoncé. Ta cape se déploie et tu planes là où tu regardes, en descendant tout doucement ; regarde vers le bas pour piquer et aller plus vite. Sans la cape, attention : tomber de haut fait mal !
- **Touche 9** : tes **batarangs** et tes **filets** :
  - le batarang **enflammé** met le feu ;
  - le batarang **électrique** paralyse les gens et met les voitures en panne ;
  - le batarang **explosif** fait tout sauter ;
  - le **filet** emballe les gens et arrête net les voitures ;
  - le **filet électrique** les électrocute en plus.

Batman n'est pas invincible.

#### La Batmobile

Elle roule à 223 km/h, et elle est blindée.

- **R** : ses ailes sortent, ses roues se couchent à plat et crachent des flammes bleues... et elle s'envole !
- **Z** : accélérer (jusqu'à 252 km/h) ; **S** : ralentir (elle tient en l'air sans bouger).
- La souris (ou **Q D**) pour aller où tu veux, **Espace** pour monter, **C** pour descendre.
- **Les figures** : garde **Maj** enfoncé, comme Superman. Avec Q ou D un tonneau, avec Espace ou C un looping (à l'arrêt : un salto !). Elle est blindée, elle ne craint pas le sol.
- **R** encore : elle replie ses ailes et descend vite se poser sur ses réacteurs, les roues à plat, en freinant juste avant le sol (pas sur l'eau !).
- **B** : tu l'as laissée loin, ou elle a explosé ? À pied, appuie sur B : une Batmobile toute neuve apparaît à côté de toi, et l'ancienne s'en va (il n'y en a jamais qu'une à la fois).

#### Le Bat

À Gotham, la 8e mission (« La bombe de Bane ») te donne le **Bat**, le vaisseau de Batman : tout noir, plat, en forme de chauve-souris, avec quatre rotors dans ses ailes. Il vole à 288 km/h !

- **N** : choisis-le (c'est déjà fait quand tu le reçois), et **B** : il arrive du ciel et se pose à côté de toi. Si tu nages, il t'attend juste au-dessus de l'eau : **E** pour monter, et il décolle tout de suite.
- **R** : il décolle ; ensuite, comme la Batmobile qui vole : **Z** pour accélérer, **S** pour ralentir, la souris pour aller où tu veux, **Espace** pour monter, **C** pour descendre.
- **R** encore : il se pose (pas sur l'eau !). Au sol, il n'avance que tout doucement.
- Il est blindé : il tient 6 roquettes. S'il explose, **B** en fait venir un autre.

#### Le Batpod

À Gotham, la 10e mission (« Le camion du Joker ») te donne le **Batpod**, la moto de Batman dans *The Dark Knight* : deux énormes roues, un corps noir blindé, et toi couché dessus. Il roule à 187 km/h !

- **N** : choisis-le, et **B** : il arrive à côté de toi. **E** pour monter dessus.
- Ses grosses roues le tiennent toujours debout : il ne part jamais en accident, et il pousse les voitures. Mais il est ouvert : ce qui te touche te fait mal.
- **R** : le **câble** ! Deux câbles partent devant lui, s'enroulent autour des roues de la voiture juste devant toi (à moins de 22 m)... et elle se retourne par-dessus son nez ! Le gros camion du Joker est plus dur : reste juste derrière lui pendant que le câble s'enroule. Ensuite, il faut 2 secondes pour ravoir le câble.

#### Le magasin de Lucius Fox

À Gotham, va voir **Lucius Fox** au pied de la **tour Wayne** (⚙ sur la carte) : il t'attend derrière l'accueil du grand hall de Wayne Enterprises, avec ses « nouveaux jouets ». Les costumes sont sur des mannequins, les Batmobiles sur de grands plateaux qui tournent, les gadgets et les améliorations près de la porte, avec leur prix au-dessus. Le magasin ouvre quand tu as ton premier costume.

- **E** devant un stand : tu l'achètes, ou tu le choisis si tu l'as déjà.
- **J**, n'importe où (ou [le petit menu](#le-petit-menu), **Tab**) : tu changes de costume (en costume, tout de suite ; en civil, H le met).
- **N**, n'importe où (ou le petit menu) : tu choisis une autre de tes Batmobiles, et **B** la fait venir.

| Costume | Prix | Ce qu'il change |
|---|---|---|
| **Costume blindé** | 15 000 $ | Des plaques d'armure : tu ne prends que 60 % des dégâts |
| **Costume de 1989** | 10 000 $ | Tout noir, la chauve-souris dans un ovale jaune, comme dans le film de 1989 : 85 % des dégâts |
| **Batman Beyond** | 40 000 $ | Noir, la chauve-souris rouge : tu planes presque deux fois plus loin, tu cours plus vite, 85 % des dégâts |
| **Armure anti-Superman** | 100 000 $ | Une énorme armure de métal, comme dans *Batman v Superman* : tu ne prends que 25 % des dégâts, et tes coups de poing envoient tout valser, mais tu es lent, et tu planes moins loin |

| Batmobile | Prix | Son pouvoir (**R**) |
|---|---|---|
| **Batmobile de 1989** | 25 000 $ | Très longue, avec sa grosse turbine devant : 238 km/h. **R** avec Q ou D : le **virage au grappin**, elle lance un crochet sur le côté et tourne d'un coup, sans ralentir (R tout seul : demi-tour !) |
| **Batmobile de *The Batman*** | 45 000 $ | Une voiture de course musclée, la plus rapide sur la route : 252 km/h. **R** : le **turbo**, une grande flamme, et 340 km/h pendant 3 secondes |
| **Tumbler** | 70 000 $ | Le char de *The Dark Knight* : 180 km/h, mais il tient 8 roquettes et pousse les voitures sans s'arrêter. **R** : il **saute** (4 m de haut !) et retombe sans casse |

Le [Bat](#le-bat) et le [Batpod](#le-batpod) ne sont pas à vendre : ce sont la 8e et la 10e mission qui te les donnent.

Les gadgets, quand tu es en costume :

| Gadget | Prix | Touche | Ce qu'il fait |
|---|---|---|---|
| **Vision de détective** | 12 000 $ | **O** | Tu vois les gens à travers les murs : les ennemis en rouge, les autres en bleu |
| **Fumigènes** | 8 000 $ | **K** | Une épaisse fumée grise à tes pieds : les ennemis qui y sont (ou qui y entrent) toussent, et ils ne te voient pas à travers, ni dedans |
| **Gel explosif** | 20 000 $ | **X** | Tu en projettes sur un mur, une voiture ou le sol ; **X** encore : boum ! Il ouvre un trou dans un mur mince (on passe au travers) ou dans un toit, et casse les voitures ; il n'est pas fait pour tuer (mais attention : il te fait mal aussi, si tu es tout près) |
| **Gants électriques** | 30 000 $ | les poings (**1**) | Tes coups de poing électrocutent : ceux que tu frappes restent paralysés, et les voitures tombent en panne |

Et des **améliorations**, niveau par niveau :

- plus de **vie** (de 100 à 200 points) ;
- un **grappin** plus rapide et qui porte plus loin (de 90 à 198 m) ;
- une **cape** qui plane plus loin.

Avec **Batgirl**, les costumes gardent tes cheveux roux. Le jeu se souvient de tout ce que tu as acheté.

### Spiderman

Le code `SPIDERMAN` t'habille en Spiderman. À [New York](#new-york-chapitre-5), tu es Peter Parker (ou Gwen Stacy), et c'est **H** qui te met ton costume.

- **Grimper aux murs** : avance contre un mur, et tu grimpes. **Z** pour monter, **S** pour descendre, **Q D** pour aller de côté, **Espace** pour sauter du mur. Dans un bâtiment, le plafond t'arrête : pour changer d'étage, prends l'escalier.
- **La toile** : tu l'as en main. Vise un bâtiment, même très loin (jusqu'à 300 m), et garde le **clic gauche** (ou **G**) enfoncé : ta toile s'y colle, elle te tire vers lui sans te laisser tomber, et tu te balances au bout (**Z Q S D** pour prendre de l'élan). Lâche le bouton pour t'envoler, et relance une toile en l'air sur l'immeuble suivant : d'immeuble en immeuble !
- **Lancer une voiture** : lancée sur une voiture, ta toile l'attrape. Garde le clic gauche enfoncé pour la faire tourner autour de toi, et lâche-le pour la lancer là où tu regardes !
- **Touche 9** : tes filets (les mêmes que Batman). À New York, une fois achetées à la tour des Avengers : les **toiles d'impact** et la **toile-bombe**.
- À New York, en costume : ton [sens d'araignée](#le-sens-daraignée) (**Ctrl** pour esquiver), et tu ne tues jamais (voir [Spiderman ne tue jamais](#spiderman-ne-tue-jamais)).
- Tu retombes sans te faire mal. Mais Spiderman n'est pas invincible.

### Iron Man

Au chapitre 2, à Malibu, tu es Iron Man pour de bon (voir [Malibu](#malibu-chapitre-2)). Ailleurs, le code `IRONMAN` fait venir l'armure rouge et or : elle arrive en volant, pièce par pièce, et se referme sur toi, comme dans *Iron Man 3* (attends-la sans bouger).

| Touche | Action |
|---|---|
| **H** | Appeler ton armure, ou en sortir (si tu en as choisi une autre avec J, tu sors de la tienne, et la nouvelle arrive). Au début du chapitre 2, tu n'en as pas encore : ta première mission te la donne |
| **A** et **E** | Les répulseurs de ta main gauche et de ta main droite. Garde la touche enfoncée pour tirer encore : ceux que tu touches volent en arrière |
| **R** | Le gros rayon de ton plastron, qui fait tout exploser (il faut ensuite 4 secondes pour le recharger) |
| **F** | Voler, comme Superman (mêmes touches, mêmes figures), avec des flammes sous les bottes et dans les mains. F encore pour arrêter |
| **A**, **Z**, **E**, vite, l'une après l'autre | Avec le code `IRONMAN` : tu sors de l'armure les bras en croix, en faisant un pas en avant, et elle reste debout derrière toi, vide. A Z E encore, et elle revient sur toi, pièce par pièce |
| **L** | Lever ou baisser ton masque (ou par [le petit menu](#le-petit-menu) : **Tab**) |
| **J** | Choisir une autre de tes armures (ou par le petit menu) |
| **G** | Les mini-missiles (si tu les as achetés) |
| **X** | Le laser des bras (si tu l'as acheté) |
| **M** | La carte, comme toujours |

- Sur un clavier QWERTY, A Z E, c'est Q, W et E.
- Près d'une voiture ou d'un stand, **E** fait ce qu'il fait d'habitude (monter, acheter...).
- Dans l'armure, tu ne prends que 30 % des dégâts, et tu te reçois sur un genou quand tu tombes de haut.

**L'affichage du casque** : dans ton casque, tu vois ce que voit Tony Stark.

- À gauche de l'écran, ta **batterie**. Voler et tirer la vident ; à pied, elle se recharge. Vide, tes armes ne tirent plus et tu redescends doucement, jusqu'à ce qu'elle remonte à 20 %.
- À droite, les **6 parties de ton armure** (le casque, le torse, les bras, les jambes). Elles s'abîment du côté d'où viennent les coups. À 0 %, une partie est hors service : un bras ne tire plus, le torse arrête R, une jambe t'empêche d'accélérer en volant, le casque éteint l'affichage. Puis elle se répare toute seule quand on ne te touche plus.
- Masque levé (**L**), plus d'affichage.

#### Le magasin de Stark Industries

Au chapitre d'Iron Man, va au magasin de **Stark Industries** (l'usine, ⚙ sur la carte de Malibu) : les armures t'y attendent sur des plateaux qui tournent, avec leur prix.

- **E** devant une armure : tu l'achètes, ou tu la choisis si tu l'as déjà.
- **J**, n'importe où (ou [le petit menu](#le-petit-menu), **Tab**) : tu choisis une autre de tes armures, et **H** la fait venir, chacune à sa façon.

| Armure | Prix | Comment elle arrive, ce qu'elle a en plus |
|---|---|---|
| **Mark V** | 8 000 $ | Elle sort d'une valise qui tombe du ciel à tes pieds, et se déplie autour de toi |
| **War Machine** | 25 000 $ | Grise, elle arrive tout entière en volant et se pose derrière toi, ouverte : tu recules dedans. **R** : sa mitrailleuse d'épaule |
| **Mark 50** | 60 000 $ | Elle coule de ton réacteur, en métal liquide, jusqu'au bout de tes doigts. **A** : ta main gauche devient un bouclier, qui arrête ce qui vient de devant ; **E** : ta main droite devient un canon |
| **Hulkbuster** | 120 000 $, ou la mission « Hulkbuster », qui te la donne | Verte comme Hulk, elle sort d'une capsule tombée du ciel en feu : tu deviens énorme, tes coups de poing envoient valser les gens et les voitures, mais tu voles deux fois moins vite |

Le magasin vend aussi des **améliorations**, pour toutes tes armures :

- les **mini-missiles** (**G**) : ils partent de tes épaules et suivent les ennemis ;
- le **laser des bras** (**X**) : un genou à terre, tu tournes sur toi-même, et le laser coupe tout autour de toi... attention aux passants !
- un meilleur **réacteur**, niveau par niveau : moins de dégâts, des répulseurs plus forts, un vol plus rapide, une batterie qui dure plus longtemps.

Avec **Pepper Potts**, la première armure, c'est **Rescue**. Le jeu se souvient de tout ce que tu as acheté.

## Le pays

Il faut environ 3 minutes en voiture pour le traverser. Des routes de campagne et des ponts relient les villes :

- **Los Santos**, au sud : Vinewood, le centre et ses gratte-ciel, la plage de Vespucci, l'aéroport, le port ;
- les **collines de Vinewood** ;
- le **désert de Grand Senora** ;
- **Sandy Shores**, au bord de l'Alamo Sea ;
- **Grapeseed** et ses champs ;
- le **mont Chiliad** et **Paleto Bay**, au nord ;
- à l'est, les très hautes montagnes enneigées du **mont Gordo** et du **San Chianski**.

### Les bâtiments où l'on entre

- **Les magasins** : l'armurerie, les supérettes, les stations-service, le garage LS Customs, la banque.
- **L'hôpital** et le **commissariat** (monte sur le toit !).
- **Chez toi et tes amis** : tes villas, la maison de Franklin, la villa de Michael (avec piscine), la caravane de Trevor.
- **Ailleurs** : le bar Yellow Jack, les fermes, les hangars d'avions, les entrepôts du port.
- **Chez l'ennemi** : le bunker, le donjon du château, et au camp militaire le bureau de la commandante, le garage et trois bâtiments à étage (monte sur leur toit !), puis le bunker secret (quand il est ouvert).
- **À braquer** : le musée d'art, la bijouterie Vangelico et la banque Pacific Standard.
- Au gratte-ciel **Maze Bank**, un ascenseur t'emmène sur le toit, à 141 m.

### Les immeubles

- Un immeuble sur 5 a une porte ouverte. Entre, monte l'escalier d'étage en étage, et va sur le toit : par l'escalier, par une échelle ou par un escalier de secours dehors.
- Certains ont une terrasse, où l'on monte par l'intérieur ou par dehors, avec un étage plus petit posé dessus.
- Chaque étage est meublé : un appartement (chambre, salle de bain, salon avec la télé, cuisine), un loft ou des bureaux. Les grands immeubles ont aussi une chambre d'enfant et une salle de jeux avec un billard et des bornes d'arcade.
- Des objets à voler tournent au-dessus des meubles : voir [Les objets à voler](#les-objets-à-voler).

### La montagne et le ski

Le mont Gordo monte à 850 m (le mont Chiliad fait 270 m). Tout le haut est blanc ; en descendant, la neige s'en va par plaques, sauf sur les pistes. Sa station de ski (❄ bleu sur la mini-carte) est au bord de la route, à l'est de Grapeseed. C'est un vrai domaine skiable :

- **Le bus des pistes** : sur la place où tu commences, juste devant toi, un bus blanc « SKI SHUTTLE » (N turquoise sur la mini-carte). Va près de sa porte et appuie sur E : te voilà à l'arrêt de bus de la station, au pied des pistes. Un autre bus t'y attend pour rentrer.
- **4 remontées** : le télésiège du mont Gordo (tout en haut en 45 secondes), la télécabine des Marmottes (jusqu'à mi-hauteur), et au col entre les deux montagnes, le télésiège du San Chianski et le télésiège du Col. E au départ, sous le toit de la gare : les sièges ralentissent pour que tu montes, et le garde-corps se baisse en route. E en route pour sauter du siège... de haut !
- **8 pistes balisées** par des piquets de leur couleur : bleue (Les Marmottes), rouges, noires (La Gordo, Le San Chianski), et jaune pour le hors-piste. Elles sont dessinées sur la carte (M).
  - Sur leurs côtés, des **kickers** : prends-les vite, et tu t'envoles !
  - En travers, des **champs de bosses** et de grosses **vagues** de neige, avec des lignes bleues pour les voir de loin : saute dessus au bon moment pour faire des figures.
- **Le boardercross** : une piste en zigzag avec des virages relevés, des bosses et trois kickers, chronométrée de la banderole DÉPART à la banderole ARRIVÉE. Bats ton record !
- **D'autres skieurs** descendent les pistes et prennent les remontées. Attention à ne pas leur rentrer dedans.
- **Le matériel** : dans chaque gare, des **skis**, un **snowboard**, une **luge** et des **skis de rando** t'attendent, et tu peux les prendre sur les remontées. B.J. s'habille pour l'occasion : combinaison fluo des années 80 et bâtons à ski, tenue de rider en snowboard, collant-pipette Mammut, bandeau et lunettes de soleil en skis de rando... et en luge, surprise !
- **La vitesse** : plus la pente est raide, plus tu vas vite. Jusqu'à 108 km/h à ski, 115 km/h en snowboard et 79 km/h en luge.
- **Les chutes** : la neige amortit, on se reçoit sans tomber, même de très haut. Si tu tombes quand même, 3 fois sur 4 tes skis restent plantés dans la neige à côté de toi (E pour les reprendre) ; sinon ils partent au loin. Ils ne cassent jamais, et il en revient toujours aux gares. Attention aux sapins et aux pylônes : là, tu tombes, et tu roules dans la neige !

Les touches sont dans [Ski, snowboard et luge](#ski-snowboard-et-luge).

### Le jour et la nuit

| Moment | Durée |
|---|---|
| Le jour | 5 minutes |
| Le coucher du soleil | 1 minute |
| La nuit | 6 minutes |
| Le lever du soleil | 30 secondes |

- L'heure est en haut à droite (☀ le jour, ☾ la nuit), et le jeu te prévient quand le soleil se couche.
- La nuit est sombre et bleue, au clair de lune. À la campagne, on distingue juste les formes, les étoiles et la lune, et les phares de ta voiture s'allument tout seuls. En ville, les lampadaires et les fenêtres sont allumés.
- La nuit, il y a moins de passants et de voitures, mais les gangs sont deux fois plus nombreux, et certains de leurs membres se promènent par deux dans les rues : ne t'approche pas d'eux une arme à la main !
- À [Gotham](#gotham-chapitre-3), il fait toujours nuit, il pleut et il y a du brouillard. Mais la ville ne dort jamais : ses rues restent pleines de monde.
- À [Metropolis](#metropolis-chapitre-4), il fait toujours jour : il est toujours midi.
- À [New York](#new-york-chapitre-5), le jour et la nuit tournent, comme à Los Santos : la nuit, les écrans de Times Square (ils éclairent la place) et la flamme de la statue de la Liberté s'allument. La nuit y est deux fois plus claire qu'à Los Santos : la ville éclaire le ciel.

### Tes villas

Tu as 26 villas (⌂ orange sur la mini-carte), en ville, sur les collines et au bord de la mer, avec une piscine, des palmiers et une voiture de sport : il y en a toujours une pas trop loin.

Monte dans ta chambre, à l'étage, et appuie sur **E** près du lit (ça marche aussi chez Michael et chez Franklin) : tu dors jusqu'au moment suivant (le coucher du soleil, la nuit, le lever du soleil ou le matin), et tu te réveilles avec toute ta vie. Pas avec la police aux trousses : sème-la d'abord !

### La carte

La touche **M** affiche tout le pays en plein écran et met le jeu en pause.

- On y voit où on est (flèche blanche), l'objectif (point jaune), le nom des villes et les lieux importants.
- La légende, à gauche, dit ce que veut dire chaque rond.
- Elle te dit aussi dans quelle colonne et quelle ligne du tableau `CARTE` tu es.

Quelques signes de la mini-carte :

| Signe | Lieu |
|---|---|
| Point jaune | Ton objectif (avec une colonne lumineuse) |
| A orange | L'armurerie |
| + rouge | L'hôpital |
| G violet | Le garage LS Customs |
| W rouge | Le château Wolfenstein |
| U, V, Q | Le musée d'art, la bijouterie Vangelico, la banque Pacific Standard |
| C orange | Les pistes de cascades |
| ❄ bleu | La station de ski |
| N turquoise | Le bus des pistes |
| ⌂ orange | Tes villas |
| ★ vert | Le camp militaire |
| ? | Le bunker secret |
| Point rouge | Un appel de la police (dans les chapitres de super-héros) |
| ⚙ | Un magasin de super-héros : l'usine Stark Industries (à Malibu), la tour Wayne et le magasin de Lucius Fox (à Gotham) |
| ⌂ $ † A ⚗ Z ◯ | À Gotham : le manoir Wayne, la banque de Gotham, la cathédrale, l'asile d'Arkham, Ace Chemicals, le zoo, le stade |
| ? vert | Le repaire du Sphinx (à Gotham) : la DeLorean y est cachée |
| M rouge | Une gare du monorail (à Gotham) |
| ø L ★ ♦ ❄ K ✈ | À Metropolis : le Daily Planet, la tour LexCorp, S.T.A.R. Labs (et son magasin), la statue de Superman, la Forteresse de Solitude, la ferme Kent, la base militaire |
| ♣ violet | Le vieux théâtre (à Metropolis) : la DeLorean y est cachée |

## Vie, armes et police

### La vie

- Elle remonte toute seule si on n'est pas touché pendant 5 secondes.
- Les **trousses de soin** rendent 50 points.
- En voiture, on prend beaucoup moins de dégâts.
- Le **gilet pare-balles** prend les dégâts à la place de ta vie (barre bleue). Il y en a un dans chaque armurerie et chaque commissariat, un dans le bunker et un dans le château.
- **WASTED** : si tu meurs, tu te réveilles à l'hôpital le plus proche (+ rouge sur la mini-carte) et tu perds 100 $ (sans descendre sous 0 : une dette d'amendes, elle, reste).

### Sauts et chutes

- **Saute sur les voitures** (Espace) : sur leur capot, leur toit, et par-dessus ! Les plus hautes (4x4, minibus...) demandent deux sauts : le capot, puis le toit. Debout sur une voiture qui roule, tu pars avec elle.
- Tomber de plus de 4 m fait mal (de 14 m, on meurt ; dans l'eau, rien), et le gilet ne protège pas.
- La **neige** amortit très fort : dessus, tu peux tomber de 20 m sans rien sentir, et sauter du télésiège.
- Après une grosse chute, B.J. se reçoit sur un genou, ou fait une roulade s'il courait.
- Si tu sors d'une voiture qui roule, il tombe : il tape le sol, roule sur lui-même en glissant, reste couché un instant, puis se relève (au-dessus de 36 km/h, ça fait mal).
- Avec le code `SUPERMAN` ou `DIEU`, c'est le contraire : tomber de haut ne te fait rien, et ça écrase tout autour de toi. Avec `SPIDERMAN`, tomber ne fait pas mal non plus.

### Dans l'eau

Tu nages dans la mer, les lacs et les rivières (sans pouvoir tirer). Une voiture qui entre dans l'eau profonde coule : tu en sors à la nage. Aux pontons, des hors-bord et des jet-skis t'attendent. En bateau, tu passes sous les ponts : ceux des villes sont bombés, comme sur les canaux d'Amsterdam (4 m au-dessus de la rue, en leur milieu).

### Les personnages

Touchés, ils encaissent ; tués, ils s'effondrent et tombent à la renverse ; renversés par une voiture, ils volent, retombent et roulent ; une explosion les souffle au loin. Doucement, ils s'en relèvent. En courant, tu renverses les passants que tu bouscules.

### Les armes

- On commence avec les poings et un couteau.
- Les autres s'achètent à l'**armurerie** (A orange sur la mini-carte) ou se ramassent sur les ennemis : pistolet, mitraillette, fusil à pompe, fusil d'assaut.
- Le **fusil de sniper** ne se vend qu'à l'armurerie : vise avec le clic droit pour regarder dans sa lunette et toucher de très loin.
- L'armurerie vend aussi un **masque à gaz**.
- Un tir à la tête fait beaucoup plus de dégâts.
- Hitler tire au **bazooka**, et le lâche quand on le tue. Ses roquettes volent moins vite qu'une voiture mais plus vite que toi, explosent et font sauter les voitures : cours sur le côté pour les esquiver !

### Les objets à voler

Dans les immeubles, des objets tournent au-dessus des meubles. Ils reviennent au bout de 10 minutes.

- **Anneau violet** : un objet de valeur à voler (collier de perles, montre en or, bague en diamant, gros diamant, lingot d'or, liasse de billets, console de jeux, ordinateur portable, téléphone : de 150 à 1 500 $). Attention : si la police te voit, c'est une étoile.
- **Anneau turquoise** : un bonus (des munitions pour tes armes, une boisson énergisante pour courir plus vite pendant 30 secondes, un pot-de-vin qui enlève une étoile), et parfois une trousse de soin ou un gilet.
- **La banque** : son coffre-fort contient 2 000 $... mais les prendre te donne 3 étoiles d'un coup !

### La police

Faire des bêtises donne des **étoiles** (jusqu'à 5) :

| Étoiles | Ce qui arrive |
|---|---|
| 2 et plus | La police arrive en voiture |
| 4 | Des fourgons blindés qui roulent vite amènent des policiers d'élite |
| 5 | Le **heavy robot**, comme dans *Wolfenstein : The New Order* : une énorme mitrailleuse et des roquettes, et un policier dans la cabine |

- **Le heavy robot** : casse la vitre de la cabine, puis abats le pilote ou éjecte-le (E)... et pilote le robot toi-même ! (Les touches sont dans [Le heavy robot](#le-heavy-robot).)
- **Semer la police** : reste 12 secondes hors de sa vue pour perdre une étoile. Un mur te cache et arrête les balles : mets-toi à l'abri dans un immeuble, loin de la porte.

### Les gangs

| Gang | Couleur | Où |
|---|---|---|
| Families | Vert | Le sud de Los Santos |
| Ballas | Violet | Le sud de Los Santos |
| Vagos | Jaune | Le sud de Los Santos |
| Lost MC | Noir | Sandy Shores |

- Leur quartier est colorié sur la carte.
- Ils te laissent tranquille... sauf si tu les frappes, si tu tires près d'eux ou si tu t'approches avec une arme à la main. Là, tout le gang t'attaque !
- La nuit, ils sont deux fois plus nombreux, et certains se promènent dans les rues.

## Voitures

Elles circulent en ville et sur les routes de campagne. Elles penchent dans les pentes, décollent sur les bosses et au bout des tremplins, et retombent plus ou moins bien. Appuie sur **E** à côté d'une voiture pour éjecter le conducteur et la voler.

Il y en a **16 types**, chacun avec sa vitesse et son bruit de moteur :

- la classique, le minibus, la limousine, la **Coccinelle**, le **Skoda Kodiaq** 2025, l'**Audi TT**, la **Rolls-Royce**, l'**Audi Quattro** de rallye et l'**Austin Mini** ;
- la **Porsche** (180 km/h !) et la **Lamborghini**, la plus rapide (209 km/h !) ;
- le gros **4x4** du désert ;
- le **tricycle**, la **moto** (elle penche dans les virages) et le **Segway** (on est debout dessus). Attention : sur ces trois-là, rien ne te protège des balles, et dans un accident tu es éjecté !
- la **DeLorean** : il n'y en a qu'une, cachée dans le bunker secret. À 88 miles à l'heure, soit 142 km/h, elle voyage dans le temps... (voir [La DeLorean](#la-delorean)).

### Les dégâts

- Une voiture qui cogne s'écrase là où elle a tapé, d'autant plus que le choc est fort, et encore plus à chaque nouveau choc.
- Ses vitres se fêlent puis se brisent (on voit le trou noir et des bouts de verre), ses pare-chocs et ses rétroviseurs tombent, ses phares s'éteignent, ses roues se tordent (elle tire d'un côté) et son moteur fume et va moins vite.
- Les balles font des trous dans la tôle, cassent les vitres et **crèvent les pneus**. Sur les murs et par terre, elles laissent des **impacts**, les tiennes comme celles des ennemis.
- Le garage **LS Customs** (G violet) répare gratuitement la voiture dans laquelle tu entres.

### Les accidents

- Au-dessus de 40 km/h, un choc envoie les voitures en tête-à-queue, en l'air ou en **tonneaux**, selon la force et l'endroit du choc et leur poids (un fourgon renverse une Porsche).
- Une roquette fait voler les voitures. Une balle dans un pneu à grande vitesse fait partir la voiture en toupie : elle renverse les piétons et envoie valser les voitures qu'elle touche.
- **Le feu** : si ta voiture finit sur le côté ou sur le toit, ou si elle est trop abîmée (elle fume gris, puis noir), elle prend feu et explose au bout de 5 secondes. Sors vite (E) ! Tu peux sauter même en pleins tonneaux.
- Tirer sur une voiture touche celui qui la conduit : tué, il tombe de la voiture... et la police te donne une étoile.
- Les **lampadaires** tombent quand tu fonces dedans.
- Les places sont entourées de **bornes en béton** qui cassent le dessous de la voiture et la font décoller (le 4x4 passe au-dessus).
- De temps en temps, un **dos d'âne** jaune et noir traverse la rue : les autres voitures ralentissent, mais toi, pris à fond, il te fait sauter !
- Les **ponts** des villes sont bombés : même lancée à fond, ta voiture reste collée à la route (mais le Tumbler peut y sauter, avec B). Sur tous les ponts, en voiture comme à moto, les **garde-fous** te retiennent : tu glisses le long (des étincelles !) au lieu de tomber à l'eau, même si tu arrives de travers. À pied, tu peux toujours sauter par-dessus ceux des routes de campagne.

### Les cascades

Deux pistes comme dans le jeu *Stunts* (C orange sur la mini-carte) :

- le **Stunt Park de Palomino**, à l'est de Los Santos : un tremplin, un looping, des bosses, un virage relevé, un tire-bouchon et un pont ;
- les **Sauts de Grand Senora**, près de Harmony : trois grands tremplins et un pont.

Une voiture t'attend au départ. Dans le looping, il faut au moins 76 km/h pour passer en haut, sinon tu tombes sur le toit... et ta voiture prend feu !

### Avions et hélicoptères

À l'aéroport de Los Santos, un avion t'attend sur la piste, d'autres dans les hangars, et deux hélicoptères sur leurs hélistations (H). Il y a aussi un avion à l'aérodrome de Sandy Shores et un dans le hangar de Fort Zancudo. Attention : s'écraser les fait exploser ! (Les touches sont dans [Véhicules](#véhicules).)

## Les missions du chapitre 1

Suis le **point jaune** sur la mini-carte, et la colonne lumineuse.

| | Mission | Ce qu'il faut faire |
|---|---|---|
| 1 | Le colis | Récupérer un colis et le livrer dans le centre de Los Santos |
| 2 | Armé jusqu'aux dents | Acheter un pistolet à l'armurerie |
| 3 | Voleur de voitures | Voler une voiture et l'amener au garage LS Customs |
| 4 | Course-poursuite | Faire monter la police à 3 étoiles, puis la semer |
| 5 | Opération bunker | Éliminer le Kommandant dans le bunker nazi de Fort Zancudo |
| 6 | Le château Wolfenstein | Le boss final : éliminer Hitler, dans le château Wolfenstein (W rouge sur la mini-carte) |
| 7 | Mad Max | Faire blinder une voiture rapide au garage LS Customs |
| 8 | Le musée d'art | Le premier [braquage](#les-braquages) |
| 9 | La bijouterie Vangelico | Le deuxième braquage |
| 10 | Le casse de la Pacific Standard | Le plus gros braquage |
| 11 | Le camp militaire | Vider le [camp militaire](#le-camp-militaire), puis partir au chapitre 2 dans la DeLorean |

### Les braquages

D'abord, il te faut une voiture pour t'enfuir, rapide et blindée. Amène une voiture rapide (Porsche, Lamborghini, Audi Quattro, Audi TT, DeLorean ou Rolls-Royce) au garage LS Customs et paie le garagiste (5 000 $) : il la blinde façon Mad Max (les balles ne passent plus, elle tient 3 roquettes). Puis :

- le **musée d'art** (U) : un grand tableau, des bijoux, une couronne et des statues, gardés par des vigiles armés et des chiens ;
- la **bijouterie Vangelico** (V) : le gros diamant. L'alarme hurle et clignote, et lâche une fumée toxique : achète un masque à gaz à l'armurerie !
- la **banque Pacific Standard** (Q) : passe les lasers rouges sans les toucher (sinon, des mitrailleuses tirent pendant 5 secondes), perce la porte du coffre-fort (40 secondes à tenir), fais sauter la grille à l'explosif, et prends le pactole.

Chaque fois, beaucoup de police arrive, et vite. Sème-la, puis rapporte le butin à la planque, la caravane de Trevor à Sandy Shores : entre dedans à pied, jusqu'à la colonne jaune (ta voiture blindée peut rester dehors).

### Le camp militaire

C'est la 11e mission (300 000 $).

- **Où** : ★ vert sur la mini-carte, tout au nord-est du pays, au pied du mont Gordo, au bord de la plage. Une route de 2 km y mène depuis la Senora Freeway, par la côte nord.
- **Le camp** est grand (134 m de côté) : une enceinte, deux portes (au nord et à l'ouest), des rues, cinq baraques, trois bâtiments à étage où l'on entre (un escalier monte jusqu'au toit), un garage, un dépôt, quatre miradors...
- **Les militaires** : la commandante **Irene Engel** y garde un bouton rouge avec ses **150 militaires**. Ils ne sont jamais plus de 8 à 15 à la fois : dès que tu en élimines, d'autres sortent des baraques, et certains te tirent dessus **d'en haut**, depuis les miradors et les toits.
- **L'alarme** : tant que tu restes **dehors**, ils te laissent tranquille. Dès que tu passes une porte (ou que tu leur tires dessus de dehors), l'alarme hurle, les gyrophares clignotent, et tout le camp t'attaque, en contournant les bâtiments pour te rejoindre.
- **L'armure** : à pied, c'est presque impossible. Devant la porte nord attend une **grosse armure** en ferraille, comme la toute première d'Iron Man. Monte dedans (E) : mitrailleuse, lance-flammes et fusées téléguidées (F) ; voir [L'armure du camp militaire](#larmure-du-camp-militaire). Elle encaisse 1 000 points à ta place. Si elle casse, éloigne-toi (ou meurs...) : une armure neuve reviendra devant la porte, et les militaires que tu as éliminés le restent.
- **Le bouton rouge** : le camp vidé, entre dans le bureau de la commandante, au nord-est du camp (elle t'attend derrière la cloison), et appuie sur le bouton rouge. Un peu plus haut dans la montagne, au bout d'une route qui part juste avant le camp, la porte blindée du **bunker secret** (? sur la mini-carte) descend dans le sol.
- **La DeLorean** : dans le bunker secret, la seule **DeLorean** du pays. Monte dedans, trouve une longue ligne droite, et fonce à 88 miles à l'heure (142 km/h) pendant 3 secondes : elle t'emmène au chapitre 2 !

## Les chapitres de super-héros

Le jeu se joue en chapitres, un par héros :

| Chapitre | Ville | Avec B.J. | Avec Jess |
|---|---|---|---|
| 1 | Los Santos | B.J. (les 11 missions) | Jess |
| 2 | Malibu | **Tony Stark**, alias **Iron Man** | Pepper Potts |
| 3 | Gotham, où il fait toujours nuit, sous la pluie | **Bruce Wayne**, alias **Batman** | **Barbara Gordon**, alias **Batgirl** |
| 4 | Metropolis, en plein jour | **Clark Kent**, alias **Superman** | **Kara Danvers**, alias **Supergirl** |
| 5 | New York, où le jour et la nuit tournent | **Peter Parker**, alias **Spiderman** | **Gwen Stacy**, alias **Spider-Gwen** |

- Malibu a ses 12 missions d'Iron Man, avant celle de la DeLorean ; Gotham, ses 12 missions de Batman, contre le Pingouin, Double-Face, Bane et le Joker, avant celle du Sphinx et de la DeLorean ; Metropolis, ses 12 missions de Superman, contre Lex Luthor, Brainiac, le général Zod et Doomsday, avant celle de Mister Mxyzptlk et de la DeLorean ; New York, ses 19 missions de Spiderman, contre Crusher Hogan, le Vautour, le Bouffon vert, Docteur Octopus, Venom et Carnage, avant celle de Mysterio et de la DeLorean.
- Chaque chapitre a sa ville : Malibu, Gotham, Metropolis et New York.
- Chaque chapitre commence par le logo de son héros (« CHAPITRE 2 »), qui s'en va à sa façon, et par des bulles d'aide qui t'apprennent ses pouvoirs.
- Dans les chapitres 2 à 5, le code de triche de ton super-héros est toujours allumé (à Gotham, à Metropolis et à New York, quand tu es en costume), et ceux des autres super-héros ne marchent pas.
- Tu gardes ton argent d'un chapitre à l'autre, mais pas tes armes : chaque chapitre garde les siennes, et tu les retrouves en y revenant (ses missions recommencent).

### La DeLorean

- À la fin d'un chapitre, retrouve-la (le point jaune), monte dedans, et tiens **88 miles à l'heure** pendant **3 secondes** : des éclairs bleus courent sur la carrosserie, le nez prend feu... et elle disparaît dans un éclair, en laissant deux traces de pneus en feu !
- Le **tableau de bord**, en haut de l'écran, montre où tu vas (en rouge), où tu es (en vert) et d'où tu viens (en jaune). **T** change de destination, pour revenir à un chapitre d'avant.
- Dans un nouveau chapitre, elle repart toute seule en arrivant : il faudra la retrouver.
- Si tu la casses avant de l'avoir retrouvée, pas de panique : une neuve revient dans sa cachette au bout de 4 secondes.
- Dans un chapitre fini, elle reste à toi : à pied, **T** la fait venir.

### Malibu (chapitre 2)

La côte de Los Angeles. Tu commences devant la **villa de Tony Stark**, au bout de la pointe de Malibu, sur la falaise, comme dans les films (du verre entre de grands plateaux blancs arrondis, et un salon rond). Entre dans son atelier, où ses voitures et ses armures t'attendent (monte sur le toit, il y a une plateforme pour te poser).

**À voir** :

- la **tour Stark** (STARK en lettres lumineuses tout en haut ; un ascenseur monte jusqu'au toit) ;
- la **Stark Expo** et son grand globe ;
- l'usine **Stark Industries** ;
- la **jetée de Santa Monica**, avec sa grande roue et ses montagnes russes ;
- le panneau **HOLLYWOOD** sur la colline ;
- la **base aérienne** dans le désert (avec des avions et des hélicoptères) ;
- la **grotte des Dix Anneaux**, au pied d'une colline, dans le désert ;
- le **repaire du Mandarin**, tout au bout de la côte ;
- l'île de **Catalina**, au large.

**Ton armure** : tu es **Tony Stark** en costume et lunettes de soleil (ou **Pepper Potts** en tailleur). Au début, tu n'as pas encore d'armure (le magasin de Stark Industries est fermé) : ta première mission te la donne. Ensuite, appuie sur **H**, et ton armure arrive en volant ! H encore : tu en sors. Pepper a l'armure **Rescue**, bleue et violette, avec des ailes qui s'ouvrent quand elle vole. Au magasin de Stark Industries, achète d'autres armures (la Mark V, War Machine, la Mark 50 et la **Hulkbuster** verte) et des améliorations : voir [Le magasin de Stark Industries](#le-magasin-de-stark-industries).

**Les missions d'Iron Man** suivent les films :

1. **La grotte des Dix Anneaux** : tu vas montrer tes nouveaux missiles à l'armée, tout près du départ... et c'est une **embuscade** ! Une bombe tombe, l'écran devient noir, et tu te réveilles au fond de la grotte des Dix Anneaux, dans une cellule, au bout d'une longue galerie qui tourne sous la colline. Monte dans la **Mark I**, ta toute première armure, en ferraille. Casse la porte de ta cellule, suis la galerie, pleine de gardes, et casse la grande porte de la grotte. Chasse au lance-flammes les Dix Anneaux qui sortent des tentes de leur camp, puis bats leur chef, **Raza**, qui est chauve et tire au lance-roquettes (esquive ses roquettes : elles font reculer la Mark I !). Il est coriace : tes fusées lui font peu de mal, et il recule devant tes lance-flammes.
2. **Le premier vol** : essaie la **Mark II**, argentée, en volant dans des anneaux au-dessus de la pointe de Malibu, puis monte à 450 m... jusqu'à ce que ton armure gèle (rallume-la avec F !).
3. **Le pompier volant** : sauve les gens coincés sur le toit d'une **tour en feu**. E juste à côté d'eux : tu les prends dans tes bras, et tu les poses près des pompiers. Si tu en tues un par mégarde, un autre sort sur le toit.
4. **Iron Monger** : **Obadiah Stane** t'arrache ton réacteur ! Retrouve vite l'ancien, au salon de ta villa, avant d'affronter **Iron Monger**, sa grosse armure, sur le toit de Stark Industries (astuce : s'il te suit trop haut, lui aussi gèle !).
5. **Whiplash** : cours le **Grand Prix de Santa Monica** dans ta Formule 1, à travers les portes dorées... jusqu'à ce que **Whiplash** et ses fouets électriques coupent ta voiture en deux. Happy arrive en Rolls avec la valise de ta **Mark V** !
6. **Les drones de Hammer** : à la **Stark Expo**, abats les drones de Hammer avec **War Machine**, puis Whiplash dans son armure. Emmène vite Pepper à plus de 150 m (le cercle rouge de la carte) : les drones explosent en une énorme boule de feu, qui souffle tout ce qu'elle touche ! Ensuite, pose-toi pour déposer Pepper.
7. **La villa attaquée** : les hélicoptères du Mandarin attaquent ta villa... qui tombe dans la mer. Va repêcher Pepper.
8. **Le faux Mandarin** : au repaire du Mandarin, les soldats **Extremis** brûlent, guérissent tout seuls et explosent. Le Mandarin n'est qu'un acteur, **Trevor Slattery**, et le vrai, c'est **Aldrich Killian** !
9. **Chute libre** : **Air Force One** est attaqué au-dessus de la mer. Rattrape ses 13 passagers qui tombent du ciel (ils se tiennent par la main sous toi !) et pose-les sur la plage.
10. **La fête des armures** : au port, 8 de tes armures arrivent pour t'aider contre les soldats Extremis et Killian, et finissent en feu d'artifice.
11. **Hulkbuster** : **Hulk** se déchaîne, et Veronica t'envoie la **Hulkbuster**. Calme-le sans trop casser la ville (on te fait payer les dégâts !).
12. **L'armée d'Ultron** : abats l'armée d'**Ultron** avec War Machine, puis Ultron lui-même, qui t'attend en haut de la tour Stark.
13. **Le repaire du Mandarin** : le Mandarin a caché la DeLorean dans son repaire, gardée par ses soldats Extremis. Va la reprendre !

### Gotham (chapitre 3)

La ville de Batman. Il y fait **toujours nuit**, il **pleut** et il y a du **brouillard** : au loin, tout disparaît dans la brume, les rues mouillées brillent sous les lampadaires, et des milliers de fenêtres sont allumées. Tu commences devant le **manoir Wayne**, sur sa colline, à l'ouest de la rivière.

**À voir** :

- le **vieux Gotham**, au centre : de vieux immeubles et de vieux gratte-ciel de pierre noire, aux fenêtres pointues, avec des toits pointus, des gargouilles et des statues ;
- la **cathédrale**, au milieu du vieux Gotham : ses vitraux qui brillent, sa rosace, et son clocher (grimpe au grappin sur sa plateforme, à 57 m !) ;
- la **tour Wayne**, la plus haute de la ville (174 m), avec WAYNE en lettres d'or ; dans son grand hall, le magasin de **Lucius Fox** (voir [Le magasin de Lucius Fox](#le-magasin-de-lucius-fox)), et un ascenseur qui monte jusqu'au toit ;
- les tours de verre de **Midtown**, la **banque de Gotham**, et **Robinson Park** avec son **zoo** (et ses pingouins) ;
- le **commissariat** (GCPD), avec le **Bat-signal** sur son toit ;
- le **canal**, qui coupe la ville en deux, l'**autoroute**, le **stade**, le **port** et l'usine **Ace Chemicals** et ses cuves vertes ;
- l'**asile d'Arkham**, sur son île, au bout d'un pont ;
- le **bas de la ville** : l'autoroute passe le long des quais dans un long tunnel de béton, sombre, sous un parc (comme dans *The Dark Knight*) ;
- le **repaire du Sphinx** (un grand ? vert sur son toit) : la DeLorean y est cachée ;
- la **Batcave**, sous le manoir Wayne : une grotte immense, son lac, ses chauves-souris, le Batordinateur sur son île (on y descend par le vieux puits du jardin, et on en remonte par le vieil ascenseur) ;
- les **égouts**, sous la colline de Bristol : leur grande bouche s'ouvre sur la rivière.

**En civil, puis en costume** : tu es **Bruce Wayne**, en costume sombre et cravate rouge (ou **Barbara Gordon**, veste verte, lunettes et cheveux roux). Appuie sur **H** : des chauves-souris tourbillonnent autour de toi, et tu deviens **Batman** (ou **Batgirl**, ses longs cheveux roux qui sortent de la cagoule) ! Tu peux le mettre n'importe où, même en tombant d'un toit (et hop, tu planes !) ; **H** encore : tu repasses en civil, mais seulement les pieds par terre. En civil, pas de gadgets : ni grappin, ni batarangs, ni cape, et **B** n'appelle pas la Batmobile (mais si elle est déjà là, tu peux la conduire). Au tout début, tu n'as pas encore de costume (et le magasin de Lucius Fox est fermé) : ta première mission te le fait trouver ; ta **Batmobile**, elle, arrive à la 2e mission. Au magasin de Lucius Fox, achète d'autres costumes, d'autres Batmobiles, des gadgets et des améliorations : voir [Le magasin de Lucius Fox](#le-magasin-de-lucius-fox).

**Le monorail** : un train qui roule en hauteur au-dessus des rues, des Narrows à la tour Wayne, en passant par le vieux Gotham. Prends l'ascenseur jusqu'au quai d'une gare (M rouge sur la carte), attends le train, et appuie sur **E** pour monter. Tu regardes la ville par la fenêtre, et **E** à la gare suivante pour descendre.

**Le Bat-signal** : quand la police t'appelle (des voyous braquent un magasin, ou au début de la 5e et de la 9e mission, quand le commissaire Gordon a besoin de toi), un grand faisceau monte du toit du commissariat, et la chauve-souris se dessine sur les nuages. À la dernière mission, c'est un point d'interrogation : le Sphinx l'a détourné !

**Batman ne tue jamais** : à Gotham, ceux que tu bats ne meurent pas. Ils tombent **assommés**, avec trois étoiles qui tournent au-dessus de leur tête, même avec le batarang explosif, le gel explosif ou la Batmobile (et tombés à l'eau, ils flottent jusqu'au bord). Une voiture de police arrive, sirène hurlante : deux policiers leur passent les menottes et les emmènent. Un passant assommé se relève au bout de 10 secondes et s'enfuit... mais il compte quand même comme une victime !

**Les missions de Batman** (avec Batgirl, ce sont les mêmes) :

1. **La Batcave** : approche-toi du vieux puits, dans le jardin du manoir... la margelle s'effondre, et tu tombes 90 m plus bas, dans le lac d'une grotte immense pleine de chauves-souris : la **Batcave** ! Prends ton premier costume dans sa vitrine (**E**), monte au grappin sur la corniche, saute et plane avec ta cape jusqu'à l'île du Batordinateur, puis remonte au manoir par le vieil ascenseur.
2. **Poursuite sous la pluie** : le Pingouin s'enfuit par l'autoroute. Ses hommes font sauter un camion : un mur de feu ! Appuie sur **B** : ta **Batmobile** surgit des flammes. Rattrape la voiture du Pingouin (elle file à 173 km/h !) au milieu des camions, et rentre-lui dedans 4 fois.
3. **Le canard du Pingouin** : prends le hors-bord du ponton, et suis le canard géant du Pingouin (il fonce presque aussi vite que toi, sous les ponts du canal) sur le canal, puis la rivière... jusque dans les **égouts**, où ses hommes t'attendent.
4. **Les pingouins-missiles** : au zoo, une armée de pingouins, des roquettes sur le dos, marche sur la ville ! Brouille les 3 antennes du Pingouin (**E** tout près, ou un batarang) avant qu'ils arrivent, puis assomme le **Pingouin** lui-même, qui sort de son dôme avec son parapluie (il cache une mitraillette et des roquettes !).
5. **Pile ou face** : le Bat-signal t'appelle au commissariat. **Double-Face** a caché 4 bombes dans Gotham : désamorce-les (**E** tout près) avant leur minuterie ! La police a fait évacuer la ville, et ta Batmobile qui vole (**R**) passe au-dessus de tout le monde. Quand une minuterie arrive à zéro, Double-Face lance sa pièce : face, la bombe attend encore un peu ; pile, BOUM (personne n'est blessé)... et il en cache une autre ailleurs. Puis assomme Double-Face au port : quand sa pièce tombe sur pile, il tire des deux mains, mets-toi à l'abri !
6. **Le stade** : il y a match au stade de Gotham, et les tribunes sont pleines... **Bane** fait sauter le terrain ! Les gens s'enfuient (personne n'est blessé) : assomme ses 10 mercenaires.
7. **Bane** : il t'attend au fond des égouts. Il est énorme, et très fort : quand il lève le poing, recule ! Quand il charge, saute de côté : s'il fonce dans un mur, il est sonné, et tes coups comptent double. S'il gagne, tu te réveilles dans la rue pour **la revanche**, avec toute la police de Gotham à tes côtés.
8. **La bombe de Bane** : Lucius Fox t'a préparé une surprise, à la tour Wayne : le **Bat** ! Vole au-dessus de la bombe, au stade : elle s'accroche dessous. Emporte-la loin au-dessus de la mer, saute (**E**), et plane avec ta cape jusqu'à la côte... BOUM ! Le Bat est à toi.
9. **Le braquage des clowns** : les clowns du Joker, masqués, braquent la banque de Gotham ! La police fait évacuer la ville. Assomme-les quand ils sortent avec les sacs d'argent, puis rattrape en Batmobile le **bus scolaire** où s'enfuit le Joker (il fonce, et zigzague quand tu lui colles aux roues), et rentre-lui dedans 6 fois.
10. **Le camion du Joker** : le Joker attaque dans le **bas de la ville**, le long tunnel des quais, avec son gros camion violet (« HA HA HA » sur les flancs) et un bazooka. Ta Batmobile est touchée... et le **Batpod** en sort ! (Arrive par la route du tunnel, à pied ou en voiture : pas en volant.) Rattrape le camion, et quand il est juste devant toi, **R** : le câble s'enroule autour de ses roues (reste juste derrière lui !)... et il se retourne. Puis assomme les clowns qui en sortent. Le Batpod est à toi.
11. **La parade au gaz** : Gotham fête ses 200 ans, et le Joker a sa parade : des chars tirent des **ballons géants** à sa tête, pleins de gaz qui fait rire. Crève-les (batarangs, filets, grappin, ou fonce dedans en volant) avant qu'ils arrivent au-dessus de la foule ! Trop tard, et les gens rient... puis tombent (personne n'en meurt), et le Joker en lâche un autre. Puis ses clowns sautent de son char, et il s'enfuit en hélicoptère.
12. **La cathédrale** : le grand final ! Monte au grappin en haut du clocher, à 57 m, où t'attend le **Joker** : son revolver (sa première balle sort un drapeau « BANG ! »), ses dentiers à remontoir qui explosent (un coup de poing les casse), sa fleur qui crache de l'acide et son gaz qui fait rire. Pendant le combat, un garde-fou invisible t'empêche de tomber du clocher. Quand son hélicoptère vient le chercher, et qu'il s'enfuit pendu à l'échelle : ton **grappin** (**G**), sur lui !
13. **Les devinettes du Sphinx** : le Sphinx a volé la DeLorean, et détourné le Bat-signal (un point d'interrogation !). Ses devinettes t'attendent sous de grands ? verts, dans Gotham : réponds avec **1**, **2** ou **3**, et la réponse te dit où est la suivante. Une mauvaise réponse ? Un piège : ses hommes arrivent ! Au bout, assomme le Sphinx dans son repaire, et pars avec la DeLorean.

### Metropolis (chapitre 4)

La ville de Superman : une grande ville moderne et lumineuse, au bord de la mer, en **plein jour** sous un ciel bleu (il y est toujours midi). Tu commences devant le **Daily Planet**, le journal où travaille Clark Kent.

**À voir** :

- le **Daily Planet** et son grand **globe doré** qui tourne sur le toit : un ascenseur, au fond du hall, monte jusqu'au toit (à 102 m) ;
- la **tour LexCorp**, la plus haute de la ville (228 m), en verre vert sombre, avec l'héliport de Lex Luthor sur son toit ;
- les tours de **New Troy**, le centre, dont de vieux gratte-ciel **art déco** en pierre claire, avec leur couronne de métal et leur flèche ;
- **Centennial Park**, et au milieu, la **statue géante de Superman** (de **Supergirl** si tu joues la fille) ;
- **S.T.A.R. Labs**, le laboratoire, son dôme et son grand hall, où est son magasin (voir plus bas) ;
- le port de **Hob's Bay**, et à **Suicide Slum**, le **vieux théâtre** : la DeLorean est cachée dans sa cour (et à la fin, c'est Mister Mxyzptlk qui la cache) ;
- la **rivière Hob** et le **pont de Metropolis**, un grand pont suspendu entre deux tours ;
- **Smallville**, un petit village au milieu des champs, et au bout de sa route de campagne et de son chemin de terre, la **ferme Kent** : la maison, la grange rouge, le silo et le champ de maïs ;
- la **base militaire**, au nord-est, avec ses tanks et ses avions de chasse ;
- tout au nord, les **glaces** : la neige, les sapins givrés, et la **Forteresse de Solitude**, des cristaux de glace géants (aucune route n'y va). Elle dort sous la glace jusqu'à ta 1re mission !

**En civil, puis en costume** : tu es **Clark Kent**, en costume, cravate rouge et lunettes (ou **Kara Danvers**, gilet bleu, lunettes et cheveux blonds). Ton costume, tu le trouves à ta 1re mission. Ensuite, appuie sur **H** : tu tournes si vite que tu disparais dans un tourbillon bleu et rouge, et tu deviens **Superman** (ou **Supergirl**, sa jupe rouge et ses longs cheveux blonds) ! En costume, **F** : tu t'envoles ; **F** encore : tu arrêtes de voler. Tu peux le mettre n'importe où, même en tombant d'un toit (puis **F**, et tu voles) ; **H** encore : tu repasses en civil, mais seulement les pieds par terre. En civil, pas de pouvoirs : tu ne voles pas, tu n'as pas tes yeux laser, et tomber de haut fait mal.

#### La super-force

En costume, appuie sur **G** près d'une voiture : tu la soulèves au-dessus de ta tête, même un camion ou un bus ! Celui qui la conduisait descend avant, et te la prête. Tu peux marcher et voler avec.

- **Clic gauche** : tu la lances là où tu regardes. Elle s'écrase... et peut exploser. Attention aux passants : ceux qu'elle écrase comptent comme des victimes (l'amende !).
- **G** encore : tu la reposes doucement par terre, devant toi (pas de trop haut : descends d'abord).

#### La kryptonite

Un caillou vert qui brille, venu de Krypton, la planète de Superman : c'est la seule chose qui le rend tout faible ! Tout près d'elle (à moins de 16 m), le bord de l'écran devient vert : tu ne voles plus (en l'air, tu redescends doucement), tes yeux laser ne marchent plus, les coups te font une fois et demie plus mal, et ta vie ne remonte plus. Toute seule, elle ne te fait aucun mal.

- **Casse-la** à coups de poing (même sur l'armure de Lex Luthor), ou **prends-la** (**G**, tout près), puis **clic gauche** : tu la lances au loin. Loin de toi, la police l'emporte dans une boîte en plomb ; dans l'eau, elle coule ; si tu meurs, la police l'emporte aussi. **G** encore : tu la poses à tes pieds.
- Tu la trouveras dans l'armure de Lex Luthor (5e mission), et au bout de la **lance de kryptonite**, contre Doomsday (11e mission) : celle-là ne se casse pas, tu l'emportes même en voiture, et le **clic gauche** la plante dans Doomsday, de tout près. Ses réglages sont dans `REGLAGES` : `kryptonitePortee` (jusqu'où elle t'affaiblit), `kryptoniteDegats` (combien de fois plus de dégâts), `kryptoniteVol` (à quelle vitesse tu redescends).

#### Le magasin de S.T.A.R. Labs

À Metropolis, après ta 1re mission, va voir le **professeur Hamilton** à **S.T.A.R. Labs** (★ sur la carte), sur la côte est : il t'attend derrière l'accueil du grand hall, et te fait signe de la main. Les costumes sont sur des mannequins, **Krypto** attend au fond, et les nouveaux pouvoirs et les améliorations sont près de la porte, avec leur prix au-dessus.

- **E** devant un stand : tu l'achètes, ou tu le choisis si tu l'as déjà.
- **J**, n'importe où (ou [le petit menu](#le-petit-menu), **Tab**) : tu changes de costume (en costume, tout de suite ; en civil, H le met).

| Costume | Prix | Ce qu'il change |
|---|---|---|
| **Man of Steel** | 20 000 $ | Bleu sombre, sans slip rouge, comme dans le film : tu voles 20 % plus vite |
| **Costume noir** | 40 000 $ | Tout noir, le « S » argenté : tu ne prends que 60 % des dégâts |
| **Superman électrique** | 60 000 $ | Bleu clair, des éclairs, et il brille (sans cape) : tu cours plus vite, et tes yeux laser font plus mal |
| **Armure de Krypton** | 90 000 $ | Une armure gris sombre : tu ne prends que 35 % des dégâts, et tes coups de poing envoient tout valser, mais tu voles moins vite |

Les nouveaux pouvoirs, quand tu es en costume :

| Pouvoir | Prix | Touche | Ce qu'il fait |
|---|---|---|---|
| **Souffle glacé** | 25 000 $ | **X** | Tout ce qui est devant toi gèle, dans un bloc de glace : les méchants ne bougent plus et ne tirent plus. Les voitures s'arrêtent, et un feu s'éteint |
| **Vision à rayons X** | 15 000 $ | **O** | Tu vois les gens à travers les murs : les méchants en rouge, les autres en bleu |
| **Super-vitesse** | 30 000 $ | **R** | Avec **Maj**, tu cours à 108 km/h (135 km/h en Superman électrique) ! **R** encore : tu l'arrêtes |
| **Super-cri** | 40 000 $ | **B** | Tout ce qui est devant toi vole : les méchants, les passants (sans mal) et les voitures |

Et des **améliorations**, niveau par niveau :

- **voler** plus vite ;
- des **yeux laser** plus forts ;
- plus de **vie** (de 100 à 175 points) ;
- plus de **force** (en costume) : tes coups de poing font plus mal, et envoient valser les gens et les voitures.

**Krypto, le super-chien** (50 000 $) : un chien blanc à cape rouge. Il te suit partout, à pied et en volant, et il mord les méchants (jamais les passants). **K** : il rentre à la maison, ou il revient.

Avec **Supergirl**, les costumes gardent tes longs cheveux blonds. Le jeu se souvient de tout ce que tu as acheté.

**Les missions de Superman** (avec Supergirl, ce sont les mêmes, et c'est Superman qui t'aide) :

1. **La Forteresse de Solitude** : le Daily Planet t'envoie tout au nord, où la glace brille d'une lueur verte. Tu ne voles pas encore : monte dans l'**hélicoptère** du journal, sur la place du départ (**E**). Son pilote t'emmène au-dessus de la ville (rien à piloter : regarde avec la souris !) et te dépose dans la glace. Approche-toi du **cristal vert** : la terre tremble, et la **Forteresse de Solitude** sort de la glace ! L'hologramme de ton père te dit qui tu es... et te donne ton **costume** (le jeu s'en souvient). Puis ton premier vol (**F** : tu files tout de suite à 300 km/h) : rentre à Metropolis, et pose-toi n'importe où sur le toit du Daily Planet. Le magasin de S.T.A.R. Labs ouvre.
2. **Lois tombe du toit** : vole jusqu'au toit du Daily Planet : l'hélicoptère du journal tombe en panne, et s'écrase au bord du toit... **Lois Lane** tombe dans le vide ! Rattrape-la en volant (touche-la), et pose-toi pour la déposer. L'hélicoptère penche au bord du toit, avec son pilote dedans : vole tout près, il glisse... **G** pour le soulever, **G** encore pour le reposer. Si tu rates Lois, les pompiers la rattrapent dans leur grand coussin, et ça recommence ; si tu rates l'hélicoptère, lui seul est de nouveau au bord du toit.
3. **Le bus sur le pont** : le grand pont de Metropolis s'écroule en son milieu ! Un bus plein de gens et trois voitures pendent au bord du trou, le nez dans le vide. Remonte-les sur la route, un par un (**G**, puis **G**) : chacun tient 15 secondes, et quand il glisse, tu as encore 4 secondes pour le rattraper. Un qui tombe à l'eau ? Les pompiers repêchent tout le monde, et ça recommence.
4. **Les deux missiles** : Lex Luthor parle sur tous les écrans de la ville, puis tire deux missiles du toit de sa tour, un vers chaque bout de Metropolis ! Rattrape-les en volant (touche-les), puis **clic gauche** : tu les lances vers le ciel, où ils explosent sans faire de mal. Ou détruis-les avec tes yeux laser (**9**)... mais loin des gens ! Un missile qui arrive ? Personne n'est blessé, et Luthor en tire un autre.
5. **L'armure de Luthor** : Lex Luthor t'attend sur le toit de sa tour, LexCorp, dans son armure de guerre verte et violette... avec un morceau de **kryptonite** sur la poitrine ! Tout près, tu perds tes forces : plus de vol, plus de yeux laser. Tant qu'elle brille, rien ne le touche : casse-la à coups de poing, ou arrache-la (**G**) et lance-la au loin (**clic gauche**). Alors, il s'envole : vole, et finis-le ! À la moitié de sa vie, ses drones arrivent. Un mur invisible fait le tour du toit pendant le combat : tu ne tombes pas (et tu peux toujours y revenir, de n'importe quel côté).
6. **Les robots pirates** : Brainiac, un ordinateur venu de l'espace, pirate la ville ! Des voitures roulent toutes seules, une lueur verte au-dessus d'elles, et foncent sur toi ; des robots de S.T.A.R. Labs attaquent. Trouve ses trois antennes cachées (sur un toit, sous un pont, dans le hall d'un immeuble : la flèche te guide, et la vision à rayons X, **O**, les montre à travers les murs) et casse-les : les voitures redeviennent normales.
7. **La ville en bouteille** : les machines de Brainiac descendent sur Park Ridge avec une immense cloche de verre, pour mettre le quartier dans une bouteille ! Détruis ses six porteurs avant qu'elle se referme (90 secondes) : yeux laser, ou coups de poing tout près (même en volant, contre les machines de Brainiac). Fermée ? Tu la soulèves, elle remonte, et tu recommences.
8. **Brainiac** : son vaisseau, un crâne géant, flotte au-dessus de Centennial Park. Vole dans son rayon vert, dessous : il t'aspire ! Dans la salle, sa collection de villes en bouteille... et Brainiac. Il se répare tant que ses réparateurs brillent, aux murs : casse-les d'abord. Saute de côté quand ses câbles tombent du plafond ! Vaincu, il rend les villes en bouteille, et son vaisseau tombe : sors par la trappe verte, dans le sol, et regarde-le plonger dans la baie.
9. **La machine-monde** : un immense vaisseau noir apparaît dans le ciel, et le **général Zod**, venu de Krypton comme toi, parle sur tous les écrans de la ville. Sa **machine-monde**, une grande araignée de métal, descend se poser dans la baie : son rayon de lumière change la gravité, et tout ce qui est autour s'envole, les voitures et les passants ! Entre dans le rayon (il te repousse, te ralentit et t'écrase un peu) et frappe son **cœur**, la boule de lumière sous la machine : de dehors, ni tes yeux laser ni tes poings ne passent. Détruite, elle s'effondre dans la baie, et tout redescend, tout doucement.
10. **Le duel contre Zod** : Zod t'attend dans le ciel, entre les tours de New Troy. Il vole aussi vite que toi, fonce sur toi pour te frapper (il s'arrête une demi-seconde avant : écarte-toi !), et il a les yeux laser, lui aussi (ses yeux brillent en rouge juste avant). À la moitié de sa vie, **Faora**, la plus rapide des guerrières de Krypton, vient l'aider. Zod vaincu, elle s'enfuit, et leur vaisseau s'en va.
11. **La lance de kryptonite** : une météorite tombe sur Centennial Park... et **Doomsday** en sort, un monstre gris couvert de pics d'os, énorme, qui casse tout. Tes coups ne lui font presque rien ! L'armée a posé une **lance de kryptonite** au bout du parc : prends-la (**G**). Elle t'affaiblit, toi aussi : plus de vol ! Va jusqu'à Doomsday à pied (ou en voiture : elle vient avec toi), et de tout près, **clic gauche** : tu la plantes dans son corps. S'il te bat, tu te réveilles la lance à la main, pas loin, et il est retourné dans son cratère.
12. **Dans l'espace** : Doomsday est affaibli. Fonce sur lui en volant pour l'attraper, et pousse-le tout là-haut : au-dessus des nuages, le ciel devient noir, plein d'étoiles, et la Terre est en dessous ! Finis le combat là-haut : le soleil jaune te redonne vite des forces (et si tu tombes, tu te réveilles là-haut). Puis redescends à Centennial Park : toute la ville t'acclame, devant ta statue.
13. **Mister Mxyzptlk** : la DeLorean a disparu ! Un drôle de petit bonhomme au chapeau melon violet flotte au-dessus du vieux théâtre (♣ sur la carte) : c'est **Mister Mxyzptlk**, le lutin farceur de la 5e dimension. Il a caché la DeLorean, et ne rentrera chez lui que s'il dit son nom à l'envers : « Kltpzyxm » ! Attrape les lettres de son nom à l'envers, dans l'ordre (K, L, T, P, Z, Y, X, M : touche-les, à pied ou en volant ; la prochaine brille en or). Une lettre dans le désordre s'envole plus loin... et il fait un tour de magie : les voitures deviennent des gâteaux, tout s'envole, ou tu deviens tout petit ! Toutes attrapées : POP, il rentre chez lui, et la DeLorean revient. Pars avec !

### New York (chapitre 5)

La ville de Spiderman : **Manhattan**, une longue île entre deux fleuves, ses gratte-ciel et ses rues de briques ; de l'autre côté de l'East River, le **Queens** et **Brooklyn** ; tout au sud, **Coney Island**, au bord de l'océan ; dans la baie, la **statue de la Liberté**. Le **jour et la nuit** tournent : la nuit, les fenêtres, les écrans de Times Square, les lampes des ponts et la flamme de la statue s'allument. Tu commences dans le Queens, devant la **maison de tante May**, et de l'autre côté du fleuve, tu vois la tour Oscorp.

**À voir** :

- **Times Square**, ses écrans géants (le Daily Bugle, Oscorp, Stark Industries, des pubs), son estrade, et le balcon au-dessus (on y monte par son escalier) ;
- l'**Empire State Building**, la plus haute tour : un ascenseur, au fond du hall, monte jusqu'à la terrasse (à 159 m), et sa cabine attend en haut, dans sa cage de verre ;
- la **tour Oscorp**, en verre vert sombre, son labo en bas, et la petite ruelle à côté ;
- le **Daily Bugle**, le journal, et sa grande enseigne sur le toit : J. Jonah Jameson t'achète tes photos, dans le hall ;
- la **tour des Avengers**, le grand A sur le toit, et le Quinjet garé sur sa piste : en bas, dans le hall, le magasin de Tony Stark ;
- le **Sanctuaire du Docteur Strange**, à Greenwich Village, sa fenêtre ronde, et ses **portails magiques** : entre dedans, à pied, et tu ressors à Central Park, à Coney Island, sur l'île de la statue de la Liberté ou dans le Queens (et un portail te ramène au Sanctuaire) ;
- **Central Park**, son réservoir, ses allées et sa grande pelouse ;
- la **cathédrale Saint-Patrick** et ses deux flèches (on monte au clocher, jusqu'aux cloches), la **banque** et ses colonnes, un **chantier** et sa grue, la **salle de catch** et sa cage ;
- le **pont de Brooklyn** (ses tours de pierre à doubles arches : roule à droite, il y a une pile au milieu !) et le **pont de Queensboro** (en acier), qui passe au-dessus de **Roosevelt Island**, une île longue et étroite au milieu du fleuve, où l'on peut se promener ;
- le **métro** : sous Manhattan, descends l'escalier d'une gare (Times Square, Union Square, Wall Street) jusqu'au quai ; dans le Queens, le **métro aérien** roule au-dessus de la rue, et sa voie s'arrête net au bout du viaduc ;
- le **téléphérique** de Roosevelt Island : deux grosses cabines rouges qui se croisent au-dessus de l'East River ;
- à Brooklyn, les quais, le **repaire du Vautour** et le **labo de Docteur Octopus**, et le **studio de Mysterio** : la DeLorean est cachée dans sa cour ;
- **Coney Island** : la grande roue, les montagnes russes en bois blanc, la tour rouge du Parachute Jump, la plage et sa promenade en planches ;
- la **statue de la Liberté**, sur son île, au milieu de la baie : en costume, grimpe jusqu'au flambeau !

**En civil, puis en costume** : tu es **Peter Parker**, veste bleue, t-shirt gris, cheveux en bataille et sac à dos (ou **Gwen Stacy**, gilet, jupe, collants, bottines et serre-tête noir). En civil, pas de toile, pas de murs, et tomber de haut fait mal. Au début, tu n'as ni pouvoirs ni costume : une araignée te mord à ta 1re mission, et tu couds toi-même ton costume. Ensuite, appuie sur **H** : tu sautes, tu fais un salto, une toile t'enveloppe comme un cocon... et se déchire : tu es **Spiderman** (ou **Spider-Gwen**), dans ton premier costume, **fait maison** : un sweat à capuche, un pantalon de survêtement, un masque en tissu, de grosses lunettes noires, et l'araignée dessinée au feutre ! En costume, tu as la toile, les murs et les filets (voir [Spiderman](#spiderman)). **H** encore : tu repasses en civil.

**Les missions de Spiderman** (avec Spider-Gwen, ce sont les mêmes, et les mêmes amis) :

1. **La morsure d'araignée** : sortie de classe au labo d'**Oscorp** ! Rejoins ta classe devant les vivariums des araignées : une araignée rouge et bleue descend du plafond... et te mord la main. La tête te tourne, l'écran se brouille... et tu as des pouvoirs, même en civil ! Dans la ruelle, à côté du labo, avance contre le mur de briques : tu grimpes jusqu'au toit. Puis ta **toile** (**G**, ou le **clic gauche**, la toile en main) : vise la tour d'en face, garde enfoncé, et balance-toi dans l'anneau, au-dessus de la rue. Au fond de la ruelle, trois voyous embêtent un passant : arrête-les (coups de poing, filet sur **9**). Enfin, rentre chez tante May, monte dans ta chambre, et **E** à ta table : la vieille machine à coudre, le feutre... ton **costume** est prêt (le jeu s'en souvient) ! Le magasin de la tour des Avengers ouvre.
2. **Le catch** : une affiche promet 3 000 $ à qui tient contre **Crusher Hogan**, un catcheur énorme. Mets ton costume (personne ne doit te reconnaître !) et entre dans la cage, à la salle de catch : la porte se ferme, la foule crie. Il frappe (son poing levé : ton sens d'araignée picote), il charge (esquive avec **Ctrl**, ou saute de côté : s'il fonce dans la grille, il est sonné, et tes coups comptent double), et s'il t'attrape, il te jette contre la grille ! Grimpe à la grille, et retombe-lui dessus : un plongeon ! Ta toile le colle un moment, puis il est plus lent. Battu ? Tu te réveilles devant la salle, sans rien payer, et tu recommences.
3. **Les armes de la ruelle** : sous le pont de Brooklyn, les hommes du Vautour vendent des armes extraterrestres, qui brillent en violet. Approche-toi sans te montrer, et regarde... Puis suis leur camion **de loin** (plus de 25 m, moins de 150 m : en te balançant, sur les toits ou en voiture) jusqu'au repaire du **Vautour** : trop près, ils te voient ; trop loin, tu le perds, et le camion recommence son trajet. Au repaire, emballe ses 8 trafiquants et leurs armes violettes. Et la dernière caisse ? Le Vautour arrive du ciel, sur ses grandes ailes de métal, la prend... et s'envole. Rien ne le touche, pour l'instant !
4. **L'ascenseur de l'Empire State** : ta classe visite la terrasse de l'Empire State Building, avec tes amis Ned et MJ. Au pied de la tour, BOUM ! La cabine de l'ascenseur est coincée tout en haut, avec tes amis dedans, et ses câbles lâchent un par un : tu as 90 secondes ! Grimpe dehors, le long de la cage de verre, jusqu'aux fenêtres du haut, et casse la vitre (**clic gauche**). Sur le toit de la cabine, retiens-la avec ta toile (**G**, garde enfoncé). Puis tes 4 amis sortent par la trappe, un par un : **E** pour en prendre un dans tes bras, porte-le sur la terrasse, **E** pour le poser. Trop tard ? Les freins de secours retiennent la cabine, et tu recommences au pied de la tour.
5. **Le ferry coupé en deux** : les hommes du Vautour vendent leurs armes sur le **ferry de Staten Island**, à South Ferry... et le ferry part ! Saute dessus depuis le quai, ou ta toile (**G**) : à moins de 60 m, elle te tire sur le pont. Emballe les hommes du Vautour (4, puis 2 qui sortent de la cabine). CRAC ! Une de leurs armes violettes coupe le ferry en deux, dans sa longueur : les deux moitiés s'écartent et s'enfoncent. Vise un **point jaune**, entre les deux moitiés : ta toile (**G**, ou le **clic gauche**) les relie. Il en faut au moins 6, et tiens bon 40 secondes ; trop écartées, le ferry se déchire, et tu recommences. Puis quelqu'un arrive du ciel : **Iron Man** ! Il soude le ferry au laser, et Tony Stark te parle : « Tu as été courageux, gamin. Viens me voir à la tour : j'ai un vrai costume pour toi. » Le **costume classique** est à toi (ou celui de Spider-Gwen), et tu le portes.
6. **L'avion des Avengers** : l'avion des Avengers emporte les dernières armes du Vautour. Il attend au-dessus de la tour des Avengers, puis fait un grand tour : grimpe tout en haut, et ta toile (**G**), à moins de 60 m, te tire dessus. Le **Vautour** attaque ! Sur le dos de l'avion, il pique sur toi (esquive avec **Ctrl** quand ça picote : il s'écrase, sonné, et tes coups comptent double), il t'emporte et te lâche au-dessus de l'avion, ses ailes tirent des plumes de métal ; quand il se pose à côté de toi, frappe-le ! Tombé de l'avion ? **G** vers lui, vite (90 m). À la moitié de sa vie, l'avion est touché : il s'écrase sur la plage de **Coney Island**. Sur le sable, le Vautour, les ailes cassées, est encore debout : il frappe et saute sur toi (ça picote : esquive !). Mets-le au tapis : la police l'embarque.
7. **Le festival d'Oscorp** : Oscorp fait la fête à **Times Square** : des ballons, de la musique, et des invités sur le balcon. Approche-toi... le **Bouffon vert** arrive sur son planeur, et lance une citrouille-bombe sur le balcon, qui s'écroule ! Les 6 invités pendent au bord, et lâchent l'un après l'autre : rattrape-les tous (touche-les, ou ta toile, **G**), sinon tu recommences. Puis le combat : il pique sur toi (esquive quand ça picote : il tombe, sonné) et lance ses citrouilles. Ta toile (**G**, ou le **clic gauche**) attrape une citrouille au vol... et encore une fois la lui renvoie : en plein dans le mille ! À la moitié de sa vie, il s'enfuit en riant.
8. **La poursuite du planeur** : le Bouffon vert s'enfuit entre les gratte-ciel de Midtown. Balance-toi derrière lui : ta toile (**G**), à moins de 40 m, le touche (6 fois). Trop loin, il t'attend en ricanant : tu ne le perds jamais (et s'il vole trop longtemps sans être touché, il se fatigue). Au 6e coup, ta toile l'emporte contre un mur, où il reste collé... La police arrive, mais il se libère avec une citrouille : « On se reverra, l'araignée ! »
9. **Le pont et le téléphérique** : le Bouffon vert a enlevé **MJ**, et emporté une cabine du téléphérique pleine d'enfants, en haut d'une tour du **pont de Queensboro**. Approche-toi... il lâche les deux ! MJ tombe vite : ta toile (**G**) vers elle, ou attrape-la au vol. La cabine tombe plus doucement : ta toile (**G**, garde enfoncé) la retient, et l'emmène jusqu'à la péniche, en dessous. Si l'une touche l'eau, tu recommences. Puis le combat, sur le pont : esquive quand ça picote, renvoie-lui ses citrouilles... et cette fois, il ne s'enfuit pas : au tapis, il finit emballé, et la police l'emmène.
10. **Le braquage de la banque** : BOUM ! **Docteur Octopus** sort de la banque de Wall Street avec le coffre, et grimpe sur l'immeuble d'en face, sur ses quatre bras de métal. Il frappe (son bras levé : ça picote ; esquivé, son bras se plante dans le sol, il est sonné : tes coups comptent double), il te lance des voitures, des bancs, des lampadaires, et si tu grimpes tout près de lui, ses bras t'arrachent du mur. Frappe-le quand il descend dans la rue. À la moitié de sa vie, il tient le coffre au-dessus de la foule... et le lâche ! Ta toile (**G**) le rattrape, et il descend doucement. Docteur Octopus s'enfuit par les toits.
11. **L'autoroute aux tentacules** : Docteur Octopus bloque le **pont de Brooklyn**, et jette les voitures par-dessus le garde-fou ! Elles retombent doucement vers le fleuve : ta toile (**G**, garde enfoncé) en attrape une et la ramène sur le pont. Sauve-en 4 (une seule à l'eau, et tu recommences ; tombé dans le fleuve, tu remontes tout seul sur le pont). Puis tes coups ne lui font rien : **G** tout près d'une voiture, elle tourne au bout de ta toile ; regarde-le, et lâche **G** : elle file droit sur lui. Au 4e coup, il bascule dans le fleuve.
12. **Le métro aérien** : Docteur Octopus attaque un train du métro aérien, à Queensboro Plaza. Monte sur le toit (ta toile, **G**), et bats-toi sur le train qui roule. Il arrache les freins, et s'en va : le train fonce vers le bout de la voie ! Ta toile (**G**, garde enfoncé) vers les **points jaunes**, de chaque côté : elle freine. Une deuxième, de l'autre côté (le **clic gauche**), freine bien plus. Arrêté à temps, les passagers te portent, puis redescendent dans le train, qui repart quand tu es descendu de son toit ; au bout de la voie, BOUM, et tu recommences.
13. **L'étoile sous le fleuve** : dans son labo, sur un quai de Brooklyn, **Docteur Octopus** a rallumé sa petite étoile, au-dessus de son réacteur. Entre, et bats-toi contre lui jusqu'au bout : l'étoile attire le métal du labo (des poutres, des plaques, des lampadaires), qui vole vers elle ; ça picote ? **Ctrl** ! Au tapis, il comprend enfin : « Arrête-la ! ». Casse les 4 bras qui la tiennent (3 coups chacun, de poing ou de toile, **G**), puis ta toile sur l'étoile (**G**, garde enfoncé) : elle te suit, au-dessus de ta tête, même à travers les murs. Emmène-la jusqu'au fleuve (le point jaune), où elle s'éteint dans un grand nuage de vapeur.
14. **Le costume noir** : la nuit tombe... une météorite s'écrase dans la grande clairière de **Central Park** ! Approche-toi du cratère : une chose noire te saute dessus. C'est le **costume noir** : tes coups sont deux fois plus forts, ta toile va plus loin, tu cours plus vite. Des voyous, dans le parc : emballe-les... « Encore ! Plus fort ! ». Mais il ne veut plus partir (**H** ne fait rien, et le costume que tu choisis au magasin attendra la fin de la mission), et tout s'assombrit ! Le bruit lui fait mal : monte au clocher de **Saint-Patrick** (le point jaune te montre sa porte, au pied d'une des deux tours ; la nuit, les cloches brillent un peu), et fais sonner les cloches 5 fois (de poing, tout près, ou ta toile). Il se décolle... et tombe sur quelqu'un, en bas : **Eddie Brock**.
15. **Venom attaque** : le lendemain matin, un monstre noir au chantier du gratte-ciel : **Venom** saute du haut de la tour ! Tes coups ne lui font presque rien, et ton sens d'araignée ne le sent pas venir : quand il se dresse pour frapper, **Ctrl** ! Le bruit et le feu l'affaiblissent : attire-le près d'un marteau-piqueur ou de la sirène (flèches jaunes), ou d'une bouteille de gaz (flèches orange, et recule : elle saute !), et frappe-la, ou ta toile. Il hurle et se tord : frappe-le, vite ! À la fin, il s'enfuit.
16. **Les cocons de Venom** : Venom a enfermé 6 personnes dans des cocons noirs, en haut de 6 tours de Midtown (les points jaunes de la carte). 3 coups chacun : la personne descend toute seule jusqu'à la rue, au bout d'un fil, de gradin en gradin. Venom revient de temps en temps : ne te bats pas, il repartira. Tous libérés, il vient te dire quelque chose... sur **Carnage**.
17. **Carnage** : un monstre rouge sème la panique à **Times Square** ! C'est **Carnage**... mais **Venom** saute d'un toit, et se bat avec toi. Carnage est très rapide, ses bras sont des lames : quand il les lève, **Ctrl** ! Il saute aussi sur les murs, puis te tombe dessus (là, ton sens d'araignée picote : **Ctrl**). Comme Venom, le bruit et le feu l'affaiblissent : les sirènes (flèches jaunes) et les bouteilles de gaz (flèches orange). Quand il hurle, frappe-le : Venom aussi ! À la fin, Venom l'emporte d'un grand bond.
18. **Le sort du Docteur Strange** : va demander un sort au **Docteur Strange**, au Sanctuaire (☼), pour que tout le monde oublie qui est Spiderman... Le sort rate, le ciel se fissure, et trois méchants reviennent ensemble : le **Vautour**, **Docteur Octopus** et **Venom**, un peu moins forts. Trois portails s'ouvrent : des **Spiderman d'autres mondes** viennent t'aider ! **Miles Morales** colle les ailes du Vautour, **Spider-Man 2099** sonne Docteur Octopus, et la guitare de **Spider-Punk** fait mal à Venom. Chaque méchant battu est aspiré par un portail. Et là-haut, le **Bouffon vert** file vers la statue de la Liberté...
19. **La statue de la Liberté** : un échafaudage est monté sur la statue. Vas-y, par le portail du Sanctuaire ou à la nage. Le **Bouffon vert**, plus fort que jamais, avec ses citrouilles, et tes trois amis d'autres mondes avec toi ! Esquive ses piqués (**Ctrl**), relance-lui ses citrouilles (**G**), frappe-le quand il cale (tes amis aussi collent son planeur). À la fin, son planeur explose : rattrape-le avec ta toile (**G**) ! La police arrive, un feu d'artifice éclate, et tes amis rentrent chez eux par des portails.
20. **Mysterio et la DeLorean** : la DeLorean a disparu ! **Mysterio** l'a cachée dans son studio (♠ sur la carte). En arrivant : ses illusions. Un brouillard vert, la ville qui ondule, des fausses DeLorean (touche-en une : pouf, un faux Spiderman en sort !) et des faux Spiderman. Mets ton costume : 6 drones cachés font les illusions, et ton sens d'araignée les sent (il picote plus fort quand tu regardes vers l'un d'eux). Tout près, il apparaît : casse-le (coup de poing ou **G**). Loin du studio, les illusions s'effacent ; elles reviennent quand tu reviens. Les 6 cassés, la vraie DeLorean revient, et Mysterio aussi : emballe-le ! Puis monte dans la DeLorean, et tiens 88 miles à l'heure pendant 3 secondes.

#### Le magasin de la tour des Avengers

Va voir **Tony Stark** dans le hall de la **tour des Avengers** (**A** sur la carte) : il t'attend derrière l'accueil. Les costumes sont sur des mannequins, les gadgets de toile et les améliorations flottent près de la porte, et la **Spider-Mobile** tourne au fond, avec leur prix au-dessus. Il ouvre après ta 1re mission.

- **E** devant un stand : tu l'achètes, ou tu le choisis si tu l'as déjà.
- **J**, n'importe où (ou [le petit menu](#le-petit-menu), **Tab**) : tu changes de costume (en costume, tout de suite ; en civil, **H** le met).

| Costume | Prix | Ce qu'il change |
|---|---|---|
| **Costume classique** (Spider-Gwen) | offert | Le vrai costume rouge et bleu (blanc pour Spider-Gwen) : Tony Stark te l'offre à la fin de la mission du ferry (la 5e), et tu le portes tout de suite. Tu ne prends que 80 % des dégâts |
| **Iron Spider** | 90 000 $ | Rouge et or, en métal : tu ne prends que 45 % des dégâts, tu grimpes plus vite, et quatre pattes de métal sortent de ton dos et frappent toutes seules les méchants tout près ! |
| **Spider-Man 2099** | 45 000 $ | Bleu nuit, une araignée rouge : tu cours plus vite, et tes coups de poing font plus mal |
| **Costume noir** | 35 000 $ | Tout noir, une grande araignée blanche : tes coups de poing font plus mal, et ta toile va plus loin |
| **Spider-Punk** | 25 000 $ | Une veste en jean, une crête et une guitare : au corps à corps, ta guitare fait un grand coup de son qui envoie valser les méchants autour de toi |
| **Miles Morales** | 65 000 $ | Noir et rouge, avec ses deux pouvoirs : **X**, la décharge de venin (les méchants autour de toi sont paralysés) ; **O**, le camouflage (6 secondes, ils ne te voient plus). Les deux à pied |

Les gadgets de toile, quand tu es en costume :

| Gadget | Prix | Touche | Ce qu'il fait |
|---|---|---|---|
| **Toiles d'impact** | 20 000 $ | **9** | Une boule de toile : le méchant touché est collé au mur juste derrière lui |
| **Toile-bombe** | 30 000 $ | **9** | Elle éclate et emballe tout le monde autour (les passants, sans mal), et les voitures s'arrêtent |
| **Ailes de toile** | 25 000 $ | **Maj** | En l'air, garde **Maj** enfoncé : tu planes, comme Batman avec sa cape |
| **Drone araignée** | 50 000 $ | **K** | Un petit drone rouge qui vole avec toi, et pique d'une décharge les méchants tout près (jamais les passants). **K** : il rentre, ou il revient |

Et des **améliorations**, niveau par niveau : plus de **vie** (de 100 à 175 points) ; une **toile** qui va plus loin, et tu te balances plus vite ; plus de **force** (en costume) ; et ton **sens d'araignée**, qui picote plus tôt, et tu esquives plus loin.

**La Spider-Mobile** (35 000 $) : le buggy rouge et bleu de Spiderman, sans toit, une araignée sur le capot. En costume, **B** la fait venir à côté de toi. Dedans, **R** : une toile part du capot vers un immeuble devant toi, et elle bondit en avant (après, attends 4 secondes ; pas en l'air : seulement sur ses roues). La nuit, son gros projecteur dessine l'araignée rouge sur les murs, ou dans le ciel !

#### Le sens d'araignée

En costume, juste avant qu'un méchant te tire dessus, te frappe ou te morde, qu'une roquette ou une voiture fonce sur toi, ou qu'une voiture en feu va sauter, des **traits rouges** ondulent autour de ta tête, avec un petit bourdonnement : ton sens d'araignée picote ! Vite, **Ctrl** : tu esquives d'un bond, en faisant la roue, et ça te rate (avec **Q** ou **D**, tu bondis de ce côté). Ensuite, ton sens reprend son souffle une seconde : il ne picote plus, et tu ne peux pas esquiver de nouveau. Le reste du temps, **Ctrl** ou **C** t'accroupissent, comme d'habitude. Sur un téléphone, le bouton **Esquive** n'apparaît que pendant le picotement.

Sauf contre **Venom** : ton sens d'araignée ne le sent pas, il ne picote jamais ! Regarde-le : quand il se dresse pour frapper, la gueule ouverte, tout près, **Ctrl** esquive quand même (et le bouton **Esquive** apparaît).

#### Les photos du Daily Bugle

Peter Parker est photographe ! **I** : tu poses ton appareil photo (en costume, ta toile le colle sur le mur que tu regardes ; sinon, sur un mur, un lampadaire ou par terre). Il se tourne vers toi, et prend tout seul des photos de Spiderman **en pleine action** : des coups, des méchants emballés, une esquive, en te balançant au bout de ta toile... Plus il y a d'action, plus tu es au milieu et près de lui (à 40 m au plus), plus la photo vaut cher (de 50 à 500 $, et plus contre un boss). Il en garde 5 au plus ; **I** tout près : tu le reprends.

Vends-les à **J. Jonah Jameson**, au **Daily Bugle** (**B** sur la carte) : **E** devant lui. Il déteste Spiderman (« SPIDERMAN, UNE MENACE ! »), mais il paie, et ta meilleure photo fait la une du journal !

#### Spiderman ne tue jamais

Comme Batman, Spiderman ne tue personne : les méchants que tu bats finissent **emballés dans ta toile**, la tête dehors. Près d'un lampadaire, ils y sont pendus par les pieds ; près d'un mur, collés dessus ; sinon, couchés par terre. La police vient les chercher. Les voyous des appels de la police aussi : tu as quand même ta prime. Mais un passant que tu assommes compte comme une victime !

### Un héros sans reproche

- Dans les chapitres de super-héros, la police est de ton côté (jamais d'étoiles), et les conducteurs te prêtent leur voiture (même quand Superman la soulève).
- Mais attention aux passants : dès la 3e victime, tu paies une **amende** de 200 $, puis 400, 800... jusqu'à 100 000.
- Une voiture qui a un accident toute seule, ce n'est pas ta faute : les passants qu'elle renverse, ou qu'elle tue en explosant, ne comptent pas (seulement si tu l'as conduite, touchée ou poussée).
- Ton argent peut devenir négatif, mais jamais plus bas que -10 millions de dollars.
- Au bout de 2 minutes sans victime, on en oublie une.

### Les appels de la police

- De temps en temps, quand tu n'es pas en plein combat, la police t'appelle : « ALERTE ! Des voyous braquent la supérette ! ».
- Un **point rouge** sur la mini-carte (et une colonne rouge) montre le magasin, une supérette ou une station-service.
- Les 3 voyous t'attendent devant, au pistolet : mets-les tous à terre, et la police te donne une **prime** de 5 000 $ !
- Tu as 2 min 30 pour arriver, sinon ils s'enfuient avec la caisse (une fois sur place, tu as tout ton temps).
- C'est la façon de regagner de l'argent entre les missions, autant de fois que tu veux… mais attention aux passants autour !
- À Malibu, la police n'appelle qu'une fois que tu as ta première armure.
- À Gotham, le **Bat-signal** s'allume dans les nuages à chaque appel, et les voyous ne meurent pas : ils sont assommés, et la police vient les embarquer.
- À New York, pareil : les voyous finissent emballés dans ta toile, et la police vient les embarquer. La police n'appelle qu'une fois que tu as ton costume.

## Les codes de triche

Appuie sur **Entrée**, tape le code, puis **Entrée**. Retape un code pour l'annuler. Dans le menu, le bouton **🎮 Codes de triche** les montre tous. Sur un [téléphone](#sur-un-téléphone-ou-une-tablette), touche le code dans cette liste (le petit menu l'ouvre aussi) : il s'allume en jaune ; retouche-le pour l'éteindre.

**Pour rire** : `SLIP`, `CHAUSSURE`, `SOUTIF`, `JAMBEDEBOIS`, `BARCA`, `BEBE`, `GOKU`, `Z6PO` (ou `C3PO`)… à toi de voir ce qu'ils font !

**Les super-héros** :

| Code | Ce qu'il fait |
|---|---|
| `SUPERMAN` | Tu deviens [Superman](#superman) : tu voles (**F**), les yeux laser et la chute qui écrase |
| `BATMAN` | Tu deviens [Batman](#batman) : la Batmobile, le grappin, la cape, les batarangs et les filets |
| `SPIDERMAN` | Tu deviens [Spiderman](#spiderman) : grimper aux murs, la toile et les filets (à New York, c'est la touche H, et ton costume fait maison) |
| `IRONMAN` | L'armure d'[Iron Man](#iron-man) arrive en volant et se referme sur toi |
| `DIEU` (ou `GOD`, `GOTT`, et `IDDQD` comme dans *Doom*) | Tu es invincible, habillé en Zeus (barbe blanche, pagne en paille et santiags). Il montre son biceps comme un culturiste, puis il a dans la main gauche le **sceptre de foudre** : touche 9, puis garde le clic gauche enfoncé, la foudre tombe là où tu vises, et tout ce qui est à moins de 4 m saute. Tu as aussi les deux super-pouvoirs de Superman (appuie encore sur 9 pour les yeux laser), jusqu'à ce que tu le retapes |
| `INVISIBLE` (ou `UNSICHTBAR`) | Tu deviens presque transparent, comme du verre : personne ne te voit plus, ni la police, ni les ennemis, ni les chiens. Ils ne te tirent plus dessus, et tes étoiles s'en vont toutes seules |

**Pour tester** :

| Code | Ce qu'il fait |
|---|---|
| `IDKFA` (ou `ARMES`, `WAFFEN`, `WEAPONS`) | Toutes les armes et plein de munitions, comme dans *Doom* |
| `RICHE` | 100 000 $ |
| `MILLIARDAIRE` | Un milliard de dollars |
| `MISSION` suivi d'un numéro | Saute directement à cette mission du chapitre où tu es (`MISSION8` : le musée ; `MISSION11` : le camp militaire, qui repart de zéro), avec une voiture blindée à côté s'il en faut une, et ce que les missions d'avant t'auraient donné (l'armure de Tony Stark ; le costume, la Batmobile, le Bat et le Batpod de Batman ; le costume de Superman et le magasin de S.T.A.R. Labs ; le costume de Spiderman et le magasin de la tour des Avengers) ; ce qu'elles ne t'ont pas encore donné, il te le reprend |
| `CHAPITRE` suivi d'un numéro | Va dans ce chapitre (`CHAPITRE2` : Iron Man, à Malibu) |

### La touche 9

Avec les codes, la touche **9** donne les armes des super-héros. Appuie encore pour passer de l'une à l'autre.

| Arme | Avec le code |
|---|---|
| Les yeux laser | `SUPERMAN` ou `DIEU` |
| Le sceptre de foudre | `DIEU` |
| Le grappin et les batarangs | `BATMAN` |
| La toile d'araignée | `SPIDERMAN` |
| Le filet et le filet électrique | `BATMAN` ou `SPIDERMAN` |

## Modifier le jeu

Tout est dans `index.html`, avec des zones faciles à changer en haut du fichier. Recharge la page (**F5**) pour voir tes changements. Le fonctionnement complet du jeu est décrit dans [DESIGN.md](DESIGN.md).

### Sans toucher au code

Pour les tableaux `REGLAGES`, `ARMES`, `ARMES_ROBOT`, `VOITURES`, `ENNEMIS`, `CAMP`, `ARMURE` et `IRONMAN`, pas besoin d'ouvrir le code : dans le menu, le bouton **⚙ Réglages** montre tous leurs nombres.

- Le jeu en tient compte tout de suite (pour la carte, les ombres ou les ennemis déjà là, appuie sur F5).
- Les cases changées sont en jaune, et le navigateur s'en souvient. **Tout remettre** revient aux nombres du code.
- Si tu changes le même nombre dans le code, c'est le code qui gagne.
- La qualité du menu (Basse, Moyenne, Haute) change d'un coup quelques-unes de ces cases (`anticrenelage`, `ombres`, `ombreSoleil`, `etagesOmbre`, `ombresPersonnages`, `detailsVoitures`, `distanceVue`, `lumieresNuit`, `finesse`, `finesseMin`, `texturesFines`, `effetsImage`) ; si tu en changes une à la main, la qualité devient « personnalisée », et c'est ta case qui compte. Haute, ce sont les nombres du code.

### Dans le code

Les tableaux, dans l'ordre où ils sont dans le fichier, de haut en bas :

| Tableau | Ce que tu y changes |
|---|---|
| [`HEROS` et `CHEVEUX`](#heros-et-cheveux) | Les héros du menu et leurs couleurs de cheveux |
| [`CHAPITRES`](#chapitres) | Les chapitres : ville, héros, tenue, logo, pluie, brouillard... |
| [`FOULES` et `QUALITES`](#foules-et-qualites) | Le nombre de piétons et de voitures, la barre des pouvoirs et les qualités du menu |
| [`TRADUCTIONS` et `LANGUES`](#traductions-et-langues) | Les phrases du jeu dans les autres langues |
| [`REGLAGES`](#reglages) | Les nombres de tout le jeu |
| [`MENU_JEU`](#menu_jeu) | Le petit menu du jeu (touche Tab) |
| [`BOUTONS_TACTILES`](#boutons_tactiles) | Les boutons d'un téléphone ou d'une tablette |
| [`ARMES`, `TRESORS` et `ARMES_ROBOT`](#armes-tresors-et-armes_robot) | Les armes et les objets à voler |
| [`VOITURES`](#voitures-1) | Les voitures, bateaux, avions, skis... |
| [`ENNEMIS`, `CAMP` et `ARMURE`](#ennemis-camp-et-armure) | Les ennemis, le camp militaire et son armure |
| [`CARTE`](#carte) | Le pays, case par case (et la montagne, le ski, le bus) |
| [`GANGS`](#gangs) | Les gangs |
| [`VILLES`](#villes) | La ville des autres chapitres (Malibu, Gotham) |
| [`MISSIONS`](#missions) | Les missions |
| [`CASCADES`](#cascades) | Les pistes de cascades |
| [`TENUES_GLISSE`](#tenues_glisse) | Les tenues de ski |
| [Les armures d'Iron Man](#les-armures-diron-man) | Les couleurs, les armures du magasin, les améliorations |
| [Le magasin de Batman](#le-magasin-de-batman) | Les costumes, les Batmobiles, les gadgets et les améliorations de Lucius Fox |
| [Le magasin de Spiderman](#le-magasin-de-spiderman) | Les costumes, les gadgets de toile, les améliorations et la Spider-Mobile de la tour des Avengers |
| [`TRICHES`](#triches) | Les codes de triche |

#### `HEROS` et `CHEVEUX`

Tout en haut : le nom et la carrure de chaque héros du menu (épaules, taille, bras, cou, cuisses, poitrine), la couleur de la jupe et des talons, et les couleurs de cheveux. Change les nombres, ajoute ta couleur (`'Violets': '#8a3ad8'`), ou invente un héros.

#### `CHAPITRES`

Juste après `HEROS` et `CHEVEUX`. Pour chaque chapitre :

- sa ville, le nom de ton héros (et de ton héroïne), son nom de super-héros, et son code de triche (allumé tout le chapitre ; avec une tenue civile, seulement en costume) ;
- sa tenue de tous les jours (`civil`, `civilFille` : la veste, la chemise, la cravate, le pantalon ou la jupe, les chaussures, les cheveux, les lunettes, la barbiche ; à New York, le t-shirt sous la veste ouverte, les collants, les bottines, le sac à dos, le serre-tête, les cheveux en bataille) ;
- son logo, et son heure (`heure: 1` : toujours la nuit) ; la clarté de sa nuit (`clairDeLune` : à New York, 0.6, deux fois plus claire qu'ailleurs ; 1 : une nuit bien claire) ;
- sa météo : `pluie` (1 : une bonne pluie, 2 : un déluge, 0.3 : quelques gouttes) et `brouillard` (au-delà de tant de mètres, tout disparaît : 300, c'est épais ; 1000, c'est léger). Si le jeu rame, mets moins de pluie, ou plus de brouillard (le jeu ne dessine pas ce qu'on ne voit plus) ;
- la cachette de la DeLorean (une lettre de la carte) ;
- `sansReproche` : pas de police, mais l'amende ;
- `neTuePas` : le héros ne tue jamais (à Gotham et à New York) : ceux qu'il bat sont assommés, et la police vient les embarquer ;
- ses bulles d'aide, et la liste des touches du menu (`touches` : `['H', 'ton armure arrive en volant']`, une ligne chacune ; pense à leur traduction dans `TRADUCTIONS`).

Les nombres de l'amende et du voyage sont dans [`REGLAGES`](#reglages).

#### `FOULES` et `QUALITES`

Le nombre de piétons et de voitures de chaque choix du menu. Change les nombres, ou invente un choix : `'Personne': { pietons: 0, voitures: 0 }`.

Juste après, `BARRE_POUVOIRS` : la [barre des pouvoirs](#la-barre-des-pouvoirs) au tout premier lancement (`true` : elle est là ; `false` : cachée). Ensuite, le navigateur se souvient de ce qu'on a choisi dans le menu. Ce qu'elle montre, ce sont les boutons des héros de [`BOUTONS_TACTILES`](#boutons_tactiles).

Juste après, `QUALITES` : les nombres de `REGLAGES` que donne chaque qualité du menu (Basse, Moyenne, Haute). Change-les, ou invente un niveau : `'Très basse': { ombres: false, distanceVue: 300 }` (ce qu'un niveau ne dit pas ne change pas). Haute, ce sont les nombres de `REGLAGES` : si tu en changes un dans `REGLAGES`, change-le aussi dans Haute. Juste en dessous, `QUALITE_TACTILE` : la qualité que prend le jeu la première fois sur un téléphone ou une tablette (`'Basse'`).

#### `TRADUCTIONS` et `LANGUES`

Avant `REGLAGES` : chaque phrase du jeu en allemand, en anglais et en züritüütsch. Si tu inventes une mission ou un code, ajoute la traduction de ses textes, sinon ils restent en français. Tu peux aussi ajouter une langue dans `LANGUES`.

#### `REGLAGES`

Les nombres de tout le jeu :

- **Le jeu** : la vitesse de tout le jeu (`vitesseJeu` : 0.87, un peu plus lent que la normale pour avoir le temps de viser ; mets 1 pour la vitesse normale, ou 0.5 pour jouer au ralenti), et la vitesse des roquettes.
- **B.J.** : vitesses à pied et à la nage, vie, hauteur des chutes qui font mal et leurs dégâts (et ceux d'une chute en sautant d'une voiture, à quelle vitesse on roule alors par terre et combien de temps on reste couché, et ceux des piétons renversés), durée et force de la boisson énergisante, touches et durée de la danse, la touche du [petit menu](#menu_jeu) (`toucheMenu: 'Tab'`) et les secondes avant qu'il se ferme tout seul (`dureeMenu: 8`).
- **La ville** : temps avant qu'un objet volé revienne, nombre de policiers, combien d'immeubles on visite, combien de dos d'âne et leur hauteur, la hauteur des ponts bombés (`hauteurPont`), prix du blindage et du masque à gaz, durée de la perceuse et des mitrailleuses.
- **Les voitures** : gravité des voitures (mets 1.6 pour sauter comme sur la Lune), dégâts des voitures, impacts de balles (combien il en reste sur les murs et par terre, et sur chaque voiture, et leur taille), accidents (à partir de quelle vitesse, force des tonneaux, temps avant qu'une voiture en feu explose, à partir de quand une voiture abîmée prend feu, hauteur des bornes).
- **La montagne et le ski** : hauteur des montagnes, pente des routes qui partent d'une ville ou d'un croisement (`penteRoute` : 0.35, pas plus de 35 m de montée pour 100 m), vitesse des remontées (en ligne et dans les gares), ce que la neige freine à ski, jusqu'où descend la neige, hauteur du saut à ski (et ce qu'on gagne en sautant sur une bosse), vitesse des vrilles et des saltos, force du dérapage, vitesse de montée en skis de rando (et de descente avec les peaux), ce que la neige amortit des chutes, la chance que tes skis restent plantés à côté de toi quand tu tombes, nombre d'autres skieurs.
- **Les super-héros** : ce qu'écrase la chute de Superman (à combien de mètres à la ronde, les dégâts, et de quelle hauteur on passe à travers un toit), vitesse de vol de Superman, vitesse du grappin de Batman, vitesse de sa cape (et de combien elle descend), vitesse de Spiderman sur un mur et au bout de sa toile, vitesse de la voiture qu'il lance, son sens d'araignée et son esquive (`sensAraignee` : combien de secondes avant une attaque il la sent venir ; `esquive`, `dureeEsquive`, `attenteEsquive`), ses photos (`photosMax`, `photoPortee`, `photoPrix`), vitesse des batarangs.
- **Le jour et la nuit** : la durée du jour, du coucher du soleil, de la nuit et du lever du soleil (`dureeJour`, `dureeCrepuscule`, `dureeNuit`, `dureeLever`, en secondes : mets `dureeNuit: 30` pour une nuit toute courte), la lumière de la lune (`clairDeLune` ; New York a la sienne, dans [`CHAPITRES`](#chapitres)), combien de lampadaires éclairent vraiment la nuit (`lumieresNuit`), combien de piétons et de voitures il reste la nuit, combien de gangs en plus.
- **Les chapitres de super-héros** : l'amende des héros et la plus grosse dette (`amende`, `amendeVictimes`, `amendeMax`, `pardon`, `detteMax`), combien de secondes un passant assommé reste couché à Gotham et à New York (`reveilAssomme`), ce que les batarangs explosifs font à Batman lui-même (`explosifsBatman`, et `explosifsPres` : à moins de combien de mètres de sa main leur explosion ne lui fait rien), les appels de la police (`appelAttente` : le temps entre deux appels, `appelVoyous`, `appelDuree`, et la `prime`), la durée du voyage en DeLorean (`dureeVoyage`), et à New York, les secondes pour sauver tes amis dans l'ascenseur de l'Empire State (`minuterieEmpire` : 90), le ferry coupé en deux (`ferryTemps` : 40 secondes à le retenir, `ferryToiles` : au moins 6 toiles, `ferryDerive` : de combien ses moitiés s'écartent sans toile, `ferryEcart` : à combien de mètres il se déchire), la vitesse de l'avion des Avengers (`vitesseAvion`), des invités qui tombent du balcon de Times Square (`chuteInvites`) et du Bouffon vert pendant la poursuite (`vitesseBouffon`), à combien de mètres ta toile le touche (`toucheBouffon`), à quelle vitesse tombent MJ, la cabine du téléphérique, le coffre de la banque et les voitures du pont de Brooklyn (`chuteMJ`, `chuteCabine`, `chuteCoffre`, `chuteVoitures`), combien de voitures sauver et lui renvoyer (`voituresASauver`, `coupsVoitures`), et le train fou du métro aérien (`elanTrainFou` : sa vitesse quand il part, `accelerationTrainFou`, `vitesseTrainFou` : sa vitesse la plus grande, `freinToile` et `freinDeuxToiles` : combien une toile, puis deux, le freinent), le labo de Docteur Octopus (`aimantEtoile` : toutes les combien de secondes l'étoile attire un morceau de métal, `degatsFerraille` : ce qu'il te fait), le costume noir (`noirCostume` : en combien de secondes tout s'assombrit), Venom (`venomFaible` : combien de secondes le bruit et le feu l'affaiblissent, `rechargeBruit` : le temps avant de refaire marcher un marteau-piqueur ou la sirène, `retourVenom` et `attaqueVenom` : aux cocons, toutes les combien de secondes il revient, et combien de temps il attaque), Venom ton allié contre Carnage (`coupsVenom` : ce que fait son coup), les méchants revenus ensemble (`forceReunis`, `degatsReunis` : leur vie et leurs dégâts), tes amis d'autres mondes (`aideAmis` : toutes les combien de secondes ils t'aident), le Bouffon vert à la statue de la Liberté (`bouffonFinal` : combien de fois sa vie, `chuteBouffon` : à quelle vitesse il tombe), et les drones de Mysterio (`dronesMysterio` : combien, `aideDrone` : au bout de combien de secondes le plus proche scintille).
- **Sur un téléphone ou une tablette** : `sensibiliteTactile` (de combien le doigt qui glisse fait tourner la vue : 0.005), `rayonJoystick` (60 points : le joystick est à fond quand le pouce s'est éloigné d'autant), `zoneMorteJoystick` (0.15 : en dessous, il ne fait rien), `zoneMorteAxe` (0.25 : poussé presque tout droit, il va tout droit), `joystickLent` (0.35 : à peine poussé, B.J. marche quand même à 35 % de sa vitesse), `seuilCourse` (0.9 : au-delà, il court), `tailleBoutons` (56 points ; `tailleHeros`, 0.8 : ceux des héros sont un peu plus petits ; voir [`BOUTONS_TACTILES`](#boutons_tactiles)).
- **Jusqu'où on voit** : `distanceRelief`, les montagnes et la mer (10 km) ; `distanceVue`, les bâtiments et les arbres (900 m).
- **Les ombres des gens** : `ombresPersonnages` : les passants plus près que ça de la caméra (30 m) ont une vraie ombre, les autres une tache sombre sous les pieds (0 = une tache pour tous).
- **Les voitures garées** : `sommeilVoitures` : les voitures garées à plus de 60 m de toi, qui ne bougent plus, « dorment » : le jeu ne les recalcule plus à chaque image, et elles se réveillent dès que tu t'approches ou qu'on les touche (0 = aucune ne dort).
- **Les voitures au loin** : `detailsVoitures` : les voitures à plus de 60 m de la caméra sont dessinées d'un seul bloc (de loin, on ne voit pas la différence, et c'est deux fois moins de travail pour la carte graphique ; leur ombre l'est toujours ; 0 = toujours toutes leurs pièces).
- **Les gens** : `personnagesEnBloc` : chaque passant, policier ou ennemi (sauf toi) est dessiné d'un seul bloc, toutes ses pièces collées ensemble, qui suivent ses vraies pièces comme une marionnette : on ne voit pas la différence, et la carte graphique a bien moins de travail avec la foule (`false` : pièce par pièce, comme avant).
- **Ce qui est caché** : `cacheDerriere` : ce qui est tout entier caché derrière un immeuble ou une maison (une voiture dans la rue d'à côté, les passants derrière, l'intérieur d'un bâtiment de l'autre côté du pâté) n'est pas dessiné : on ne le verrait pas, et la carte graphique a moins de travail (son ombre, elle, est toujours dessinée ; `false` : tout est dessiné, même caché, comme avant).
- **L'intérieur des bâtiments** : `distanceInterieurs` : le dessin de l'intérieur des bâtiments (les planchers, les marches, les meubles), qu'on ne voit qu'à moins de 100 m, n'est fabriqué que quand la caméra est à moins de 150 m, et il est défait 100 m plus loin : ça garde beaucoup de mémoire libre (100000 = tous, et jamais défaits, comme avant).
- **Les bords, les ombres du soleil et les textures** : `anticrenelage` : les bords des objets bien lisses (`false` : un peu en escalier, mais bien moins de travail pour la carte graphique). `ombreSoleil` : la finesse des ombres du soleil (2048 points de côté pour chaque carte des ombres ; 1024 : un peu plus floues, 4 fois moins de points). `etagesOmbre` : les étages des ombres, en mètres (`[30, 100, 500]` : trois cartes, de 60, 200 et 1 000 m de côté, un peu devant toi : des ombres très nettes près de toi, et l'ombre des immeubles et des arbres jusqu'à 750 m ; `[90]` : une seule carte de 180 m autour de toi, comme avant, c'est ce que fait la qualité Moyenne ; au plus 4 étages, chacun redessine ce qu'il couvre ; dans le brouillard de Gotham, le jeu ne fait pas le dernier : on ne le verrait pas ; puis F5). `texturesFines` : les textures (les murs, les sols, les enseignes, les visages) peintes 2 fois plus fin, 512 points de côté pour la plupart (`false` : un peu floues de tout près, mais 4 fois moins de mémoire dans la carte graphique ; c'est ce que fait la qualité Basse ; puis F5).
- **L'ombre des coins** : `ombreCoins` : de 0 à 1 (0.75) : le pied des murs, le sol tout contre eux, le dessous des auvents sont un peu plus sombres, comme en vrai ; elle est calculée une fois en construisant le pays et ne coûte presque rien quand tu joues, même en qualité Basse (0 = pas d'ombre des coins ; 1 = très marquée ; puis F5).
- **Les villes de loin** : `silhouetteVille` : de loin, plus loin que `distanceVue`, les villes restent visibles : chaque immeuble, tour ou maison devient une boîte toute simple, de la couleur de sa façade, avec des fenêtres peintes, allumées la nuit ; presque rien à faire pour la carte graphique, même en qualité Basse (`false` = plus de villes au loin, seulement le relief ; puis F5). Dans le brouillard d'un chapitre (`brouillard`, à Gotham), le jeu ne les fabrique pas : on ne les verrait pas (pour les voir, enlève le brouillard : `brouillard: 0`).
- **Les effets d'image** : `effetsImage` : en qualité Haute, deux effets sur toute l'image, après le dessin : le halo des lumières (`halo`, 1 : ce qui est très clair déborde doucement autour, surtout la nuit ; 0 = pas de halo, 2 = deux fois plus fort) et l'ombre des coins à l'écran (`ombreEcran`, 1 : là où deux choses se touchent presque, l'image fonce un peu ; 0 = rien, 2 = deux fois plus marquée) ; `halo` et `ombreEcran` comptent tout de suite, `effetsImage` attend F5 (`false` : l'image sans effets, comme en Moyenne et en Basse ; si le jeu rame, mets `false`). Plus de réglages pour eux (le seuil du halo le jour et la nuit, son étalement, le rayon de l'ombre) : `HALO` et `OMBRE_ECRAN`, dans le code, juste avant la boucle principale.

**Si le jeu rame**, choisis d'abord la qualité Moyenne ou Basse dans le menu ; ou mets toi-même `distanceVue: 500`, `ombresPersonnages: 15`, `ombres: false`, `anticrenelage: false`, `distanceRelief: 0` ou `lumieresNuit: 0`, et regarde l'effet avec le compteur de performances (touche P, ou `compteur: true` pour qu'il soit allumé dès le départ). `imagesParSeconde` : le jeu ne dessine pas plus d'images par seconde (60 ; 0 = autant que l'écran ; 30 pour que l'ordinateur chauffe moins ; pas moins de 20 : en dessous, le jeu ralentirait, alors il garde 20). `finesse` : combien de points le jeu dessine pour chaque point de ton écran (1,5 ; jamais plus que ton écran n'en a : 1 sur un écran ordinaire ; 0.75 = un peu flou, mais presque deux fois moins de travail pour la carte graphique) ; avec `finesseAuto: true`, le jeu la baisse tout seul quand la carte graphique n'arrive pas à suivre, mais jamais sous `finesseMin` (0.75), et la remonte quand tout va bien (`finesseAuto: false` : toujours `finesse`).

#### `MENU_JEU`

Juste après `REGLAGES` : les lignes du [petit menu](#le-petit-menu) (touche **Tab**). Chaque ligne a son `nom` (ce qui est écrit), sa `touche` (la place de la touche sur le clavier, comme `touchesDanse` : `'KeyV'` pour V, `'Enter'` pour Entrée) : la choisir, c'est comme appuyer sur cette touche. `chapitres: [3, 4]` : seulement dans ces chapitres (sans : dans tous) ; `reste: true` : le menu reste ouvert après. 9 lignes au plus par chapitre (une par chiffre). Pour y mettre la grande carte, ajoute :

```js
{ nom: 'La carte du pays', touche: 'KeyM' },
```

Pense à la traduction de son `nom` dans `TRADUCTIONS`. La touche du menu et le temps avant qu'il se ferme tout seul sont dans [`REGLAGES`](#reglages) (`toucheMenu`, `dureeMenu`).

#### `BOUTONS_TACTILES`

Juste après `MENU_JEU` : les boutons d'un [téléphone ou d'une tablette](#sur-un-téléphone-ou-une-tablette) (sur un ordinateur, ils ne s'affichent pas, mais ceux des héros s'écrivent dans la [barre des pouvoirs](#la-barre-des-pouvoirs) : un bouton de héros de plus, c'est aussi un pouvoir de plus dans la barre). Une ligne par bouton :

- `nom` : ce qui est écrit dessus, le nom de la touche qu'il remplace (`'Espace'`, `'E'`) ; `touche` : cette touche, écrite comme `touchesDanse` (`'KeyE'` pour E, `'Space'` pour Espace, `'ShiftLeft'` pour Maj), ou `'ClicGauche'`, `'ClicDroit'`, `'Pause'`. Tant que le doigt est dessus, la touche est enfoncée ;
- `signe` : ce qui est dessiné au-dessus du nom (un caractère, `'»'`, ou un dessin du jeu : `'.tir'`, `'.viseur'`, `'.monte'`, `'.descend'`, `'.pause'`, `'.lignes'`) ;
- `zone` : `'droite'` (en bas à droite), `'haut'` (en haut à gauche) ou `'milieu'` (en bas au milieu, côte à côte), ou `'clavier'` (jamais un bouton : seulement dans la barre des pouvoirs d'un ordinateur, comme **E**, la main droite d'Iron Man) ; `place` : où il est, en tailles de bouton depuis le coin (`[0, 0]` : dans le coin) ; `gros: 1.5` : une fois et demie plus gros ;
- `surCarte: true` : il reste sur la grande carte ; `si` : il n'apparaît que quand cette fonction dit oui ; `dit` : pour un bouton de héros, le mot écrit en petit sous la lettre ; `allume` : il est jaune quand cette fonction dit oui ; `fait` : ce qu'il fait, pour la liste du menu de pause (juste après, `COMMANDES_TACTILES` : les autres lignes de cette liste).

Un bouton qui n'apparaît que par moments, en bas au milieu avec ceux des héros : une `zone: 'milieu'`, un `dit` et un `si`. Par exemple, le grappin de Batman, seulement quand il l'a et qu'il est à pied :

```js
{ nom: 'G', dit: 'Grappin', touche: 'KeyG', zone: 'milieu', si: () => pouvoir('grappin') && libreAPied() },
```

Pour écrire un `si`, des petites questions sont prêtes (le commentaire au-dessus du tableau les explique) : `libreAPied()` (à pied, pas en voiture), `enCostumeHeros()` (en costume, à Gotham ou à Metropolis), `achete('gel')` (acheté au magasin du chapitre), `ironmanLibre()` (dans l'armure d'Iron Man), `pouvoir('toile')`… Une touche qui fait autre chose selon le héros a une ligne par cas. Pense à la traduction de son `nom`, de son `dit` et de son `fait` dans `TRADUCTIONS`. Le joystick, la sensibilité du doigt et la taille des boutons (`tailleBoutons`, et `tailleHeros` pour ceux des héros) sont dans [`REGLAGES`](#reglages).

#### `ARMES`, `TRESORS` et `ARMES_ROBOT`

- **`ARMES`** : dégâts, cadence de tir, prix, munitions de chaque arme, rayon d'explosion du bazooka, zoom de la lunette du fusil de sniper, les yeux laser et le sceptre de foudre (`eclair` est le rayon de ce que la foudre grille).
- À la fin, les armes de Batman et de Spiderman : le grappin, les trois batarangs, le filet, le filet électrique et la toile d'araignée. `portee` : jusqu'où s'accrochent le grappin et la toile ; `porteeVoiture` : jusqu'où la toile attrape une voiture ; `rayon` : jusqu'où ça touche ; `duree` : combien de secondes ça brûle, ça paralyse ou ça emprisonne ; `electrique` : ce que le filet électrique enlève par seconde. Puis les toiles d'impact (`impact`) et la toile-bombe (`bombe`) de Spiderman, à New York (son `rayon` : jusqu'où elle emballe tout le monde).
- **`TRESORS`** : les objets à voler dans les immeubles, leur prix et leur forme.
- **`ARMES_ROBOT`** : la mitrailleuse et les roquettes du heavy robot.

#### `VOITURES`

Vitesse, accélération, virage, couleurs et bruit de moteur de chaque type de voiture, de bateau, d'avion ou d'hélicoptère, et la chance de la croiser. Il y a aussi les skis, le snowboard, la luge et les skis de rando (qui n'ont pas de moteur), la Batmobile et la Formule 1 de Tony Stark.

- La Batmobile a aussi sa vitesse en l'air (`vitesseVol`) : donne-la à une autre voiture, et elle volera avec R... mais sans ailes ! Et `descente`, la vitesse à laquelle elle descend pour se poser (25 = 90 km/h ; mets 6 pour un atterrissage tout doux, 60 pour tomber comme une pierre : elle freine toujours avant le sol).
- Pour l'avion : la vitesse pour décoller, et celles de ses figures (`tonneau` et `looping`). Pour l'hélicoptère : la vitesse à laquelle il monte.
- Les autres Batmobiles (celles du magasin de Lucius Fox) ont chacune leur pouvoir, sur la touche R : `grappin: true` (le virage au grappin), `turbo` (sa `vitesse`, sa `duree`, sa `recharge`), `saut` (à quelle vitesse elle saute vers le haut). Et `roquettes` (combien elle en encaisse), `belier: true` (elle pousse les voitures sans s'arrêter).
- À Gotham, les véhicules du Pingouin : sa voiture (une vieille limousine violet sombre), son canard géant à moteur (un bateau) et les camions de la poursuite ; et ceux du Joker : son bus scolaire, son gros camion violet et son hélicoptère.
- À Metropolis, l'hélicoptère blanc du Daily Planet et le bus bleu de la ville. Ils ont tous `chance: 0` : on ne les croise que dans leurs missions.
- Le **Batpod** : `stable: true` (il ne part jamais en accident) et son `cable` (`portee` : jusqu'où il attrape la voiture devant lui ; `tenir` : combien de secondes il faut rester derrière le camion du Joker ; `recharge` : les secondes avant de pouvoir recommencer).
- Le **Bat** : `vitesseVol` (sa vitesse en l'air : 80 = 288 km/h), `descente`, `roquettes` (celles qu'il encaisse) et `vitesse` (au sol, tout doucement).
- La **Spider-Mobile** : sa toile du capot, sur la touche R (`toileCapot` : `portee`, jusqu'où elle s'accroche à un immeuble ; `elan`, de combien elle bondit ; `max`, jusqu'à combien de fois sa vitesse ; `recharge`).
- Tu peux en inventer : une « Ferrari » avec le modèle `porsche`, par exemple.

#### `ENNEMIS`, `CAMP` et `ARMURE`

**`ENNEMIS`** : la vie, l'arme, les dégâts, la précision, jusqu'où ils te voient, le temps entre deux tirs et la vitesse de chaque ennemi :

- policiers, policiers d'élite, soldats nazis, Kommandant, Hitler, vigiles, membres de gang, chiens de garde, militaires du camp et leur commandante Irene Engel ;
- à Malibu : les combattants des Dix Anneaux et leur chef Raza (au bazooka : `arme: 6` ; `explosions` : la part des dégâts des explosions qu'il prend ; `recule` : il recule quand tu t'approches à moins de tant de mètres), Iron Monger, Whiplash et ses fouets (`portee` : leur longueur), les drones de Hammer, les hélicoptères du Mandarin, les soldats Extremis et Aldrich Killian (`guerison` : ce qu'ils guérissent par seconde ; `boss: true` : sa barre de vie en haut de l'écran), les passagers d'Air Force One, Hulk (`degatsVoiture` : quand il te lance une voiture ; `degatsSaut` : quand il retombe à côté de toi), les sentinelles d'Ultron et Ultron (`degatsGrandRayon`) ;
- à Gotham : les hommes du Pingouin, et le Pingouin lui-même (`degatsRoquette` : les roquettes de son parapluie ; `recule` : il garde ses distances) ; les hommes de Double-Face, et Double-Face (`piece` : les secondes entre deux lancers de sa pièce ; `rafale` : les secondes où il tire des deux mains, quand elle tombe sur pile ; `hesite` : celles où il hésite, sur face ; `renforts` : ses hommes qui arrivent à la moitié de sa vie) ; les mercenaires de Bane, et Bane (`elan` : les secondes où il lève le poing avant de frapper ; `charge`, `degatsCharge`, `vitesseCharge` : sa charge ; `sonne` : les secondes où il est sonné ; `sonneDegats` : tes coups comptent tant de fois ; `pris` : les secondes où un filet le tient ; `taille` : sa taille) ; les clowns du Joker, et le Joker (`dentier` : les secondes entre deux dentiers à remontoir, `degatsDentier`, `rayonDentier` ; `degatsFleur` : sa fleur à l'acide ; `degatsGaz` : son gaz qui fait rire, par seconde ; `degatsRoquette` : son bazooka ; `helico` : à cette part de sa vie, son hélicoptère vient le chercher) ; les hommes du Sphinx, et le Sphinx (`degats` : sa canne électrique ; `souffle` : les secondes où il reste planté là après un coup de canne, le moment de le frapper ; `bombe` : les secondes entre deux points d'interrogation qui explosent, `degatsBombe` ; `renforts`) ;
- à Metropolis : Lois Lane (on ne peut pas la blesser), et les missiles de Lex Luthor (leur `vie` : un seul rayon de tes yeux laser suffit) ;
- à New York : Crusher Hogan, le Vautour, le Bouffon vert (`degatsCitrouille` : ses citrouilles-bombes), Docteur Octopus (`degatsLance` : ce qu'il te lance ; `degatsArrache` : quand ses bras t'arrachent du mur ; `pris` : les secondes où ta toile le colle), Venom (`resiste` : ce qui reste de tes coups, sauf quand le bruit ou le feu l'affaiblit ; `degatsToile` : sa toile qui te tire vers lui ; `sens: false` : ton sens d'araignée ne le sent pas), Carnage (comme Venom, et `saut` : toutes les combien de secondes il saute sur un mur), Mysterio et ses faux Spiderman (`illusion`) ;
- les voyous des appels de la police ;
- la vitre, les dégâts et la vitesse du heavy robot.

Donne un bazooka aux policiers (`arme: 6`), ou 5 000 points de vie à Hitler !

**`CAMP`**, juste après : combien de militaires il faut éliminer (150), combien ils sont à la fois (de 8 à 15), combien sont postés en hauteur (5 au plus), le temps entre deux renforts, et combien peuvent te toucher en même temps (2 à pied, 6 dans l'armure).

**`ARMURE`** : ses points (1 000), sa vitesse, et ses trois armes : la mitrailleuse, les lance-flammes (dégâts par seconde, portée, largeur du jet) et les fusées (leur nombre, le temps de recharge, les dégâts, le rayon de l'explosion, la vitesse, la portée). Mets 50 fusées, ou une armure de 5 000 points !

#### `CARTE`

Tout le pays vu du ciel, le nord en haut. Chaque signe est une case de 74 m. Toutes les lignes doivent avoir la même longueur.

Les **lettres** sont des pâtés de maisons : les rues sont ajoutées toutes seules autour.

| Lettre | Pâté de maisons |
|---|---|
| `T` | Tours en verre |
| `I` | Immeubles |
| `Z` | Gratte-ciel avec ascenseur |
| `M` | Maisons |
| `P` | Parc |
| `.` | Place |
| `A` | Armurerie |
| `H` | Hôpital |
| `C` | Commissariat |
| `S` | Supérette |
| `E` | Station-service |
| `G` | Garage LS Customs |
| `K` | Banque |
| `L` | Maison de Franklin |
| `O` | Villa de Michael |
| `R` | Caravane de Trevor |
| `v` | Ta villa : tu dors dans sa chambre, à l'étage. Mets-en en ville, sur une colline ou au bord de la mer |
| `J` | Bar Yellow Jack |
| `F` | Ferme |
| `D` | Docks du port |
| `N` | Hangar d'avions |
| `B` | Bunker nazi (soldats + Kommandant) |
| `W` | Château Wolfenstein (soldats + Hitler) |
| `U` | Musée d'art (à braquer) |
| `V` | Bijouterie Vangelico (à braquer) |
| `Q` | Banque Pacific Standard (à braquer) |
| `%` | Camp militaire : il lui faut 4 cases en carré, 2 de large et 2 de haut (les militaires, la commandante, l'armure devant la porte nord) |
| `?` | Bunker secret (la DeLorean ; sa porte s'ouvre avec le bouton rouge du camp) |
| `Y` | Station de ski : un télésiège monte au sommet le plus proche (voir `SOMMETS`, `REMONTEES`, `PISTES_SKI` et `NAVETTE`) |
| `X` | Départ du joueur |
| `a` `b` `d`… | Lieux de mission |

Les **autres signes** sont le terrain :

| Signe | Terrain |
|---|---|
| `~` | Eau (mer, lac, rivière) |
| `_` | Plage |
| `,` | Herbe |
| `;` | Champs |
| `:` | Désert |
| `*` | Forêt |
| `1` à `9` | Collines et montagnes : plus le chiffre est grand, plus c'est haut |
| `=` | Route |
| `#` | Pont (une route sur l'eau) |
| `+` | Pont en ville (bombé : les bateaux passent dessous) |
| `&` | Ponton avec deux bateaux |
| `!` | Piste d'aéroport |
| `^` | Piste avec un avion à piloter |
| `@` | Hélistation avec un hélicoptère à piloter |

Une route (`=`) doit toucher le coin d'un pâté pour se brancher sur les rues d'une ville. Près de la ville, elle reste à la hauteur des rues ; puis, en partant de la ville (ou d'un croisement), elle ne monte pas plus raide que `penteRoute` : si la colline d'à côté est bien plus haute, la route s'y enfonce.

Juste après la carte :

- **`SOMMETS`** : les très hautes montagnes enneigées. Pour chacune : son nom, sa case (colonne et ligne), sa hauteur en mètres et son rayon en cases. Elle s'ajoute au terrain de la carte, et la neige couvre tout son haut. Mets de la terre dessous (pas de `~`), et un `Y` à son pied pour y faire monter un télésiège. Invente la tienne : un Everest de 3 000 m ?
- **`REMONTEES`** : les autres télésièges et la télécabine. Pour chacune : son nom, la case de la gare du bas (`de`) et celle de la gare du haut (`vers`), et `cabines: true` pour une télécabine.
- **`PISTES_SKI`** : les pistes de ski. Pour chacune : son nom, sa couleur (`'bleue'`, `'rouge'`, `'noire'` ou `'jaune'`), les cases par où elle passe, du haut vers le bas, et si tu veux ses `kickers`, ses champs de `bosses` et ses `vagues` (à tant de mètres du départ), ou `boardercross: true`. Fais-la partir du haut d'une remontée et arriver au bas d'une autre : les skieurs enchaînent.
- **`NAVETTE`** : les arrêts du bus « SKI SHUTTLE ». Pour chacun : son nom, son pâté (colonne et ligne), où est le bus dans le pâté, vers où il regarde, et `abri: true` pour un abribus. Le bus emmène à l'arrêt suivant de la liste : ajoute un arrêt à Paleto Bay !

#### `GANGS`

Le nom, la couleur, le pâté (colonne et ligne de la carte), le nombre de membres et l'arme de chaque gang. Invente le tien !

#### `VILLES`

Après les gangs : la ville des autres chapitres. Malibu y a :

- sa propre `CARTE`, avec en plus ces lettres :

  | Lettre | Lieu |
  |---|---|
  | `<` | La villa de Tony Stark |
  | `\|` | La tour Stark |
  | `$` | L'usine Stark Industries |
  | `(` | La Stark Expo |
  | `>` | Le repaire du Mandarin |
  | `)` | La grotte des Dix Anneaux |
  | `-` | Une jetée sur la mer, avec la grande roue au bout côté terre |

- ses `NOMS_LIEUX` ;
- `PANNEAUX` : les grandes lettres blanches sur la colline (change `'HOLLYWOOD'` et écris ton nom sur la colline !) ;
- `GALERIE` : la galerie de la grotte des Dix Anneaux, qui s'enfonce dans la colline. Dessine ta galerie : ce sont les coins de son chemin, en mètres (`chemin`), sa largeur, sa hauteur, et la vie de ses deux portes à casser.

Gotham y a :

- sa propre `CARTE`, avec en plus ces signes :

  | Signe | Lieu |
  |---|---|
  | `{` | Le manoir Wayne |
  | `/` | La tour Wayne |
  | `£` | La banque de Gotham |
  | `é` | La cathédrale |
  | `[` | L'asile d'Arkham |
  | `]` | Ace Chemicals |
  | `}` | Le zoo de Gotham |
  | `°` | Le stade |
  | `§` | Le repaire du Sphinx (la DeLorean) |

- ses `NOMS_LIEUX` ;
- `GOTHIQUE` : le vieux quartier gothique, autour d'une case (`col`, `ligne`), sur `rayon` cases. Mets un plus grand rayon, et toute la ville devient gothique !
- `BATSIGNAL: true` : le Bat-signal, sur le toit du commissariat (`C`) ;
- `MONORAIL` : le monorail. `points` : les carrefours par où passe sa voie (colonne, ligne) ; `gares` : où il s'arrête (un nom, colonne, ligne) ; sa `hauteur`, ses `wagons`, sa `vitesse` (en m/s) et combien de secondes il attend à chaque gare (`arret`). Ajoute une gare, ou fais-le aller jusqu'au port !
- `VISITABLES` : la part des immeubles où l'on entre (à Gotham, 1 sur 10 : il y a tellement d'immeubles que le jeu prendrait trop de mémoire) ;
- `BATCAVE` : la Batcave, sous le vieux puits du manoir Wayne. Ses `morceaux` (des rectangles, en mètres autour du puits, et la hauteur de leur sol : le lac est à -4), son `plafond`, la `corniche` où l'on monte au grappin, l'`ile` du Batordinateur, la vitrine du `costume`, le vieil `ascenseur` et les `lampes`. Agrandis-la, ou ajoute une île !
- `EGOUT` : l'égout, sous la colline de Bristol : sa `bouche` sur la rivière (colonne, ligne), sa `longueur`, sa `largeur`, celle de son `canal`, sa `hauteur`, la `salle` du bout (longueur, largeur) et le mur du `quai`.
- `TUNNEL` : le bas de la ville, le tunnel de l'autoroute le long des quais : sa `route` (la colonne de l'autoroute), de la ligne `de` à la ligne `a`, sa `largeur` et sa `hauteur`. Allonge-le jusqu'au port !

New York y a :

- sa propre `CARTE`, avec en plus ces signes :

  | Signe | Lieu |
  |---|---|
  | `ť` | Times Square |
  | `É` | L'Empire State Building |
  | `ô` | La tour Oscorp (et sa ruelle) |
  | `ð` | Le Daily Bugle |
  | `æ` | La tour des Avengers |
  | `š` | Le Sanctuaire du Docteur Strange |
  | `ã` | La maison de tante May |
  | `ľ` | Le lycée Midtown |
  | `ŗ` | La salle de catch |
  | `ƀ` | La banque |
  | `þ` | La cathédrale Saint-Patrick |
  | `ħ` | Le chantier |
  | `ŵ` | Le repaire du Vautour |
  | `ǫ` | Le labo de Docteur Octopus |
  | `ɱ` | Le studio de Mysterio (la DeLorean) |
  | `Ł` | La statue de la Liberté, sur son île |
  | `ƒ` | South Ferry, la gare du ferry |
  | `ĉ` | Coney Island, la fête foraine |
  | `ṁ` | Une gare du métro souterrain |
  | `ŧ` | Une gare du téléphérique |

- ses `NOMS_LIEUX` ;
- `PARC_CENTRAL` : Central Park. Ses `cases` (le rectangle de ses coins), ses `arbres` par case, sa `clairiere` (la grande pelouse, sans arbres) et ses `allees` (des listes de points : dessine tes allées !) ;
- `GRATTE_CIEL` : les tours sont tant de fois plus hautes (1.4). Mets 3, et Manhattan touche les nuages !
- `ARTDECO` : la part des vieux gratte-ciel art déco (comme à Metropolis) ;
- `PONT_SUSPENDU` : le pont de Brooklyn (comme à Metropolis), avec `pierre` : ses grandes tours de pierre à doubles arches ;
- `PONT_ACIER` : le pont de Queensboro, en acier : ses `piles` (colonne, ligne), la `hauteur` de ses poutres au-dessus des piles, et leur `ecart` ;
- `METRO` : les lignes de métro. Le métro aérien, comme le monorail de Gotham (`points`, `gares`, `hauteur`, `wagons`, `vitesse`, `arret`), avec `bout` : de combien sa voie dépasse la dernière gare avant de s'arrêter net ; le métro souterrain (`sous: true`) passe sous les gares `ṁ` de la carte (toutes dans la même colonne), à `profondeur` mètres sous la rue : ajoute une gare `ṁ` dans la colonne, et elle a son escalier et son quai !
- `TELEPHERIQUE` : les deux cabines entre les deux gares `ŧ` : la `hauteur` du quai, leur `vitesse` et leur `arret` ;
- `PORTAILS` : les portails du Docteur Strange : un nom, colonne, ligne, et vers où l'on en ressort (0 = le sud, 90 = l'est...). Ajoute un portail : il en apparaît un de plus dans le Sanctuaire !
- `VOITURES_MAISONS` : la part des pâtés de maisons qui ont une voiture garée (moins de voitures, moins de travail pour la carte graphique) ; et, comme à Metropolis, `VISITABLES`, `ARBRES_PARC`, `ARBRES_VILLE`, `LAMPADAIRES`, `OMBRE_LAMPADAIRES`.

#### `MISSIONS`

Invente tes missions avec ces étapes :

| Étape | Ce qu'il faut faire |
|---|---|
| `aller` | Aller à un lieu (avec `sansPolice` si tu veux) |
| `voiture` | Amener une voiture à un lieu (avec `rapide`, `blindee` ou `sansPolice` si tu veux) |
| `eliminer` | Éliminer des ennemis (voir plus bas) |
| `etoiles` | Faire monter la police à tant d'étoiles |
| `semer` | Semer la police |
| `arme` | Acheter une arme |
| `blindage` | Faire blinder sa voiture |
| `voler` | Voler le butin d'un braquage |
| `bouton` | Appuyer sur le bouton rouge du camp militaire |
| `conduire` | Être au volant d'une voiture (`voiture: 'DeLorean'`) |
| `voyager` | Partir dans un autre chapitre avec la DeLorean |

Et pour Iron Man :

| Étape | Ce qu'il faut faire |
|---|---|
| `embuscade` | Aller au rendez-vous, où les Dix Anneaux t'attendent : tu te réveilles dans leur grotte |
| `armure` | Monter dans la Mark I |
| `casser` | Casser une porte de la grotte (`'cellule'` ou `'grotte'`) |
| `porter` | Mettre une de ses armures |
| `anneaux` | Passer en volant dans des anneaux |
| `givre` | Monter si haut que l'armure gèle |
| `sauver` | Porter les gens d'une tour en feu |
| `reacteur` | Un compte à rebours |
| `course` | Passer en voiture dans des portes, aux carrefours de la ville |
| `emmener` | Emmener quelqu'un loin avant que tout explose |
| `repecher` | Sortir quelqu'un de l'eau |
| `parler` | Aller écouter quelqu'un |
| `chute` | Rattraper des gens qui tombent d'un avion, puis les poser |

Et pour Batman :

| Étape | Ce qu'il faut faire |
|---|---|
| `puits` | S'approcher du vieux puits du manoir Wayne... et tomber dedans, jusqu'à la Batcave |
| `costume` | Prendre son premier costume, dans la vitrine de la Batcave (E) |
| `batmobile` | Un mur de feu ; appeler la Batmobile (B), qui arrive à travers, et monter dedans (`vers` : d'où elle arrive) |
| `poursuite` | Rentrer dans la voiture du Pingouin (`coups` fois) ; elle roule par les cases de `chemin`, avec des `camions` devant, à `vite` m/s (`virage` : sa vitesse dans les virages serrés ; `fuite` : après un coup, elle file plus vite, `1.3` = 30 % de plus ; `zigzag` : elle zigzague quand tu lui colles aux roues, `1` = normal) |
| `suivre` | Suivre son canard sans le perdre (`chemin` : des cases, ou un endroit comme `'egout'`) ; il file à `vite` m/s tant que tu es à moins de `pres` m, puis ralentit, et t'attend à `attend` m (`virage` : sa vitesse dans les virages ; `egout` : dans l'égout) |
| `brouiller` | Brouiller ses `antennes` (des cases), gardées par des hommes, avant que ses `pingouins` arrivent (`secondes`) |
| `bombes` | Désamorcer les `bombes` de Double-Face (des cases), chacune avant sa minuterie (`secondes`) ; quand une minuterie arrive à zéro, sa pièce : face, `encore` secondes de plus ; pile, BOUM, et une autre bombe est cachée dans une de ses `cachettes` (pour `nouvelle` secondes) |
| `stade` | Aller au stade, où il y a match : Bane fait sauter le terrain |
| `bat` | Monter dans le Bat, qui arrive du ciel au lieu (la tour Wayne) |
| `bombe` | Emporter la bombe de Bane sous le Bat, à plus de `loin` mètres de la terre (le point jaune : `large`), avant la fin des `secondes`, puis sauter (E) |
| `parade` | Crever les `ballons` géants du Joker, tirés par des chars qui descendent la rue (du carrefour `de` au carrefour `a`, à `vitesse` m/s), avant qu'ils arrivent au-dessus de la foule |
| `devinettes` | Répondre aux devinettes du Sphinx (le tableau **`DEVINETTES`**, plus bas) ; une mauvaise réponse : `pieges` hommes du Sphinx arrivent |

Pour `poursuite`, `qui: 'joker'` : c'est le Joker qui s'enfuit (le bus, le camion), et à la fin, il disparaît dans un nuage de fumée ; `camions` et `feux` : combien de camions roulent devant lui, combien de feux brûlent au bord de la route ; `batpod: true` : quand tu arrives, le Joker tire sur ta voiture, et le Batpod en sort ; `cable: true` : il faut le renverser avec le câble du Batpod (R) ; `bazooka` : les secondes entre deux roquettes du Joker.

Et pour Superman :

| Étape | Ce qu'il faut faire |
|---|---|
| `passager` | Monter (E) dans le véhicule qui attend sur une place (`pose: 'X'` : celle du départ) : son pilote t'emmène tout seul jusqu'à un endroit (`vers`), en `secondes` secondes |
| `cristal` | S'approcher à pied du cristal vert, dans la glace : la Forteresse de Solitude pousse, et l'hologramme de ton père te donne ton costume |
| `lois` | Rattraper Lois Lane, qui tombe du toit du Daily Planet, puis l'hélicoptère qui glisse du toit, et le reposer |
| `pont` | Le grand pont s'écroule : remonter sur la route, un par un, les `vehicules` qui pendent au bord du trou (chacun tient `secondes` secondes) |
| `missiles` | Arrêter les missiles de Lex Luthor, un vers chacune des `cibles` (des cases), à `vitesse` m/s : les rattraper et les lancer vers le ciel, ou les détruire au laser |
| `antennes` | Casser les `antennes` de Brainiac (chacune : `case` ou `lieu`, et `ou` : `'toit'`, `'pont'` ou `'dedans'`) ; jamais plus de `voitures` voitures piratées à la fois, et `robots` robots gardent chaque antenne |
| `cloche` | Détruire les `porteurs` de la cloche de verre de Brainiac, au-dessus d'un quartier (`case`, `rayon` en mètres), avant qu'elle se referme (`secondes`) ; `drones` drones t'attaquent |
| `vaisseau` | Entrer dans le vaisseau de Brainiac (au-dessus de la `case`, à `hauteur` mètres) : voler dans son rayon vert |
| `naufrage` | Sortir du vaisseau par la trappe verte, et le regarder tomber dans la mer |
| `machine` | Détruire le cœur de la machine-monde du général Zod, posée dans la baie (`case`) : son rayon soulève tout à `rayon` mètres ; dedans (`largeur` mètres), il te repousse (`poussee`) et t'écrase un peu (`degats`) |
| `doomsday` | Une météorite tombe au milieu de la `case` : Doomsday en sort ; essayer de le frapper |
| `lance` | Prendre la lance de kryptonite (posée au milieu de la `case`) et la planter dans Doomsday (clic gauche, tout près) |
| `pousser` | Attraper Doomsday en volant, et le pousser jusqu'à `hauteur` mètres : l'espace |
| `acclamer` | Se poser devant un lieu, où la foule t'acclame |
| `mxyzptlk` | Attraper les lettres du nom de Mister Mxyzptlk à l'envers, dans l'ordre, autour d'un lieu (voir **`MXYZPTLK`**, plus bas) |

Et pour Spiderman :

| Étape | Ce qu'il faut faire |
|---|---|
| `morsure` | Rejoindre sa classe devant les vivariums du labo d'Oscorp : une araignée descend du plafond et te mord ; tu as les pouvoirs de Spiderman, en civil, jusqu'à la fin de la mission |
| `couture` | Rentrer chez tante May, monter dans sa chambre, et **E** à sa table : il coud son costume |
| `catch` | Mettre son costume, entrer dans la cage de la salle de catch, et mettre Crusher Hogan au tapis (battu : tu te réveilles devant la salle) |
| `vente` | S'approcher (à 60 m) de la vente d'armes, sous le pont de Brooklyn, et regarder |
| `filature` | Suivre le camion de loin jusqu'au repaire du Vautour : il roule par les cases de `chemin`, puis les points de `fin`, à `vite` m/s ; plus près que `pres` mètres ou plus loin que `loin` mètres trop longtemps, il recommence |
| `vautour` | Regarder le Vautour arriver du ciel, prendre la dernière caisse et s'envoler |
| `empire` | Aller au pied de l'Empire State : BOUM, la minuterie de l'ascenseur part (`minuterieEmpire`, dans `REGLAGES`) |
| `vitre` | Grimper jusqu'aux fenêtres de la gaine, et casser la vitre (clic gauche) |
| `cabine` | Retenir la cabine avec sa toile (**G** gardé enfoncé) |
| `amis` | Porter ses 4 amis, un par un, de la trappe de la cabine jusqu'à la terrasse (**E**, puis **E**) |
| `ferry` | Monter sur le ferry de Staten Island, qui part de South Ferry quand tu approches : saute dessus, ou ta toile (**G**, à 60 m au plus) |
| `bateau` | Emballer les hommes du Vautour, sur le ferry (4, puis 2 qui sortent de la cabine) |
| `retenir` | Le ferry est coupé en deux : relier ses moitiés avec ta toile, d'un point jaune à l'autre (au moins `ferryToiles` toiles), et tenir `ferryTemps` secondes ; trop écartées (`ferryEcart` mètres), on recommence (dans `REGLAGES`) |
| `soudure` | Regarder Iron Man souder le ferry, et écouter Tony Stark |
| `cargo` | Monter sur l'avion des Avengers (ta toile, à 60 m au plus) : il attend au-dessus de la tour des Avengers, puis fait un grand tour (`vitesseAvion`) |
| `vautourAvion` | Se battre contre le Vautour sur le dos de l'avion, jusqu'à la moitié de sa vie : l'avion s'écrase sur la plage de Coney Island |
| `plage` | Mettre le Vautour au tapis, sur la plage de Coney Island |
| `festival` | Aller à la fête d'Oscorp, à Times Square : le Bouffon vert arrive, et le balcon s'écroule |
| `balcon` | Rattraper les 6 invités qui tombent du balcon (les toucher, ou ta toile) ; un seul arrive en bas, et on recommence |
| `bouffon` | Se battre contre le Bouffon vert, jusqu'à la moitié de sa vie : il s'enfuit |
| `planeur` | Poursuivre le Bouffon vert, qui vole par les carrefours de `chemin` ([colonne, ligne]), et le toucher `coups` fois avec ta toile (à moins de `toucheBouffon` mètres) |
| `telepherique` | Le Bouffon vert lâche MJ et la cabine du téléphérique, du haut du pont de Queensboro : rattraper MJ (ta toile, ou la toucher), et emmener la cabine jusqu'à la péniche (**G** gardé enfoncé) ; elles tombent à `chuteMJ` et `chuteCabine` m/s ; une à l'eau, et on recommence |
| `bouffonPont` | Mettre le Bouffon vert au tapis, sur le pont de Queensboro : il finit emballé, et la police l'emmène |
| `banque` | Aller à la banque de Wall Street : Docteur Octopus en sort avec le coffre |
| `octopusBanque` | Se battre contre Docteur Octopus, sur sa façade et dans la rue, jusqu'à la moitié de sa vie |
| `coffre` | Rattraper avec ta toile le coffre qu'il lâche au-dessus de la foule (il tombe à `chuteCoffre` m/s) ; trop tard, et on recommence |
| `sauverVoitures` | Rattraper les voitures qu'il jette du pont de Brooklyn, et les ramener sur le pont (**G** gardé enfoncé) : `voituresASauver` ; elles tombent à `chuteVoitures` m/s ; une à l'eau, et on recommence |
| `renvoyer` | Lui renvoyer ses voitures (**G** tout près d'une, le regarder, lâcher **G**) : `coupsVoitures` coups, et il tombe dans le fleuve |
| `metro` | Monter sur le toit du métro aérien, à Queensboro Plaza |
| `octopusTrain` | Se battre contre Docteur Octopus sur le toit du train : à 45 % de sa vie, il arrache les freins |
| `freins` | Arrêter le train fou avec ta toile (**G**, et le **clic gauche** pour une deuxième) ; il bondit à `elanTrainFou` m/s, accélère de `accelerationTrainFou` jusqu'à `vitesseTrainFou`, une toile freine de `freinToile`, deux de `freinDeuxToiles` ; au bout de la voie, on recommence |
| `labo` | Entrer dans le labo de Docteur Octopus, sur un quai de Brooklyn |
| `octopusLabo` | Mettre Docteur Octopus au tapis, dans son labo ; l'étoile attire le métal du labo, qui vole vers elle (un morceau toutes les `aimantEtoile` secondes ; il fait `degatsFerraille`) |
| `brasEtoile` | Casser les 4 bras qui tiennent l'étoile : `coups` coups chacun, de poing tout près ou de toile |
| `noyerEtoile` | Tirer l'étoile au bout de ta toile (**G** gardé enfoncé) jusqu'au fleuve |
| `meteorite` | La nuit tombe : aller voir la météorite tomber dans la clairière de Central Park, et s'approcher du cratère (la chose noire te saute dessus : le costume noir) |
| `cloches` | Le costume noir ne part plus, et tout s'assombrit (en `noirCostume` secondes) : faire sonner les cloches de Saint-Patrick, `sonner` fois (de poing ou de toile) |
| `chantier` | S'approcher du chantier du gratte-ciel : Venom saute du haut de la tour |
| `venom` | Battre Venom, dans la cour du chantier : le bruit et le feu l'affaiblissent `venomFaible` secondes (les marteaux-piqueurs et la sirène attendent `rechargeBruit` secondes entre deux fois) ; il s'enfuit |
| `cocons` | Libérer les 6 personnes enfermées dans des cocons, en haut de 6 tours de Midtown (`coups` coups chacun) ; Venom revient toutes les `retourVenom` secondes, et attaque `attaqueVenom` secondes |
| `timesSquare` | Aller à Times Square, où Carnage sème la panique : Venom arrive |
| `carnage` | Battre Carnage, avec Venom : le bruit (les sirènes) et le feu (les bouteilles de gaz) l'affaiblissent ; quand il est affaibli, Venom le frappe aussi (`coupsVenom`) ; à la fin, Venom l'emporte |
| `sanctuaire` | Aller voir le Docteur Strange, devant le Sanctuaire : son sort rate, le ciel se fissure |
| `mechants` | Battre le Vautour, Docteur Octopus et Venom, revenus ensemble (`forceReunis` : leur vie, `degatsReunis` : leurs dégâts), avec les Spiderman d'autres mondes (ils t'aident toutes les `aideAmis` secondes) ; chacun est aspiré par un portail |
| `statue` | Aller sur l'île de la statue de la Liberté : un échafaudage sur la statue ; le Bouffon vert arrive, et tes amis d'autres mondes aussi |
| `bouffonStatue` | Battre le Bouffon vert, plus fort (`bouffonFinal` : sa vie, une fois et quart), puis le rattraper avec ta toile quand son planeur explose (il tombe à `chuteBouffon` m/s) ; un feu d'artifice |
| `mysterio` | Au studio de Mysterio : ses illusions ; trouver ses drones cachés avec le sens d'araignée (`dronesMysterio` ; au bout de `aideDrone` secondes, le plus proche scintille), les casser, puis emballer Mysterio. Avec `lieu` : le studio |

Sur n'importe quelle étape de Spiderman, `bulle` : une bulle d'aide qui s'ouvre quand l'étape commence (pour apprendre une touche). Sur une étape `eliminer`, `noir: true` : tu y as le costume noir (comme dans « Le costume noir »). Sur une étape `anneaux`, `rayon` : à combien de mètres de son milieu on passe dedans (5,3 d'habitude ; 7 pour le premier balancement de Spiderman).

Pour l'étape `eliminer` :

- les ennemis : `soldat`, `boss`, `hitler`, `militaire`, `engel`, ou à Malibu `anneaux`, `raza`, `monger`, `whiplash`, `drone`, `helico`, `extremis`, `killian`, `hulk`, `sentinelle`, `ultron`, ou à Gotham `homme` (un homme du Pingouin), `pingouin` (le Pingouin), `bandit` (un homme de Double-Face), `doubleFace`, `mercenaire` (un mercenaire de Bane), `bane`, `clown` (un clown du Joker), `joker`, `acolyte` (un homme du Sphinx), `sphinx`, ou à Metropolis `luthor` (Lex Luthor, dans son armure, et sa kryptonite), `brainiac` (dans son vaisseau ; `reparateurs` : combien de réparateurs le soignent), `zod` (le général Zod, dans le ciel ; Faora vient l'aider), `doomsday` (avec `espace: true` : dans l'espace), ou à New York `voyou` (avec `passant: true`, ils embêtent un passant, et ne te voient qu'en te voyant arriver), `trafiquant` (un homme du Vautour, et son arme violette)... ;
- avec `pres: 'camion'`, ils sortent du camion renversé du Joker ; avec `pres: 'char'`, ils sautent de son char, à la parade ;
- avec `revanche` (contre Bane) : s'il te bat, tu te réveilles dans la rue (`noeud`), avec `policiers` policiers et `voitures` voitures de police, et Bane revient avec ses `mercenaires` ;
- avec `nombre`, ils arrivent au début de l'étape ;
- avec `allies: ['War Machine']`, une armure se bat avec toi (ou celles de **`FETE_DES_ARMURES`**, juste après `ARMURE_MONGER` : change leurs couleurs !) ;
- dans son texte, `{n}` devient le nombre d'ennemis qu'il reste.

Les lieux :

- Un lieu est une lettre de la carte : `'G'` veut dire « le garage le plus proche ».
- Ou un carrefour : `noeud: [colonne, ligne]`, ou le milieu d'une case : `case: [colonne, ligne]`.
- À la grotte des Dix Anneaux, `depuis` dit d'où arrivent les ennemis (`'galerie'`, `'tentes'` ou `'chef'`).
- À Gotham, `point` : un endroit de la Batcave (`'corniche'`, `'ile'`, `'manoir'`), de l'égout (`'salle'`), du canal (`'ponton'`) ou la plateforme en haut du clocher de la cathédrale (`'clocher'`).
- À Metropolis, `point` : devant la Forteresse de Solitude (`'glaces'`), le toit du Daily Planet (`'toitPlanet'`, n'importe où dessus), le toit de LexCorp (`'toitLex'`, pareil), la salle du vaisseau de Brainiac (`'salleBrainiac'`) ou le ciel entre les tours de New Troy (`'duelZod'`). Avec `elan: 6`, Superman file tout de suite, comme s'il avait appuyé 6 fois sur Maj (loin du but).
- À New York, `point` : devant les vivariums du labo d'Oscorp (`'vivariums'`, pour l'étape `morsure`), le toit du vieil immeuble de briques, à côté de la tour Oscorp (`'toitRuelle'`, n'importe où dessus), le fond de la ruelle (`'fondRuelle'`), le ponton sous le pont de Brooklyn (`'sousLePont'`), l'entrepôt du Vautour (`'entrepot'`), le pied de l'Empire State (`'piedEmpire'`) ou la grande clairière de Central Park (`'clairiere'`) ; et un anneau peut être un endroit (`'anneauRuelle'`, au-dessus de la rue, au bout de la ruelle).

Une étape `aller` avec `signal: true` allume le Bat-signal ; une mission avec `donne: 'Bat'` te donne le Bat (`donne: 'Batpod'` : le Batpod) ; avec `evacuer: true`, la police fait évacuer la ville pendant toute la mission (4 fois moins de passants et de voitures). À Metropolis, une mission avec `forteresse: true` te donne ton costume (avant de l'avoir finie, pas de costume, et le magasin de S.T.A.R. Labs est fermé) ; à New York, `morsure: true` aussi (et avant la morsure, pas de pouvoirs).

**`DEVINETTES`**, juste après `MISSIONS_GOTHAM` : les devinettes du Sphinx, dans l'ordre. Pour chacune : `lieu` (où t'attend son point d'interrogation : une lettre de la carte de Gotham, ou une case [colonne, ligne]), `question`, ses 3 `reponses` (dans l'ordre des touches 1, 2, 3) et `bonne` (le numéro de la bonne). Fais en sorte que la réponse dise où est la suivante ! Invente les tiennes (et ajoute leur traduction dans `TRADUCTIONS`, pour qu'elles marchent aussi en allemand et en anglais).

**`SPIDERMAN_AUTRES_MONDES`**, juste après `MISSIONS_NEWYORK` : les Spiderman d'autres mondes qui t'aident aux missions du Docteur Strange et de la statue de la Liberté. Pour chacun : son `nom`, le `dessin` de son costume (ceux du magasin : `'miles'`, `'2099'`, `'punk'`, `'iron spider'`, `'noir'`...), les méchants qu'il suit d'abord (`suit`), et `guitare: true` : sa guitare fait mal à Venom. Enlève-en un, ou ajoute Spider-Man Noir !

**`MYSTERIO`**, juste après : les illusions de Mysterio, à la dernière mission de New York. `fausses` : combien de fausses DeLorean ; `faux` : combien de faux Spiderman au plus en même temps ; `phrases` : ce qu'il dit, de temps en temps (`{heros}` : ton nom de super-héros).

**`MXYZPTLK`**, juste après `MISSIONS_METROPOLIS` : Mister Mxyzptlk, à la dernière mission de Metropolis. `envers` : les lettres à attraper, dans l'ordre (son nom à l'envers) ; `lettres` : où attend chacune ([vers l'est, vers le sud, en haut], en mètres depuis la cour du vieux théâtre) ; `tours` : ses tours de magie (`'gateaux'`, `'gravite'`, `'rapetisser'`), toutes les `entreTours` secondes, chacun pendant `duree` secondes, et `gateaux` : combien de voitures deviennent des gâteaux ; `paroles` : ce qu'il dit en arrivant. Change ses lettres (un autre nom à l'envers !), leurs places ou ses tours.

Les missions des autres chapitres sont dans **`MISSIONS_CHAPITRES`**, juste après (celles d'Iron Man dans **`MISSIONS_MALIBU`**, celles de Batman dans **`MISSIONS_GOTHAM`**, et la dernière de Gotham, celle du Sphinx, dans **`DELOREAN_SPHINX`** ; celles de Superman dans **`MISSIONS_METROPOLIS`**, et la dernière de Metropolis, celle de Mister Mxyzptlk, dans **`DELOREAN_MXYZPTLK`** ; celles de Spiderman dans **`MISSIONS_NEWYORK`**, ses amis Ned, MJ, Flash et Betty dans **`AMIS_PETER`**, avec le code de ses missions, et la dernière de New York, celle de Mysterio, dans **`DELOREAN_MYSTERIO`**). Tape le code `MISSION` suivi d'un numéro pour essayer ta mission tout de suite.

#### `CASCADES`

Invente tes pistes de cascades. Choisis la case de départ et la direction, puis mets bout à bout des morceaux : `droit`, `virage` (relevé ou non), `tremplin`, `looping`, `tire-bouchon`, `pont`, `bosses`.

#### `TENUES_GLISSE`

Ce que B.J. porte à ski, en snowboard, en luge et en skis de rando. Change les couleurs, ou invente une tenue.

#### Les armures d'Iron Man

Juste avant les codes de triche :

- **`COULEURS_IRONMAN`** et **`PIECES_IRONMAN`** : les couleurs de l'armure d'Iron Man, et l'ordre où ses pièces arrivent. Ses nombres, eux, sont dans le tableau **`IRONMAN`**, après `ARMURE` : sa batterie (`batterie`), l'usure de ses parties (`parties`), la taille de l'affichage du casque (`affichage`), le givre de l'armure quand elle gèle (`givre` : le temps qu'il met à prendre et à fondre, le nombre de cristaux, leur taille, sa couleur) et la voix de J.A.R.V.I.S. (`jarvis` : sa hauteur, sa vitesse, son volume ; 0 la fait taire).
- **`PARTIES_ARMURE`** : les 6 parties de l'armure que montre l'affichage du casque.
- **`ARMURES_STARK`** : les autres armures de Tony Stark. Leur prix, leurs couleurs, leur façon d'arriver (`'pieces'`, `'valise'`, `'nano'`, `'debout'` ou `'capsule'`), ce qu'elles encaissent, leur vitesse en vol, leur taille, et ce qu'elles ont en plus : un `canon`, un `bouclier`, une `mitrailleuse`, des `poings`.
- **`AMELIORATIONS_STARK`** : les améliorations du magasin (les mini-missiles, le laser des bras, le réacteur).

Donne une mitrailleuse à la Hulkbuster, ou invente une armure toute rose !

#### Le magasin de Batman

Juste après les armures d'Iron Man, les costumes de Batman et de Batgirl (`COSTUME_BATMAN`, `COSTUME_BATGIRL`), puis les quatre tableaux du magasin de Lucius Fox :

- **`COSTUMES_WAYNE`** : les costumes. Leur prix, leurs couleurs (le collant, le slip, la cagoule et la cape, la chauve-souris, la ceinture, l'ovale), leurs `plaques` (`'blinde'` ou `'armure'`), la couleur de leurs `yeux` qui brillent, et ce qu'ils changent : `protection` (la part des dégâts que tu prends), `cape` (2 = tu planes 2 fois plus loin), `vitesse`, `taille`, `poings`.
- **`BATMOBILES_WAYNE`** : les Batmobiles du magasin et leur prix. Leur vitesse et leur pouvoir sont dans [`VOITURES`](#voitures-1). Le hall n'a que 6 places : une 7e Batmobile ne serait pas dans le magasin. Le Bat et le Batpod y sont aussi, avec `mission: true` : pas à vendre, une mission les donne (`donne`).
- **`GADGETS_WAYNE`** : la vision de détective (`portee`), les fumigènes (`rayon`, `duree`, `recharge`), le gel explosif (la taille du `trou`, ses `degats`) et les gants électriques (`degats`, `paralyse`). Un gadget de plus aurait son socle, mais ne ferait rien : ce qu'il fait est dans le code.
- **`AMELIORATIONS_WAYNE`** : la vie, le grappin et la cape, avec le prix de chaque niveau (ajoute un prix, tu as un niveau de plus !).

Invente ton costume : un Batman tout rose, qui plane 5 fois plus loin !

#### Le magasin de Spiderman

Juste après les costumes de Spiderman (`COSTUME_SPIDERMAN`, `COSTUME_FAIT_MAISON`, `COSTUME_FAIT_MAISON_GWEN`), les tableaux du magasin de la tour des Avengers :

- **`COSTUMES_AVENGERS`** : les costumes. Leur prix, leur `dessin` (à quoi ils ressemblent, dans le tableau **`DESSINS_SPIDER`** juste en dessous : leurs couleurs, leur araignée, leurs fils de toile), ce que change la `fille` du menu, et ce qu'ils changent : `protection` (la part des dégâts que tu prends), `poings`, `vitesse`, `grimpe`, `toile`, les `pattes` de l'Iron Spider (`portee`, `degats`, `cadence`), la `guitare` de Spider-Punk (`rayon`, `degats`, `force`, `recharge`), `miles: true` (les pouvoirs de Miles Morales). Le costume classique a `mission: true` : pas à vendre, une mission le donne (`donne`). Attention : avec des `poings` trop forts, un seul coup de poing assomme un passant, et c'est une victime !
- **`GADGETS_AVENGERS`** : les gadgets et leur prix : les toiles d'impact et la toile-bombe (leurs nombres sont dans [`ARMES`](#armes-tresors-et-armes_robot)), les ailes de toile (`vitesse`, `chute`) et le drone araignée (`degats`, `decharge`, `portee`, `vitesse`).
- **`AMELIORATIONS_AVENGERS`** : la vie, la toile, la force et le sens d'araignée, avec le prix de chaque niveau (ajoute un prix, tu as un niveau de plus !).
- **`SPIDERMOBILE`** : son prix (sa vitesse et sa toile du capot sont dans [`VOITURES`](#voitures-1)), et **`POUVOIRS_MILES`** : le camouflage (`duree`, `recharge`) et la décharge de venin (`rayon`, `degats`, `paralyse`, `recharge`).

Invente ton costume : un Spiderman vert et violet, qui grimpe 3 fois plus vite !

#### `TRICHES`

Renomme les codes ou invente les tiens. Ton code apparaît tout seul dans la liste **🎮 Codes de triche** du menu, avec son `texte`.

| Dans ton code | Ce qu'il fait |
|---|---|
| `effet` | Change l'apparence de B.J. |
| `action` | Fait quelque chose tout de suite |
| `vitesse: 2` | Plus rapide |
| `balles: 0.5` | Plus solide |
| `invincible: true` | Invincible |
| `laser: true` | Les yeux laser |
| `eclair: true` | Le sceptre de foudre |
| `ecrase: true` | La chute qui écrase |
| `biceps: 1.3` | Montrer ton biceps (en secondes) |
| `grappin: true`, `batarang: true`, `filet: true`, `toile: true` | Le grappin, les batarangs, les filets ou la toile |
| `cape: true` | La cape pour planer |
| `grimpe: true` | Grimper aux murs |
| `souple: true` | Des chutes sans mal |
| `invisible: true` | L'invisibilité |
| `ironman: true` | L'armure d'Iron Man |
| `voiture: 'Lamborghini'` | Une voiture qui apparaît à côté de toi |
| `alias: ['ARMES', 'WAFFEN']` | Plusieurs noms pour le même code |
