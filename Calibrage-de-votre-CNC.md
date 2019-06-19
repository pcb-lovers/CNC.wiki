--> $100, $101 and $102 – [X,Y,Z] steps/mm
Pas de vis M8 : 
http://www.abms.ca/Technique/Filetages_des_boulons.pdf
The steps/mm can then be calculated like this: 
steps_per_mm = (steps_per_revolution*microsteps)/mm_per_rev


https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#100-101-and-102--xyz-stepsmm

On peut passer à la configuration des paramètres :

Rentrez le G-code suivant : $$

Une liste de données va s’afficher sur votre écran, ce sont les paramètres réglables.

Pour changer une valeur, tapé $ indice = valeur souhaitée. 

Exemple : $--=--

Voici les paramètres que nous avons utilisé pour le calibrage de notre CNC :
-
-
-
-
-


Le parametre -- correspond au zéro machine, "l'origine de votre machine", configuré le en fonction de ça : 

Par défaut, vous avez $23=0 , le zéro machine se situe en haut à droite sur votre espace de travail.

$23=1 en haut à gauche sur votre espace de travail.

$23=2 En bas à droite sur votre espace de travail.

$23=3 en bas à gauche sur votre espace de travail.

Pour le paramètre -- utilisé la formule suivante :






