Ein NPC hat zunächst folgende grundlegende Eigenschaften um ihn erstellen zu können:

* Name
* Fraktion
* Gunst (pro spieler)
* Position (x,y)
* Blickrichtung (oder Bewegungsmuster)
* ggf. Kampfstats/lvl


# Dialoge
Dann müssen wir uns noch ein gutes Konzept zum schreiben der Dialoge überlegen. Dabei müssen natürlich verschiedene Antworten die das Gespräch verschieden weiterleiten möglich sein. Jede Antwortmögl. kann ein mindestlevel an Gunst oder anderer Eigenschaften als vorraussetzung fordern. Auch sollten aktive antworten (bestechen / bedrohen etc) möglich sein die entsprechend kenntlich gemacht werden sollten. Neben der Gunst sollten auch spieler ruf/ges level sowie der relative ruf für eine fraktion abgefragt werden können, sodass Texte und Antwortmöglichkeiten auch Ruf und Stufen abhängig sein können.  


# NPC Erstellen
Ein paar Möglichkeiten zur NPC Entwicklung:
1. NPC's hardcoden. Dass bedeutet, ich programmiere jeden NPC's einzeln, bzw. passe bereits erstellte NPC's an.
2. NPC files. Wir überlegen uns eine Struktur mithilfe dessen wir NPC's als textdateien schreiben können, die automatisch ausgelesen und ins spiel eingebaut werden können. Damit stünde jedem frei auch selbstständig weitere NPC's zu erstellen, die auf Knopfdruck ins Spiel befördert werden können. (Erfordert allerdings mehr Programmieraufwand)
3. Möglichkeit ein extra NPC und Monster Editor in vorm einer Website/programm/app das erfordert für mich natürlich am meisten arbeit, würde ich mich aber drum bemühen, wenn WIRKLICH ERNSTHAFTES interesse da ist, damit auch zu arbeiten. Wenn ich die NPCs alle selbst erstelle, brauche ich dafür kein Programm.


Ich denke da wir alle nur begrenzt zeit haben, wäre sich mit Option2 in der Mitte zu treffen Irgendwie am Sinnigsten. 
Wenn ich einen Npc und die Dialoge entworfen, erstellt und programmiert habe, werde ich versuchen mal so ein Beispiel umzusetzen:

![Dialog Diagramm](https://github.com/sarbot/garleon/blob/master/upload/dialog.png)


Das könnte in XML so aussehen:

    <npc id='1' name='Dummer Dummy' texture='bewohner1'>

      <dialog id='1'>
        <text>
          Wilkommen, #name, Was kann ich für euch tun?
        </text>
        <option next='2'>
          Ich möchte Handeln.
        </option>
        <option contidtion='catunnamed' next='3'>
          Was gibt es so neues in der Stadt?
        </option>
      </dialog>

      <dialog id='2' type='trade'>
        <store>
          <item id='99'>
          <item id='25'>
        </store>
        <option action='quit' next='0'>
          Bis zum nächstenmal.
        </option>
      </dialog>

      <dialog id='3'>
        <text>
          Meine Katze Ulla hat Junge bekommen. Man sind die süß, habt ihr eine Idee, wie ich eins der Jungen nennen soll?
        </text>
        <option action='nameCat' var='Hauke' next='4'>
          Hauke wäre ein schöner Name.
        </option>
        <option action='nameCat' var='Jimmy' next='4'>
          Wie wäre es mit Jimmy.
        </option>
        <option action='nameCat' var='Dieter' next='4'>
          Ich würde die Katze Dieter nennen.
        </option>
      </dialog>

      <dialog id='4'>
        <text>
          Danke so werde ich meine Katze nennen!
        <text>
        <options next='1'>
           Kein Problem, aber eine Sache wäre da noch...
        </options>
        <options action='quit' next='0'>
           Nicht der Rede Wert. Bis Bald.
        </option>
      </dialog>

    </npc>
