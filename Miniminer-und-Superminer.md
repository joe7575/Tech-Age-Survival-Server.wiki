## Miniminer

Miniminer sind Spieler mit zusätzlichen Rechten. Miniminer wird man, wenn man
mehr als

Wer miniminer ist, kann:

- mit `/points <name>` die Punkte eines Spielers abfragen
- mit `/msg_mm <text>` eine Textnachrichten an alle miniminer (und superminer) senden
- mit `/death_pos <name>` die Sterbeposition anderer Spieler abfragen
- mit `/last_died` den Name des Spieler anzeigen lassen, der zuletzt gestorben ist
- mit `/tp <name>` sich zu anderen Spielern teleportieren
- mit `/vote_kick <name>` eine Umfrage starten, ob der angegebene Spieler gekickt werden soll

Superminer sind Spieler mit weiteren, zusätzlichen Rechten. Diese Spieler übernehmen auf dem Server die Rollen der Moderatoren.
Wer superminer ist, kann:

- sich mit `/spawndummy` einen Dummy setzen
- mit `/hide_name` Name über dem eigenen Avatar nicht anzeigen
- mit `/show_name` Name über dem eigenen Avatar wieder anzeigen
- mit `/msg_sm <text>` eine Textnachrichten an alle superminer senden
- mit `/msg_all <text>` eine Textnachrichten an ALLE in roter Schrift senden
- mit `/mute <name>` einen anderen Spieler stumm stellen
- mit `/unmute <name>` das "stumm" wieder wegnehmen
- mit `/lock <name>` einen anderen Spieler in das Loch sperren
- mit `/unlock <name>` wieder aus dem Loch befreien
- mit `/getlocks` abfragen, welche Spieler aktuell im Loch stecken
- mit `/getip <name>` die IP-Adresse des Spielers ausgeben
- mit `/sm_tool` das Superminer Tool zum Inventar hinzufügen (zum Blöcke entfernen)
- mit `/query <such-text>` alle Aktionen für die lokale Sektion anzeigen lassen
- mit `/showinv <name>` das Inventory eines Spielers anzeigen
- mit `/sm_clearinv <name>` das Inventory eines Spielers löschen (das clearinv Kommando gibt es schon)
- mit `/position <name>` die Position eines Spielers ausgeben
- mit `/ta_level <name>` den Techage Level eines Spielers ausgeben
- mit `/get_ui_homepos <name>` die 'unified_inventory' Home-Position eines Spielers ausgeben%0a* mit `/get_homepos <name>` die Home-Position eines Spielers ausgeben%0a* mit `/get_bedpos <name>` die Bett-Position eines Spielers ausgeben%0a* mit `/get_tapos <name>` die TA-Position eines Spielers ausgeben (zuletzt gesetzter Generator)%0a* mit `/tp_ui_homepos <name>` zur 'unified_inventory' Home-Position eines Spielers springen%0a* mit `/tp_homepos <name>` zur Home-Position eines Spielers springen%0a* mit `/tp_bedpos <name>` zur Bett-Position eines Spielers springen%0a* mit `/tp_tapos <name>` zur TA-Position eines Spielers springen%0a* mit `/mod_on` den Moderationsmodus aktivieren%0a* mit `/mod_off` den Moderationsmodus deaktivieren%0a* mit `/elevate_privs <Grund>` seine Rechte erhöhen, falls der Moderationsmodus aktiv ist.%0a* mit `/immortal` sich selbst unverwundbar machen, um bspw. Knochen aus Lava zu fischen (gilt nur für diese eine Sitzung)%0a%0a!!! Moderationsmodus%0a%0aIm Moderationsmodus wird das private Inventar durch ein persönliches Moderations-Inventar ersetzt. Dies gilt für das Haupt-Inventar, das Crafting-Feld und die Kleidung.%0aRüstung und Rucksäcke können aktuell leider nicht ersetzt werden.%0aIm Moderationsmodus kann unter Angabe eines Grundes die eigenen Rechte erhöhen.%0aDadurch erhält man zusätzlich folgende Privilegien:%0a* teleport%0a* bring%0a* noclip%0a* fly%0a* fast%0a* basic_privs%0aSobald man den Moderationsmodus verlässt, verliert man diese Privilegien wieder.%0a%0a!!! Sections%0a%0aDie Mod sections speichert für alle Spieler alle place/dig Aktionen in ein File mit Spielername, Position und Datum.%0aWenn also ein Vorfall war, dass bspw. ein unbekannter Spieler etwas abgebrochen hat, dann müsst ihr zu dieser Stelle gehen. Mit%0a@@/section@@ könnt ihr euch die Section anzeigen lassen und prüfen, ob die Stelle innerhalb der Section liegt. %0aWenn ja, könnt ihr für diese Section alle Spieleraktionen mit @@/query@@ abfragen. %0aWenn zu viele Antworten ausgegeben werden, könnt ihr die Suche einschränken, mit @@/query <name>@@ oder @@/query <position>@@%0a%0aInfo: Die Daten werden bis zu eine Woche gespeichert und danach mit neuen Daten überschrieben.%0a%0aSections sind Blöcke von der Größe 16x16x16, sind aber nicht mit Mapblocks identisch, sondern um 8 Blöcke versetzt. %0aDas bedeutet, dass Sectiongrenzen immer mitten durch einen Mapblock gehen.%0a%0aEs gibt noch weitere Section Kommandos. Alle Kommandos beziehen sich immer auf die Section, in der man gerade steht.%0aEinige Kommandos lassen sich auch auf mehrere Sections anwenden. Dazu muss ein weiterer Parameter angegeben werden:%0a* @@111@@ bedeutet 1x1x1 Blöcke, also genau ein Block. Dieser Parameter kann außer bei @@section_change_owner@@ auch %0a  weggelassen werden.%0a* @@333@@ bedeutet 3x3x3 Blöcke, also der Block, in dem man steht und zusätzlich ein Block in alle Richtungen%0a* @@555@@ bedeutet 5x5x5 Blöcke, also der Block, in dem man steht und zusätzlich zwei Blöcke in alle Richtungen%0a%0a* mit `/section_protect <111/333/555>` die Section(s) für superminer schützen (geht nur als superminer)%0a* mit `/section_delete <111/333/555>` den Schutz der Section(s) löschen (kann nur der owner oder ein superminer)%0a* mit `/section_test <111/333/555>` die Section(s) prüfen, ob sie geschützt ist/sind%0a* mit `/section_change_owner <111/333/555> <name>` den Besitzer der Section(s) ändern (kann nur der owner oder ein superminer)%0a* mit `/section_add_player <name>` einen weiteren Spieler in die Section aufnehmen (kann nur der owner oder ein superminer)%0a* mit `/section_delete_player <name>` einen Spieler aus der Section löschen (kann nur der owner oder ein superminer)%0a* mit `/section_info` anzeigen lassen, ob und für wen die Section geschützt ist%0a* mit `/section_mark` die 4 Ecken der Section mit Wollblöcken markieren (geht nur als superminer)%0a %0a%0a%0a!!! Protection%0a%0aFolgende Änderungen für Superminer existieren:%0a- Das Setzen eines Protection Blocks in einem geschützten Bereich ist für superminer zulässig. Dabei wird aber der Name des Besitzers des geschützten Bereich als "owner" im Block eingetragen und nicht der eigene Name.%0a- Mit dem Admin Tools kann ein Protection Block entfernt und in eine Section umgewandelt werden.%0a%0a%0a%0a!!! TA Level%0a%0aSpieler können einen bestimmten TA Level erreichen, indem sie Blöcke setzen bzw. Maschinen aufbauen. Diesen Level kann man über das Kommando @@/points <name>` bzw. @@/ta_level <name>` für jeden Spieler abrufen.%0aAktuell kann ein Spieler max. 21 Punkte erreichen. Dazu muss er alles aus der Liste unten mindestens einmal aufgebaut haben. %0a%0aHier die Punkte-Liste:%0a%0a* TA1 Melting Pot = 1%0a* TA1 Gravel Sieve = 2%0a* TA2 Steam Engine = 3%0a* TA2 Gravel Rinser = 4%0a* TA2 Quarry = 5%0a* TA2 Electronic Fab = 6%0a* TA3 Power Station = 7%0a* TA3 Industrial Furnace = 8%0a* TA3 Oil Drill Box = 9%0a* TA3 Oil Pumpjack = 10%0a* TA3 Electronic Fab = 11%0a* TA3 Distillation Tower = 12%0a* TA4 Solar System = 13%0a* TA4 Wind Turbine = 14%0a* TA4 Energy Storage = 15%0a* TA4 Electrolyzer/Fuel Cell = 16%0a* TA4 Chemical Reactor = 17%0a* TA4 Lua Display = 18%0a* Hyperloop Elevator = 19%0a* Hyperloop Station = 20%0a%0a* Hat ein Spieler alles bis auf die "Hyperloop Station" aufgebaut, hat er 20 Punkte.%0a* Hätte er nur die "Hyperloop Station" aufgebaut, bekommt er auch 20 Punkte, aber dies ist eher unwahrscheinlich.%0a* Hat er aber die "Hyperloop Station" und einige andere Punkte aus der Liste aufgebaut, bekommt er mehr wie 20 aber weniger wie 21 Punkte. Die 21 Punkte kann er nur erreichen, wenn er alles aus der Liste mindestens einmal aufgebaut hat. Es spielt also keine Rolle, wie oft ein bestimmter Block aufgebaut wurde. %0a%0a%0a!!! Nonew%0a%0aSpieler mit "nonew" privs können:%0a%0a* mit `/nn_state on` den Server für neue Spieler sperren%0a* mit `/nn_state off` den Server für neue Spieler wieder freigeben%0a* Mit `nn_unblockall` kann man nach einer Blockphase alle geblockten Namen wieder löschen%0a* Mit `/nn_list` die Liste der geblockten Spieler ausgeben%0a%0asiehe auch https://github.com/taikedz-mt/nonew%0a%0a!!! Weitere Rechte%0a%0aAlle Moderatoren haben folgende privs:%0a* superminer%0a* mimiminer%0a* nonew%0a* ban%0a* kick%0a* password%0a* hyperloop%0a%0awichtige Seite hierzu: https://wiki.minetest.net/Server_commands%0a

Wichtige Seite hierzu: https://wiki.minetest.net/Server_commands

- mit `/points <name>` die Punkte eines Spielers abfragen
- mit `/points <name>` die Punkte eines Spielers ausgeben

### Protection

Folgende Änderungen für Superminer existieren:

- Das Setzen eines Protection Blocks in einem geschützten Bereich ist für superminer zulässig.
  Dabei wird aber der Name des Besitzers des geschützten Bereich als "owner" im Block eingetragen und nicht der eigene Name.
- Mit dem Admin Tools kann ein Protection Block entfernt und in eine Section umgewandelt werden.

- mit `/immortal` sich selbst unverwundbar machen, um bspw. Knochen aus Lava zu fischen (gilt nur für diese eine Sitzung)

Spieler können einen bestimmten TA Level erreichen, indem sie Blöcke setzen bzw. Maschinen aufbauen.
Diesen Level kann man über das Kommando `/points <name>` bzw. `/ta_level <name>` für jeden Spieler abrufen.

- mit `/mod_on` den Moderationsmodus aktivieren
- mit `/mod_off` den Moderationsmodus deaktivieren
- mit `/elevate_privs <Grund>` seine Rechte erhöhen, falls der Moderationsmodus aktiv ist.

Moderationsmodus

Im Moderationsmodus wird das private Inventar durch ein persönliches Moderations-Inventar ersetzt. Dies gilt für das Haupt-Inventar, das Crafting-Feld und die Kleidung.
Rüstung und Rucksäcke können aktuell leider nicht ersetzt werden.
Im Moderationsmodus kann unter Angabe eines Grundes die eigenen Rechte erhöhen.
Dadurch erhält man zusätzlich folgende Privilegien:

- teleport
- bring
- noclip
- fly
- fast
- basic_privs

Sobald man den Moderationsmodus verlässt, verliert man diese Privilegien wieder.-

 mit `/last_died` den Name des Spieler anzeigen lassen, der zuletzt gestorben ist


### Weitere Rechte

Alle Moderatoren haben folgende privs:

- superminer
- mimiminer
- nonew
- ban
- kick-
- password

wichtige Seite hierzu: http://wiki.minetest.com/wiki/Server_commands

### Nonew


Sections sind Blöcke von der Größe 48x48x48 und umschließen damit 8 Mapblocks mit 8 Blöcken Abstand in alle Richtungen.
Das bedeutet, dass Sectiongrenzen immer mitten durch einen Mapblock gehen.
Einige Kommandos lassen sich auch auf mehrere Sections anwenden. Dazu muss ein weiterer Parameter angegeben werden:

- `111` bedeutet 1x1x1 Blöcke, also genau ein Block. Dieser Parameter kann außer bei `section_change_owner` auch  weggelassen werden.
- `333` bedeutet 3x3x3 Blöcke, also der Block, in dem man steht und zusätzlich ein Block in alle Richtungen
- `555` bedeutet 5x5x5 Blöcke, also der Block, in dem man steht und zusätzlich zwei Blöcke in alle Richtungen

- mit `/section_protect <111/333/555>` die Section(s) für superminer schützen (geht nur als superminer)
- mit `/section_delete <111/333/555>` den Schutz der Section(s) löschen (kann nur der owner oder ein superminer)
- mit `/section_test <111/333/555>` die Section(s) prüfen, ob sie geschützt ist/sind
- mit `/section_change_owner <111/333/555> <name>` den Besitzer der Section(s) ändern (kann nur der owner oder ein superminer)
- mit `/section_add_player <name>` einen weiteren Spieler in die Section aufnehmen (kann nur der owner oder ein superminer)
- mit `/section_delete_player <name>` einen Spieler aus der Section löschen (kann nur der owner oder ein superminer)
- mit `/section_protect` die Section für superminer schützen (geht nur als superminer)
- mit `/section_delete` den Schutz der Section löschen (kann nur der owner oder ein superminer)
- mit `/section_mark` die 4 Ecken der Section mit Wollblöcken markieren (geht nur als superminer)

Die Mod sections speichert für alle Spieler alle place/dig Aktionen in ein File mit Spielername, Position und Datum.
Wenn also ein Vorfall war, dass bspw. ein unbekannter Spieler etwas abgebrochen hat, dann müsst ihr zu dieser Stelle gehen.
Mit `/section` könnt ihr euch die Section anzeigen lassen und prüfen, ob die Stelle innerhalb der Section liegt.
Wenn ja, könnt ihr für diese Section alle Spieleraktionen mit `/query` abfragen.
Wenn zu viele Antworten ausgegeben werden, könnt ihr die Suche einschränken, mit `/query <name>` oder `/query <position>`

Info: Die Daten werden bis zu eine Woche gespeichert und danach mit neuen Daten überschrieben.
Es gibt noch weitere Section Kommandos. Alle Kommandos beziehen sich immer auf die Section, in der man gerade steht.
Alle Section Kommandos beziehen sich immer auf die Position, in der man gerade steht.

Es gibt eine neue Mod, die speichert für alle Spieler alle place/dig Aktionen in ein File mit Spielername, Position und Datum.
Damit die Suche einfacher wird, ist die Karte in Sektionen (sections) aufgeteilt (32x32 Blöcke groß, die Höhe spielt keine Rolle).
Wenn also ein Vorfall war, dass bspw. ein unbekannter Spieler etwas abgebrochen hat, dann müsst ihr zu dieser Stelle gehen.

- mit `/protect_section` die lokale Sektion schützen
- mit `/delete_section` den Schutz der lokalen Sektion löschen
- mit `/section_info` anzeigen lassen, ob die lokale Sektion geschützt ist

- mit `/get_tapos <name>` die TA-Position eines Spielers ausgeben (zuletzt gesetzter Generator)
- mit `/tp_tapos <name>` zur TA-Position eines Spielers springen
- mit `/get_ui_homepos <name>` die 'unified_inventory' Home-Position eines Spielers ausgeben
- mit `/tp_ui_homepos <name>` zur 'unified_inventory' Home-Position eines Spielers springen
- mit `/get_homepos <name>` die Home-Position eines Spielers ausgeben
- mit `/get_bedpos <name>` die Bett-Position eines Spielers ausgeben
- mit `/tp_homepos <name>` zur Home-Position eines Spielers springen
- mit `/tp_bedpos <name>` zur Bett-Position eines Spielers springen
- Mit `/nn_list` die Liste der geblockten Spieler ausgeben
- Mit `nn_unblockall` kann man nach einer Blockphase alle geblockten Namen wieder löschen

siehe auch https://github.com/taikedz-mt/nonew%0a---%0a> %0a> sieh auch https://github.com/taikedz-mt/nonew%0a
- mit `/tp <name>` sich zu anderen Spielern teleportieren (es reichen 1/2 Buchstaben, sofern dies eindeutig ist)

Spieler mit "nonew" privs können:

- mit `/nn_state on` den Server für neue Spieler sperren
- mit `/nn_state off` den Server für neue Spieler wieder freigeben

(siehe auch https://github.com/taikedz-mt/nonew)
- mit `/points <name>` die Punkte eines Spielers ausgeben

- mit `/sm_tool`" das Superminer Tool zum Inventar hinzufügen (zum Blöcke entfernen)
