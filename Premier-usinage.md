Sur ChiliPeppr, ouvrez un G-code quelconque.
Remplacer votre crayon à papier par votre broche, gardé l'ensemble éteint pour le moment.
Prenez 2 fils de prototypages et 2 pinces crocodiles. Reliez-les. Branchez les fils dans la partie "probe" de votre carte sur les pins "GND" et "Signal".
Accrochez les pinces crocodiles sur le PCB vierge et sur le bout de votre broche.

Sur votre PCB vierge préalablement monté, il y a sans doute au niveau microscopique des discontinuités, ce n'est pas tout a fait lisse, cela empêchera un bon usinage.
Pour contrer ce problème on fera un palpage. 
Allez sur "Auto-Level", cette fonctionnalité vous permettra de faire le palpage. C'est à dire qu'il vous permettra de faire un zéro dynamique. 
Comme ça lorsque vous usinerez l'axe Z s'adaptera aux discontinuités de votre PCB vierge.
C'est pour ça que vous avez fait le branchement précèdent, lorsqu'il y aura contact votre Z arrêtera de descendre. 

Dans "Pre-Run", cliqué sur "Auto-Fill, sélectionné le pas de votre palpage.
Pour avoir une bonne marge, mettez a -1 le "start at" pour l'axe X et l'axe Y, à -1 le "start Probing at" et à 1 le "Max Negative Z".


