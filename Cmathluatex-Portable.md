### Introduction ###

Dans nos collèges et lycées, les ordinateurs sont pour une majorité sous windows. Il peut donc être intéressant de créer sa clé USB contenant tout ce qu'il faut pour compiler ses textes avec CmathLuaTeX sous windows. Aucun droit d'administration ne sera nécessaire. Il suffit d'insérer sa clé pour pouvoir commencer à travailler.

### Procédure ###

La distribution LaTeX retenue est TeXlive. Son éditeur par défaut est TeXworks (ça tombe bien !). Comme cette distribution occupe à elle seule près de 4Go, prévoyez une clé en conséquence.

**Installation de TeXlive**

Choisissez l'[installateur par le réseau](https://www.tug.org/texlive/acquire-netinstall.html). Lorsque le menu s'ouvre, choisissez l'option `Custom install`.

La page complète des options s'affiche. Mettez l'option de portabilité à "Oui". Changez le contenu de `TEXDIR` pour tenir compte de la lettre de lecteur désignant la clé USB. J'y ai mis `E:\texlive`. Laissez tout le reste inchangé. Cliquez sur `Installer TeX live` et attendez trèèèèèèèèèèèèèèèèèèèèèès longtemps !

**Test de TeXlive**

Lancez le programme `tl-tray-menu.exe` situé dans le répertoire `texlive` de la clé. Une icône apparaît en bas à droite de l'écran. Cliquez dessus puis sur le menu `Editor`. Ceci doit lancer `texworks`.

Dans le menu `"Fichier"`, choisir `"nouveau à partir d'un modèle"` puis dans `"Basics LaTeX documents"` choisir `"article.tex"` par exemple. Lancez la compilation avec la flèche verte ou en tapant `Ctrl+T`. `TeXworks` vous demande un répertoire pour sauvegarder ce document (pour ma part, j'ai créé un sous-répertoire de `texlive` nommé `Mes documents` dans lequel je mets mes fichiers tex). Si tout se passe bien, vous devriez voir apparaître le pdf généré par `pdfLaTeX`.

**Configuration de TeXworks**

La version installée par texlive est la version stable de texworks. Elle ne convient pas pour utiliser cmathluatex car elle ne sait pas utiliser la librairie lpeg. Nous allons la remplacer par la dernière version de texworks. Pour cela, téléchargez le fichier TeXworks zippé à partir de ce [lien](https://drive.google.com/folderview?id=0B5iVT8Q7W44pNDlQVm9uRGpEWHc&tid=0B5iVT8Q7W44pMkNLblFjUzdQUVE#list). Ouvrez le répertoire `texlive\tlpkg\texworks` sur la clé. Remplacez le fichier `texworks.exe` de ce répertoire par celui contenu dans le fichier zip. Faîtes de même avec le répertoire `share`. Placez également dans ce répertoire le fichier `lpeg.dll` que je fournis dans mon archive `cmathluatex.zip` ou celui fourni par les développeurs de texworks (au même lien que précédemment, dans le sous répertoire `Lua 5.2 Modules`). Le fichier `lua52.dll` n'est pas nécessaire car il est déjà inclus dans texlive.

Se placer ensuite sur `texlive\texmf-config\texworks` et y mettre mes répertoires `scripts` et `configuration`.

Test de la configuration : appelez texworks avec le menu `Editor` de `tl-tray-menu.exe`. Vérifiez avec le menu `Aide` qu'il s'agit bien d'une version supérieure à la `1280`. Dans texworks, tapez un `a` suivi de F9. Vous obtenez `$\Cmath{a}$`.

Se placer maintenant dans `"Mes documents"` sur la clé. Y copier le `Document test pour CmathLuaTeX.tex` ainsi que `CmathLuaTeX.lua`. Ouvrir le document test avec texworks et le compiler. Le PDF devrait apparaître.

**Installation de XCAS**

Branchez la clé sur un PC sous windows sur lequel XCAS (en version supérieure ou égale à 1.1.1) est installé. Le cas échéant, installez le. Transférez le répertoire `C:\xcas` à la racine de la clé. Pour moi il s'est retrouvé sur `E:\xcas`.

Pour lancer facilement XCAS à partir de la clé, configurons le menu texlive : copier le fichier `\texlive\tlpkg\tl-tray-menu.ini` dans `\texlive`. Avec un éditeur digne de ce nom (notepad++ ou geany) éditez ce fichier et y ajouter la ligne :
```
&XCAS=xcas.bat
```
Créer dans `\texlive` le fichier `xcas.bat` contenant les deux lignes :
```
cd ..\xcas
xcaskey.bat
```

Test de la configuration xcas : dans texworks tapez `xcas(1+2)` puis `Ctrl+F9` et vous devez obtenir $3$.

Votre clé est prête !

**Utilisation**

Brancher la clé sur un PC windows. Double cliquer sur le fichier `tl-tray-menu.exe` situé dans le répertoire `texlive` de la clé.

Ouvrir le menu puis cliquez sur Editor. Il n'y a plus qu'à taper ses textes.