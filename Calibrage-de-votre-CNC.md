Tout d’abord installer l’ IDE Arduino et télécharger le code grbl. une fois le dossier téléchargé, décompressé le, puis déplacer le dans le sous-dossier « libraries » du dossier Arduino installé sur votre disque dur.
Le lien se trouve ci-dessous :

http://www.mediafire.com/file/wxsy99vzdu6dlvg/MIGRBL.zip

Lancez l’IDE Arduino
Sur Arduino, aller dans l’onglet  fichier -> exemples -> MIGRBL -> grblupload.
Compiler puis téléverser sur votre carte.

Une fois le téléversement terminé, cliqué sur le moniteur de série qui se trouve en haut à droite.
L’étape suivante est là  pour vous familiariser avec le logiciel et les instructions que vous allez lui envoyé.
Et aussi pour vérifier que tout est bon pour le moment.

Veillez à bien avoir votre plan de travail au centre de votre CNC. Entrez le G-code suivant (instruction) : G00 X10

Votre crayon ou stylo se déplace vers la droite ? Si oui, COOL. Si non, vérifiez le bon branchement des fils de prototypage et que vous avez pas sauté d'étape. 

On peut passer à la configuration des paramètres :
rentrez le G-code suivant : $$

Une liste de données va s’afficher sur votre écran, ce sont les paramètres réglables. 

Pour changer une valeur, tapé $ indice = valeur souhaitée. Exemple : $23=1

Pour les paramètres 100,101 et 102 utilisé la démarche suivante :

Déterminer le pas de tige filetée et le mm par révolution, pour cela consulter le document suivant : 

http://www.abms.ca/Technique/Filetages_des_boulons.pdf

Sur la notice collée sur votre moteur, vous pouvez trouvé le nombre de degré par steps, il doit être égale à 1,8, mais vérifier quand même.
Ensuite il suffit de diviser 360 par la valeur en question, vous trouverez ainsi le steps par révolution.

Ensuite vous pouvez calculer la valeur à l'aide de la formule suivante :  

steps/mm = (steps par révolution * pas de votre tige filetée)/mm par révolution

Pour nous, la calcul à été le suivant: steps/mm = ((360/1,8)*16)/1,25 = 2560

Pour plus de renseignements, dirigez vous vers le lien suivant : 

https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#100-101-and-102--xyz-stepsmm

Le paramètre 23 correspond au zéro machine, "l'origine de votre machine", configuré le en fonction de ça : 

Par défaut, vous avez $23=0 , le zéro machine se situe en haut à droite sur votre espace de travail. $23=1 en haut à gauche sur votre espace de travail. $23=2 En bas à droite sur votre espace de travail. $23=3 en bas à gauche sur votre espace de travail.

Voici les paramètres que nous avons utilisé pour le calibrage de notre CNC :
-
-
-
-
-





https://forum.swmakers.org/viewtopic.php?t=187
