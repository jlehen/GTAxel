# Consignes pour les agents

GTAxel est un jeu 3D dans le navigateur, entièrement contenu dans `index.html`. Il est fait pour qu'un enfant de 10 à 13 ans puisse le bidouiller : le code et les commentaires sont en français.

## Modifier le jeu

1. **Avant de toucher au code, lis `DESIGN.md`.** Il décrit le jeu tel qu'il est : piliers de design, règles, chiffres d'équilibrage et plan du fichier. Respecte les piliers, surtout « pardonnant » et « bidouillable ».
2. **Implémente la modification** dans `index.html`, dans le même style que le code autour. Les valeurs qu'un enfant voudra changer vont dans les zones en haut du fichier (`REGLAGES`, `ARMES`, `CARTE`, `MISSIONS`).
3. **Mets ensuite `DESIGN.md` à jour** pour qu'il décrive le jeu après ta modification :
   - les règles et les chiffres qui ont changé (tableaux, vitesses, dégâts, etc.) ;
   - le plan du fichier, si des lignes ont bougé ;
   - les limites connues et les pistes, si ta modification en règle une ou en crée une ;
   - la date de mise à jour, en haut du document (la date seule, sans résumé) ;
   - le « Journal des modifications », tout à la fin : une puce par changement, en tête du jour concerné, le jour le plus récent en premier.
4. Si la modification change les touches, les armes, la carte ou les missions, mets aussi à jour `README.md`. Il parle des missions à plusieurs endroits, qui doivent suivre le code :
   - « Les missions du chapitre 1 » : une ligne par mission de `MISSIONS`, dans le même ordre, avec son `nom` et ce qu'il faut faire ;
   - « Malibu (chapitre 2) » : la liste numérotée des missions de `MISSIONS_MALIBU`, dans le même ordre, avec leur `nom` en gras, puis `DELOREAN_MANDARIN` en dernier ;
   - « Gotham (chapitre 3) » : la liste numérotée des missions de `MISSIONS_GOTHAM`, dans le même ordre, avec leur `nom` en gras, puis `DELOREAN_SPHINX` en dernier ;
   - « Metropolis (chapitre 4) » : la liste numérotée des missions de `MISSIONS_METROPOLIS`, dans le même ordre, avec leur `nom` en gras, puis `DELOREAN_MXYZPTLK` en dernier ; et la kryptonite (« La kryptonite », après « La super-force »), si ses règles ou ses réglages changent ;
   - « New York (chapitre 5) », sous « Les missions de Spiderman » : la liste numérotée des missions de `MISSIONS_NEWYORK`, dans le même ordre, avec leur `nom` en gras, puis `DELOREAN_MYSTERIO` en dernier ; et la phrase « Il ouvre après ta 1re mission », au magasin de la tour des Avengers, si la mission qui ouvre le magasin change ;
   - les nombres de missions : « B.J. (les 11 missions) » dans le tableau des chapitres, « Malibu a ses 12 missions d'Iron Man », « Gotham, ses 12 missions de Batman », « Metropolis, ses 12 missions de Superman » et « New York, ses 19 missions de Spiderman » juste en dessous, et « C'est la 11e mission » au camp militaire ;
   - les exemples du code `MISSION` (`MISSION8` : le musée ; `MISSION11` : le camp militaire), dans « Les codes de triche » ;
   - les noms de mission cités ailleurs (la mission « Hulkbuster », au magasin de Stark Industries) ;
   - dans « Modifier le jeu », `MISSIONS` : les tableaux des étapes (dont « Et pour Iron Man », « Et pour Batman », « Et pour Superman » et « Et pour Spiderman »), la liste des ennemis de `eliminer` (à Gotham, `homme`, `pingouin`, `bandit`, `doubleFace`, `mercenaire`, `bane`, `clown`, `joker`, `acolyte` et `sphinx` ; à Metropolis, `luthor`, `brainiac`, `zod` et `doomsday` ; à New York, `voyou` et `trafiquant`) et les lieux (à Gotham, à Metropolis et à New York, `point`), si tu ajoutes un type d'étape, un ennemi ou un lieu ; et les tableaux `DEVINETTES`, `MXYZPTLK`, `SPIDERMAN_AUTRES_MONDES` et `MYSTERIO`, si tu changes leur forme ;

   Pour n'en oublier aucun : `grep -n -i mission README.md`.

Une modification n'est pas terminée tant que `DESIGN.md` ne correspond pas au code.

## Messages de commit

Git prend comme titre tout le premier paragraphe du message, jusqu'à la première ligne vide. C'est ce titre qu'affichent `git log --oneline` et la liste des commits sur GitHub : il doit se lire d'un coup d'œil.

1. **Le titre** : une seule ligne de 72 caractères au plus, qui dit ce qui change dans le jeu, sans point à la fin. Par exemple : « Superman pique la tête la première en volant vers le bas ».
2. **Une ligne vide.**
3. **Le corps** : ce qui a changé et pourquoi, puis comment tu l'as vérifié. Coupe les lignes à 72 caractères, avec une ligne vide entre les paragraphes. Reste bref : le détail des règles et des chiffres est déjà dans `DESIGN.md`, et le compte rendu complet des essais va dans ton rapport, pas dans le commit. Une dizaine de lignes suffit en général.

Pour une fusion, le titre dit ce qu'elle apporte (« Fusion du chapitre 5, New York ») et le corps donne le nom de la branche et le nombre de commits.

Pour écrire un message sur plusieurs lignes, mets-le dans un fichier et passe-le avec `git commit -F <fichier>`, ou donne un `-m` par paragraphe.

Exemple :

```
Superman pique la tête la première en volant vers le bas

En descendant, il restait couché à l'horizontale : la bascule du
corps ne regardait que la montée. Il se couche maintenant dans le
sens où il va, et se redresse juste avant de toucher le sol.
Iron Man, Zod et Faora volent avec la même fonction.

Vérifié dans Chromium sans écran : 135° en piqué à 45° (90° avant),
3° en touchant le sol, aucune erreur de page.
```

Si tu trouves dans l'historique des messages écrits en un seul long paragraphe, ne les imite pas : c'est justement ce que cette consigne corrige.
