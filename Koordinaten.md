Es gibt folgende Koordinatensysteme:

//TODO: In der Map werden getTile(4,2) etc. in Map oder Kammerakoordinaten (ggf. mit worldunit faktor (y*2?)) bezeichnet? In Kammerakoordinaten wäre 0,0 ja -1 / schwarz / null

**Mapkoordinaten**: Isometrische Koordinaten in Worldunits.

Jede Kachel der Grundfläche hat eine Koordinaten, dies Koordinatensystem ist aus der Kammeraperspektive nicht Orthogonal! In sich selbst jedoch schon. (Transformationsmatrix für Perspektive). Diese Koordinaten würden auch inagme Angegeben werden und gehen von (0,0) bis (99,99) pro 100x100 Kachel Welt. 

**Kammerakoordinaten**: Orthogonale Koordinaten auf Projektion. In Worldunits.

X und Y mit Auflösung und Worldunits umrechnen. Y Achse stauchen um x ~ y Verhältnis für Bewegungen Koordinaten usw zu haben und beim Rendern umrechnen? Objekte auf der Map werden in dieser

**Screenkoordinaten**: Real angezeigte Pixel unabhängig von der Welt

Existieren in eigener Stage unabhängig von der Welt, werden Für Interface Popups und Menüs, Chat etc. Verwendet. Auflösung und Viewport beachten.