Eine kleine Anleitung zur Bearbeitung der Karte(n):

# Verständnis

# Installation von Tiled
Ein Mapeditor, OpenSource super easy zu benutzen, gibts für alle Systeme einfach [hier runterladen](http://www.mapeditor.org/) installieren und starten.

# Bearbeiten der aktuellen Karte
Die aktuelle Karte ist die, die hier im "Repository" hochgeladen ist. Um sie runterzuladen, einfach oben statt "Wiki" den Reiter <>Code öffnen und in den Ordner "android/assets/maps" navigieren und die base.tmx Datei herunterladen. Außerdem müssen die "TileSprites" also die Kacheln für die verschiedenen Landschaften, die verwendet werden/ werden sollen aus dem Ordner android/assets/tiles heruntergeladen werden. 

Jetzt kann die base.tmx geöffnet werden, wenn die base.tmx im ordner "maps" und die tiles dazu (ohne sie umzubenennen) im ordner "tiles" sind also so wie im Repo, dann sollte die Kacheltabelle direkt mit geladen werden, und die Kacheln können per Drag'nDrop bzw. mit dem Stempelwerkzeug plaziert werden. 

Jetzt muss nurnoch beachtet werden, welche Kacheln auf welche Ebenen gehören, da sie unterschiedlich mit dem Spieler und der Kamera interagieren können. Da Grafische Objekte (keine interaktion mit Spieler) zB bäume etc, teilweise Transparent sind, muss dahinter natürlich noch die normale Landschaft sein. 

Für die Bodentexturen, gibt es die baseMap, falls mal mehrere Texturen übereinander liegen sollen/müssen, gibt es noch die baseMapTop und baseMapBot. Im wesentlichen liegen die Objekte wie Bäume Häuser Amboss Brücken Gräser etc, über der Landschaft in der Ebene mapObjects. Es ist wichtig, die Ebenen, nicht umzubenennen, da ich vom Code auf die namen und eigenschaften der Ebenen zugreifen muss.

Außerdem gibt es noch die forbiddenArea Ebene, da kann einfach irgendein Tile hineingemalt werden (ich nehm immer Wasser), dann werde ich es so programmieren, dass der spieler an der Kante stehenbleibt, also die Kacheln nicht betreten kann. Aufgrund der Perspektive und Form der Kacheln ist der verbotene Bereich nur bei sehr niedrigen Objekten auch gleich den Kacheln um es darzustellen (!). Tipp blende andere ebenen mit dem Häckchen aus, um zu sehen wo du gerade malst und ob alles richtig ist.


Ist die Karte fertig bearbietet, kann sie (evt. kP ob das auch von anderen accs geht) in den Ordner maps hochgeladen werden (bitte entweder ein backup von der bestehenden online lassen, oder die neue map umbenennen. Erst wenn die Karte getestet wurde, sollte die alte gelöscht werden, da das Game mit verbuggter Karte abstürzt.

# Erstellen einer neuen Karte

Zum erstellen einer neuen Karte kann am einfachsten die aktuelle Karte (im gleichen Verzeichnis) unter einem anderem Namen gespeichert werden. Im sourcecode muss dann in der Datei screens/PlayScreen.java der alte Dateiname gefunden (base.tmx oder so) und durch den neuen Namen ersetzt werden. 
Ansonsten kann auch einfach die komplette Karte lokal gelöscht und neu gestaltet werden, solange die Version nicht ins Repo geladen wird, was glaub ich außer mir eh keiner tut ;)

Später könnte ich eine Basiskarte erstellen sozusagen ein leeres Feld mit allen Voreinstellungen damit man daraus direkt losbasteln kann. Aber solange keiner Karten gestaltet sehe ich noch keinen Grund dazu.

