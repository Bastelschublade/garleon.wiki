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


# Hinzufügen von Kreaturen

Um Kreaturen hinzuzufügen muss in der Ebene "creatureObjects" (Die Ebenen befinden sich rechts, nicht makiert) ein Polygon hinzugefügt werden. Der Mob läuft dann die Eckpunkte des Polygons in zufälliger Reihenfolge ab und wartet eine zufällige Zeit an jeder Ecke, damit die Bewegung spontan Aussieht.

## Schritt für Schritt mit Bild:

![scrennshot](https://github.com/sarbot/garleon/blob/master/upload/createmob.jpg)

1. Mit dem Polygon(Vieleck)-Werkzeug ein Gebiet zeichnen, in dem sich der Mob bewegen darf. 

2. Auf folgendes ist zu achten: Es muss in der richtigen Ebene gezeichnet werden! Das Vieleck muss zwischen 3 und 8 Ecken haben. Es muss vollständig konkav sein wie normale Drei- Vier- und Fünfecke usw. Innenecken wie bei einem Stern führen zu Problemen.

3. Es kann bzw. sollte ein Name für den Mob angelegt werden, der vorerst nur zur Organisation und wiedererkennung dient. Aber ein Name ist erfahrungsgemäß einfacher zuzuordnen und zu merken als eine Zahl.

4. Dem Vieleck werden zusätzliche Eigenschaften gegeben. Mindestens erforderlich sind "level" (ohne " " und klein geschrieben) als Typ kann "int" ausgewählt bleiben, dass bedeutet, dass es sich um eine Zahl handelt (es sollte 1 oder größer eingetragen werden) 

5. und die Eigenschaft "creaturetype" zu der ein "string" also Text gehört. Der Text muss exakt der bezeichnung der Kreatur entsprechen (TODO: vgl. Tabelle / verlinken). zB "goblin".

6. Die Eigenschaft "Drehung" sollte immer auf 0 stehen, da sie vom Spiel ignoriert wird. Wenn sie nicht auf 0 steht, ist der Mob evt. im Spiel woanders als es im Editor aussieht. Die Objekte können durch bewegen der einzelnen Punkte gedreht werden. (TODO: Drehung ins Game implementieren)

7. Um bestehende Kreaturen zu bearbeiten können sie mit dem Objektgreifer Ausgewählt und zB vergrößert oder copy/pasted werden. Mit dem Punktwerkzeug lassen sich die einzelnen Eckpunkte anpassen.