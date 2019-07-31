Sur ChiliPeppr, ouvrez un G-code quelconque.
Remplacer votre crayon à papier par votre broche, gardé l'ensemble éteint pour le moment.
Prenez 2 fils de prototypages et 2 pinces crocodiles. Reliez-les. Branchez les fils dans la partie "probe" de votre carte sur les pins "GND" et "Signal".
Accrochez les pinces crocodiles sur le PCB vierge et sur le bout de votre broche.

Sur votre PCB vierge préalablement monté, il y a sans doute au niveau microscopique des discontinuités, ce n'est pas tout a fait lisse, cela empêchera un bon usinage.
Pour contrer ce problème on fera un palpage. 
Allez sur "Auto-Level", cette fonctionnalité vous permettra de faire le palpage. C'est à dire qu'il vous permettra de faire un zéro dynamique. 
Comme ça lorsque vous usinerez l'axe Z s'adaptera aux discontinuités de votre PCB vierge.
C'est pour ça que vous avez fait le branchement précèdent, lorsqu'il y aura contact votre Z arrêtera de descendre. 

Dans "Pre-Run", sélectionné le pas de votre palpage.
Puis cliqué sur "Auto-Fill.

Mettez vos lunettes de protection.
Allez dans "Run", puis cliquez sur "Run Test Probe", votre Z va descendre petit à petit jusqu'à qu'au moment où le contact se fera.
Vous devriez avoir ça.









Maintenant vous allez pouvoir cliquez sur "Run", le palpage va s’effectuer.
Restez attentif, et si quelque chose vous paraît anormal, éteignez l'ensemble.
Réessayer, en suivant les différentes étapes. 
Si le problème persiste, dans "Pre-Run", mettez "Start Probing At" à 1 et "Max Negative Z" à -1.
Réessayer.
Si le problème est résolu, cela est dû aux fortes discontinuités sur votre PCB vierge.

Maintenant que le palpage s'est correctement terminé, dans "Post-Run", cliqué sur "Send Auto-Levelled Gcode to Workspace". Grâce à cette étape le Gcode va "s'adapter" à votre PCB vierge.

IL ne vous reste plus qu'à lancer votre Gcode, et espérer que tout se passe bien.  
   


