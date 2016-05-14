### Sous windows ###

Pour les utilisateurs de windows, je conseille d'utiliser une version au moins égale à la 1391, à télécharger dans la rubrique "Latest" sur le site [TeXworks](https://drive.google.com/folderview?id=0B5iVT8Q7W44pNDlQVm9uRGpEWHc&tid=0B5iVT8Q7W44pMkNLblFjUzdQUVE#list). Les développeurs ont accepté de compiler texworks avec une option qui permet à texworks d'appeler des librairies externes. Cela permet d'utiliser la librairie `lpeg.dll` avec l'interpréteur Lua fourni avec texworks. Ce fichier est nécessaire à l'exécution des fonctions Lua de `CmathLuaTeX` (il s'agit de la librairie d'analyse grammaticale d'expressions et elle n'est pas incluse dans TeXworks). Vous trouverez sur le site évoqué plus haut un répertoire nommé `Lua 5.2 Modules`. Enregistrez le fichier `lpeg.dll` contenu dans ce répertoire à côté du fichier `texworks.exe` sur votre disque dur. Les scripts Cmath devraient maintenant fonctionner.

Les utilisateurs de `TeX Live` peuvent utiliser le TeXworks fourni avec cette distribution LaTeX en y ajoutant ce même fichier `lpeg.dll`. MikTeX contient aussi une version de TeXworks mais je ne sais pas si elle accepte ce `lpeg.dll`.

### Sous Linux ###

C'est plus simple. TeXworks s'appuie sur toute distribution Lua installée sur l'ordinateur. Il faut donc installer une distribution `Lua` (version >= 5.1) ainsi que la librairie `lpeg` à partir de votre installateur de paquets préféré.

### Ajout des scripts ###
Maintenant, il faut configurer TeXworks pour les raccourcis clavier.
Dans l'archive [CmathLuaTeX.zip](https://drive.google.com/folderview?id=0B6jPgqbuNpgRS0lhU1Q5UlJZc0E&usp=sharing), je fournis un répertoire `TeXworks`.
Il contient :

  * La librairie `lpeg.dll` pour windows uniquement que j'ai compilée avec Mingw et lua 5.2. Elle fait double-emploi avec celle fournie par TeXworks.

  * un répertoire `scripts` qui contient un répertoire `Cmath` à copier dans le répertoire `scripts` de TeXworks. Pourcela, ouvrez le répertoire appelé `Ressources` de TeXworks : on le trouve facilement grâce au menu `Aide, Paramètres et Ressources` de TeKworks. Une fenêtre s'ouvre ; cliquez sur le lien Ressources. Le contenu du répertoire s'ouvre. Un répertoire `scripts` s'y trouve déjà. Copier le répertoire `scripts/Cmath` que je fournis dans `scripts` de TeXworks.

  * un répertoire `configuration`. Il contient un fichier `shortcuts.ini` qui désactive deux raccourcis intégrés à TeXworks : `Ctrl+R` pour rechercher/remplacer et `Ctrl+=` pour montrer la sélection. Ces deux fonctions resteront toutefois accessibles par le menu `Recherche` de TeXworks. Le but étant de rediriger ces deux raccourcis pour les symboles "racine carrée" et "environ". Si vous avez déjà un fichier `shortcuts.ini`, y ajouter les deux lignes du fichier que je fournis, sinon, le copier tel quel dans le répertoire `configuration`.

Une fois installé, il est nécessaire d'autoriser l'exécution des scripts puisque les raccourcis claviers de `CmathLuaTeX` sont des programmes écrits en Lua qui sont lancés par TeXworks. L'option se trouve dans le menu `Editions, Préférences`.

![http://drive.google.com/uc?export=view&id=0B6jPgqbuNpgRcmdLdFNvamR0anc&a=b.jpeg](http://drive.google.com/uc?export=view&id=0B6jPgqbuNpgRcmdLdFNvamR0anc&a=b.jpeg)

Ce sont les mêmes fonctions qui sont appelées par `LuaLaTeX` que celles appelées par TeXworks. Ainsi, il n'y a aucune différence entre le code renvoyé par Ctrl+F9 dans TeXworks et celui qui sera compilé par LuaLaTeX pour une formule entourée par `\Cmath{} `.

### Configurer la compilation ###

Il faut configurer TeXworks pour compiler en LuaLaTeX avec l'option `-shell-escape` pour les appels à Xcas. Ajouter cet argument à l'outil de traitement LuaLaTeX comme ceci (il doit être en première position) :

![http://drive.google.com/uc?export=view&id=0B6jPgqbuNpgROEJleVhiQVdPN1E&a=b.jpeg](http://drive.google.com/uc?export=view&id=0B6jPgqbuNpgROEJleVhiQVdPN1E&a=b.jpeg)

Validez puis configurez LuaLaTeX comme outil de traitement par défaut (raccourcis Ctrl+T dans l'éditeur).

Redémarrez TeXworks pour que les changements prennent effet

### Test de la configuration ###
Dans un document vierge, taper `1/2` suivi de F9. Vous devez voir :
```
$\Cmath{1/2}$
```
Tapez : `1/2` suivi de `Ctrl+F9` :
```
$\frac{1}{2}$ % Traduction CmathLuaTeX de : 1/2
```
Tapez `xcas(1+2)` suivi de `Ctrl+F9` :
```
$3$ % Traduction CmathLuaTeX de : xcas(1+2)
```
Si certains raccourcis ne fonctionnent pas, il se peut que leur séquence de touche soient interceptée par le système d'exploitation. Le cas s'est présenté sur un Linux Mint. Dans ce cas, désactivez le raccourci concerné dans dans le système.

Enjoy !