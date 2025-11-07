# Bahn Service

With this service you can search for departures and connections.

At first you get a greeting message, then the services WRU-id is sent and your WRU-id is requested automatically. (You don't need to confirm. After 1s of no input, it is assumed that the WRU-id is sent completely. So the service is moving on automatically.)
Then you are in the [Main menu](#main-menu).

## Menus
### Main menu
You can select if you want to get a departure board or search for a connection
- a = abfahrtstafel ([departureboard](#Departure-Board))
- v = verbindung suchen ([search for connection](#Search-Connections))
- vo = verbindung suchen mit bestehenden optionen (search for connection reusing set options. (appears after first call of 'v'))
- x = close connection

### Departure Board
You will be asked for:
- the station (Dialog: [station](#Station))
- time (Dialog: [time](#Time))
The service will now load the departure board for this station at the given time.
You will get an output like this:
```
abfahrten von bertoldsbrunnen, freiburg im breisgau
          ab  06.11.2025 14:41 uhr

.zeit....art.linie.....ziel............................steig...i.
14:37 +17  t 4         messe                              2
14:42      t 1         littenweiler                       1
14:42      t 1         landwasser                         6
14:43  +2  t 3         zaehringen                         5
14:44  +2  t 4         vauban                             3
14:45  +4  t 4         messe                              2
14:45  +1  t 3         haid                               7
14:48      t 1         landwasser                         6
14:48      t 1         littenweiler                       1
14:48      t 2         guenterstal                        3
```

After this you will be asked if you want to get printed the legend for the transportation type. This will output this table:
```
 z = zug
 s = s-bahn
 u = u-bahn
 t = tram
 b = bus
 w = schiff
 x = taxi (ast/alt)
 f = flugzeug
' '= unbekannt
```

### Search Connections
You will be asked for:
- the start station (Dialog: [station](#Station))
- the destination station (Dialog: [station](#Station))
- if you search departure or arrival time
- time (Dialog: [time](#Time))

After this you are in the **options menu** where you can set additional options, start the search or just cancel.
- s = abfrage starten ([request connections](request-connections))
- x = zurück zum Hauptmenü (back to [main manu](#Main-menu); not listed as option, but usable.)
- o = print possible search options
- 1..7 = change option no. 1..7
The search options/parameters are:
- 1 = Verkehrsmittel: nah+fern, fern ohne ICE, nur Nahverkehr
- 2 = Optimierung: zeitschnellste, wenige umstiege, kruze Fußwege, "verlässlichste", preisgünstigste
- 3 = Fahrrad: mit/ohne Fahrradmitnahme
- 4 = Gehgeschwindigkeit
  Zahlenwert 25 bis 400:
  - 25: sehr langsam
  - 50: langsam
  - 100: normal
  - 200: schnell
  - 400 sehr schnell
- 5 = Maximale Umstiege (0: Nur Direktverbindungen; 9: entspricht beliebig viele)
- 6 = Zwischenhalt
- 7 = Station als Zwischenhalt vermeiden

#### request connections
This will print you a list of possible connections.
Example:
```
gefundene verbindungen 06.11.2025 ab 15:17

1.) 15:47     - 18:59      /  3h 12min  /  2 umstiege
freiburg hauptbahnhof           -                       koeln hbf
(======== ice 70 ========) f (======== ice 914 ========) f (s19)

2.) 15:56     - 19:05      /  3h  9min  /  0 umstiege
freiburg hauptbahnhof           -                       koeln hbf
(=========================== ice 104 ===========================)
```
The count of found connections vary from time to time.  
After this you get a **connections menu** where you can either get more details for a connection, search for later or earlier connections or just go back to the main menu.
- x = back to [main menu](#Main-menu)
- s = spaeter (search for later connections)*
- f = frueher (search for earlier connections)*
- d_ = detail information about the connection. ("d1" for connection 1, "d5" for connection d5,…)
  After printing details you are back in this menu.

*) Be aware of that this will also print the connections already printed!!! Maybe I can fix this later…
It probably makes more sense to got back to main menu and restart with "vo".

#### connection detail info
Example
```
detailansicht ueber die verbindung (1)
am 06.11.2025
 von 07:45     freiburg, herdern kirche
               (    32min  /  2 umstiege)
nach 08:17     freiburg, lassbergstrasse
= = = = = = = = = = = = = = = = = = = = = = = = = =

07:45     : freiburg, herdern kirche                
     3min :   ruftaxi - okenstrasse
07:48     : freiburg, okenstrasse                   

07:52     : freiburg, okenstrasse                   
     8min :   3 - haid
08:00     : freiburg, bertoldsbrunnen      (bstg. 7)

     2min     fussweg

08:04     : freiburg, bertoldsbrunnen      (bstg. 1)
    13min :   1 - littenweiler
08:17     : freiburg, lassbergstrasse      (bstg. 1)
```

---

## Dialogs
### Station
You will be asked for a station name. The Service will then look for this name. If there is just one matching name, you can go one with this station. If there are multiple stations matching this name, the service will print you max. 10 options, so you can choose your station out of them. In some cases your searched station is not in these (max.) 10 options, then you can reenter a name after entering 'x'.

```
start-station: freiburg hbf
ziel-station: koeln hbf

koeln
 1: hbf
 2: breslauer platz/hbf
 3: dom/hbf
koebenhavn
 4: kopenhagen·hbf
 5: hauptbahnhof (flixbus)
magdeburg
 6: hauptbahnhof/koelner platz

bitte station auswaehlen. (x = neu suchen)
1
```

### Time
Time-inputs can be in form of "dd.mm.yyyy hh:mm" or "hh:mm" or "j" (for now).  
Example:
- 31.12.2025 17:34
- 16:00
- j
