128x128px oder 256x256px blöcke in spritesheets normalerweise 8 fache animationen oft verschiedene layer für equip variation farbe etc...

Wir brauchen jedes Model aus 8 Perspektiven, im Allgemeinen haben wir 4 Moves die jede Kreatur können sollte: 
* Stehen (idle) (4-12)
* Laufen (8)
* Angreifen (4-12) 
* Sterben (4-12)

Da Laufen eine recht häufige Animation ist, wäre es schön, wenn sie flüssig ist, außerdem wird davon nur eine Variation gebraucht, deshalb nehmen wir dafür 8 statt 4 Frames. 
Für die anderen Animationen reichen in der Regel 4 Frames, mit je nach Kreatur bis zu 3 Variationen oder zusätzlicher Moves für bestimmte Kreaturen (sitzender hund zb). Alle Frames mal 8 da kommt man schnell auf 150 Bilder für ein Model. Ich versuche Spritesheets mit passender Auflösung zu finden und immer eine Datei für alle Frames eines Models zu erstellen, damit es übersichtlich bleibt. 

Das Pferdemodel lässt sich wegen der Größe im Spritesheet relativ gut erkennen:

![SpriteSheet Horse](https://github.com/sarbot/garleon/blob/master/android/assets/test/horse.png)

