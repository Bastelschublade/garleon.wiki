> Das hier gehört eher in den Bereich Karte
> TODO: Aufräumen

Isometrisch, 64x32px, png

Isometrisch bedeutet, dass wir die Welt aus Kacheln zusammenbauen, die "in echt" quadratisch sein sollen, in unserem Fall, aber um 45 Grad gedreht und dann in der Höhe um die Hälfte gestaucht wurden, Dies täuscht eine Perspektive vor. Die Teile werden nach hintenhin nicht kleiner, was bei einem geeignetem Kammerazoom aber nicht weiter auffällig ist.

Wenn wir die Kammera später schwenkbar (4 positionen) machen wollen, müssen wir von vornherein alle Bodentexturen (kein Problem) aber vorallem alle Gebäude etc. aus allen 4 perspektiven darstellen können.

Ein paar einfache Sand/Gras tiles als Beispiel:

![tiles desert grass](https://github.com/sarbot/garleon/blob/master/android/assets/test/tiles_1.png)

Eine Karte kann dann als Text (xml/json/csv) gespeichert werden, wobei jede Zahl einer der Kacheln zugeordnet wrid: Eine 10x10 Map wäre zB:

    8,8,8,8,11,13,8,5,5,8,
    5,5,5,5,11,5,5,11,11,11,
    8,13,5,8,5,9,9,8,8,8,
    8,5,8,8,9,9,11,11,8,7,
    8,5,5,8,9,9,9,11,11,7,
    8,8,5,8,8,8,9,13,9,9,
    8,8,9,5,8,8,9,9,8,7,
    8,13,9,5,8,9,9,8,8,1,
    8,13,8,9,11,5,8,8,8,6,
    9,13,8,13,11,5,8,8,8,8