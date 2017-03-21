# Game
Diese Klasse enthält Funktionen die das Spiel im technischen Sinne betreffen, zum Beispiel die Auflösung des Fensters, IP adressen, Gamesaves also vieles was über das eigentliche Ingame hinausgeht.
Es existiert (noch) nur ein Objekt dieser Klasse, dass immer weitergegeben wird.
In der Game Klasse gibt es eine Data oder Gamesave Klasse, die alle persistenten Spieler informationen wie Skillung Level usw. enthält, so wie die funktionen zum speichern und laden dieser daten in JSON-Files.

# Creature
Die Creature Klasse ist ein Oberbegriff für Spieler, Gegner, Tiere, NPCs, Dummys usw. 
Jede Creatur hat (mind.) einen max Lebenspunkt, eine Position(x,y), eine Geschw.(x,y) und ein alive(ja/nein) und ist entweder ein player oder ein nonplayer.
Nonplayer haben eine der folgenden Gattungen:

* Humanoid
* Untot
* Tier
* Magisch
* Sonstiges
