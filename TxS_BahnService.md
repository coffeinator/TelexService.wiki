# Bahn Service

With this service you can search for departures and connections.

At first you get a greeting message, then the own WRU-id is send and your WRU-id is requested automatically. (You don't need to confirm. After 1s of no input, it is assumed that the WRU-id is sent. So the service is moving on automatically.)
Then you are in the [Main menu](#main-menu).

## Menus
### Main menu
You can select if you want to get a departure board or search for a connection
- a = abfahrtstafel ([departureboard](#Departure-board))
- v = verbindung suchen (search for connection)
- vo = verbindung suchen mit bestehenden optionen (search for connection reusing set options. (appears after first call of 'v'))
- x = close connection

### Departure board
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
