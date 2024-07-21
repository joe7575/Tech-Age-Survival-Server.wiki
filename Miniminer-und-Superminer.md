## Miniminer

Miniminer sind Spieler mit zusätzlichen Rechten. Miniminer wird man, wenn man
mehr als 100 Spielpunkte und mehr als 100 Spielstunden erreicht hat.

Wer `miniminer` ist, kann:

- mit `/points <name>` die Punkte eines Spielers abfragen
- mit `/msg_mm <text>` eine Textnachrichten an alle miniminer (und superminer) senden
- mit `/death_pos <name>` die Sterbeposition anderer Spieler abfragen
- mit `/last_died` den Name des Spieler anzeigen lassen, der zuletzt gestorben ist
- mit `/tp <name>` sich zu anderen Spielern teleportieren
- mit `/vote_kick <name>` eine Umfrage starten, ob der angegebene Spieler gekickt werden soll

## Superminer

Superminer sind Spieler mit weiteren, zusätzlichen Rechten. Diese Spieler übernehmen auf dem Server
die Rolle der Moderatoren.

Supermimer/Moderatoren sind:

- sebastian
- Flitzpiepe
- Michael_S
- ds16 (inaktiv)
- Smok (inaktiv)
- Thomas-S (inaktiv)

Wer `superminer` ist, kann:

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
- mit `/getip <name>` die IP-Adresse des Spielers ausgeben (zur Zeit leider wirkungslos, da alle Spieler die gleiche IPv6 Adresse haben)
- mit `/getinfo <name>` Informationen zum Minetestprogramm des Spielers ausgeben
- mit `/sm_tool` das Superminer Tool zum Inventar hinzufügen (zum Blöcke entfernen)
- mit `/query <such-text>` alle Aktionen für die lokale Sektion anzeigen lassen
- mit `/showinv <name>` das Inventory eines Spielers anzeigen
- mit `/sm_clearinv <name>` das Inventory eines Spielers löschen (das clearinv Kommando gibt es schon)
- mit `/position <name>` die Position eines Spielers ausgeben
- mit `/ta_level <name>` den Techage Level eines Spielers ausgeben
- mit `/get_ui_homepos <name>` die 'unified_inventory' Home-Position eines Spielers ausgeben
- mit `/get_homepos <name>` die Home-Position eines Spielers ausgeben
- mit `/get_bedpos <name>` die Bett-Position eines Spielers ausgeben
- mit `/get_tapos <name>` die TA-Position eines Spielers ausgeben (zuletzt gesetzter Generator)
- mit `/tp_ui_homepos <name>` zur 'unified_inventory' Home-Position eines Spielers springen
- mit `/tp_homepos <name>` zur Home-Position eines Spielers springen
- mit `/tp_bedpos <name>` zur Bett-Position eines Spielers springen
- mit `/tp_tapos <name>` zur TA-Position eines Spielers springen
- mit `/mod_on` den Moderationsmodus aktivieren
- mit `/mod_off` den Moderationsmodus deaktivieren
- mit `/elevate_privs <Grund>` seine Rechte erhöhen, falls der Moderationsmodus aktiv ist.
- mit `/immortal` sich selbst unverwundbar machen, um bspw. Knochen aus Lava zu fischen (gilt nur für diese eine Sitzung)
- mit `/ban <name> <grund>` andere Spieler für 365 Tage bannen (nur über Spielername, nicht IP)
- mit `/tempban <name> <grund>` andere Spieler für 24 Std. bannen (nur über Spielername, nicht IP)
- mit `/unban <name>` einen Bann wieder aufheben
- mit `/nonew [on/off]` kann man verhindern, dass neue Spieler den Servers betreten (speziell nach einem Bann sinnvoll)
- mit `/newplayer <name>` kann man einen Spielernamen auf die Liste der neuen Sieler setzen

### Nonew

Mit `/nonew [on/off]` kann man verhindern, dass neue Spieler den Servers betreten können. 

- mit `/nonew on` ist der Server für neue Spieler gesperrt
- mit `/nonew off` ist der Server für neue Spieler wieder offen
- mit `/newplayer <name>` kann man einen Spielernamen auf die Liste der neuen Sieler setzen, der vom Server bei der Registierung akzeptiert wird
- mit `/newplayerlist` werden die Namen der Spieler ausgegeben, die auf der Liste sind, sich aber noch nicht registiert haben.

Wenn beim Betreten des Servers folgende Meldung angezeigt wird, ist der Server für neue Spieler gesperrt (gillt nur für Superminer).

![grafik](https://github.com/user-attachments/assets/d55e3a72-7b88-454b-b17f-d7613911cd00)


### Moderationsmodus

Im Moderationsmodus wird das private Inventar durch ein persönliches Moderations-Inventar ersetzt.
Dies gilt für das Haupt-Inventar, das Crafting-Feld und die Kleidung.
Rüstung und Rucksäcke können aktuell leider nicht ersetzt werden.
Im Moderationsmodus kann unter Angabe eines Grundes die eigenen Rechte erhöhen.
Dadurch erhält man zusätzlich folgende Privilegien:

- teleport
- bring
- noclip
- fly
- fast
- basic_privs

Sobald man den Moderationsmodus verlässt, verliert man diese Privilegien wieder.

### Sections

Die Mod sections speichert für alle Spieler alle place/dig Aktionen in ein File mit Spielername, Position und Datum.
Wenn also ein Vorfall war, dass bspw. ein unbekannter Spieler etwas abgebrochen hat, dann müsst ihr zu dieser Stelle gehen.
Mit `/section` könnt ihr euch die Section anzeigen lassen und prüfen, ob die Stelle innerhalb der Section liegt.
Wenn ja, könnt ihr für diese Section alle Spieleraktionen mit `/query` abfragen.
Wenn zu viele Antworten ausgegeben werden, könnt ihr die Suche einschränken, mit `/query <name>`
oder `/query <position>`

Info: Die Daten werden bis zu eine Woche gespeichert und danach mit neuen Daten überschrieben.

Sections sind Blöcke von der Größe 16x16x16, sind aber nicht mit Mapblocks identisch, sondern um 8 Blöcke versetzt.
Das bedeutet, dass Sectiongrenzen immer mitten durch einen Mapblock gehen. Es gibt noch weitere Section Kommandos.
Alle Kommandos beziehen sich immer auf die Section, in der man gerade steht.

Einige Kommandos lassen sich auch auf mehrere Sections anwenden. Dazu muss ein weiterer Parameter angegeben werden:

- `111` bedeutet 1x1x1 Blöcke, also genau ein Block. Dieser Parameter kann außer bei `section_change_owner` auch
  weggelassen werden.
- `333` bedeutet 3x3x3 Blöcke, also der Block, in dem man steht und zusätzlich ein Block in alle Richtungen
- `555` bedeutet 5x5x5 Blöcke, also der Block, in dem man steht und zusätzlich zwei Blöcke in alle Richtungen

- mit `/section_protect <111/333/555>` die Section(s) für superminer schützen (geht nur als superminer)
- mit `/section_delete <111/333/555>` den Schutz der Section(s) löschen (kann nur der owner oder ein superminer)
- mit `/section_test <111/333/555>` die Section(s) prüfen, ob sie geschützt ist/sind
- mit `/section_change_owner <111/333/555> <name>` den Besitzer der Section(s) ändern (kann nur der owner oder ein superminer)
- mit `/section_add_player <name>` einen weiteren Spieler in die Section aufnehmen (kann nur der owner oder ein superminer)
- mit `/section_delete_player <name>` einen Spieler aus der Section löschen (kann nur der owner oder ein superminer)
- mit `/section_info` anzeigen lassen, ob und für wen die Section geschützt ist
- mit `/section_mark` die 4 Ecken der Section mit Wollblöcken markieren (geht nur als superminer)

### Protection

Folgende Änderungen für Superminer existieren:

- Das Setzen eines Protection Blocks in einem geschützten Bereich ist für superminer zulässig.
  Dabei wird aber der Name des Besitzers des geschützten Bereich als "owner" im Block eingetragen und nicht der eigene Name.
- Mit dem Admin Tools kann ein Protection Block entfernt und in eine Section umgewandelt werden.

### TA Level

Spieler können einen bestimmten TA Level erreichen, indem sie Blöcke setzen bzw. Maschinen aufbauen.
Diesen Level kann man über das Kommando `/ta_level <name>` für jeden Spieler abrufen.
Aktuell kann ein Spieler max. 21 Punkte erreichen. Dazu muss er alles aus der Liste unten mindestens
einmal aufgebaut haben.

Hier die Punkte-Liste:

- TA1 Melting Pot = 1
- TA1 Gravel Sieve = 2
- TA2 Steam Engine = 3
- TA2 Gravel Rinser = 4
- TA2 Quarry = 5
- TA2 Electronic Fab = 6
- TA3 Power Station = 7
- TA3 Industrial Furnace = 8
- TA3 Oil Drill Box = 9
- TA3 Oil Pumpjack = 10
- TA3 Electronic Fab = 11
- TA3 Distillation Tower = 12
- TA4 Solar System = 13
- TA4 Wind Turbine = 14
- TA4 Energy Storage = 15
- TA4 Electrolyzer/Fuel Cell = 16
- TA4 Chemical Reactor = 17
- TA4 Lua Display = 18
- Hyperloop Elevator = 19
- Hyperloop Station = 20

Hat ein Spieler alles bis auf die "Hyperloop Station" aufgebaut, hat er 20 Punkte.
Hätte er nur die "Hyperloop Station" aufgebaut, bekommt er auch 20 Punkte, aber dies ist eher unwahrscheinlich.
Hat er aber die "Hyperloop Station" und einige andere Punkte aus der Liste aufgebaut,
bekommt er mehr wie 20 aber weniger wie 21 Punkte.
Die 21 Punkte kann er nur erreichen, wenn er alles aus der Liste mindestens einmal aufgebaut hat.
Es spielt also keine Rolle, wie oft ein bestimmter Block aufgebaut wurde.

### Weitere Rechte

Alle Moderatoren haben folgende privs:

- superminer
- mimiminer
- kick
- password
- hyperloop

wichtige Seite hierzu: https://wiki.minetest.net/Server_commands

