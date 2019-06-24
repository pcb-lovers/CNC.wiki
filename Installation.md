Tout d’abord installer l’ IDE Arduino et télécharger le code grbl. une fois le dossier téléchargé, décompressé le, puis déplacer le dans le sous-dossier « libraries » du dossier Arduino installé sur votre disque dur.

Connectez votre carte électronique équipé de ces drivers et d’un moteur sur votre ordinateur .
Comme cela :


Lancez l’IDE Arduino
Sur Arduino, aller dans l’onglet  fichier -> exemples -> MIGRBL -> grblupload.
Compiler puis téléverser sur votre carte.

Une fois le téléversement terminé, cliqué sur le moniteur de série qui se trouve en haut à droite.
L’étape suivante n’est pas primordiale, elle est là juste pour vous familiariser avec le logiciel et les instructions que vous allez lui envoyé.

Accrochez un bout de scotch sur un de vos moteur pour que vous puissiez voir la rotation.

Entrez le G-code suivant (instruction) : G00 X10

Votre moteur tourne ?   COOL 

