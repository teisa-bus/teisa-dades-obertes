# Dades obertes de TEISA

Horaris programats de les línies de TEISA en format [GTFS](https://gtfs.org), i els PDF d'horaris, els avisos, les tarifes i els documents públics que es publiquen al [web de TEISA](https://www.teisa-bus.com).

## Descàrrega del GTFS

Els enllaços següents apunten sempre a la darrera versió:

| Fitxer | Tarifes | Enllaç |
| --- | --- | --- |
| GTFS Teisa | Fares V1 | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-teisa.zip> |
| GTFS Flex Teisa | Fares V1 | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-flex-teisa.zip> |
| GTFS Teisa (Fares V2) | Fares V2 | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-teisa-fares-v2.zip> |
| GTFS Flex Teisa (Fares V2) | Fares V2 | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-flex-teisa-fares-v2.zip> |

- **GTFS Teisa** és el GTFS estàndard. A les expedicions de transport a demanda que funcionen amb una finestra horària, hi consta una hora fixa.
- **GTFS Flex Teisa** conté les mateixes dades, però aquestes expedicions porten la finestra horària de [GTFS-Flex](https://gtfs.org/community/extensions/flex/) (`start_pickup_drop_off_window` i `end_pickup_drop_off_window`).
- **Fares V1** només porta el preu del bitllet senzill. És el format que llegeixen més aplicacions.
- **[Fares V2](https://gtfs.org/community/extensions/fares-v2/)** hi afegeix les targetes de TEISA, els descomptes de família nombrosa, les targetes del bus urbà d'Olot, de Girona i de Figueres (L5), i els títols de l'ATM de l'àrea de Girona. A les línies integrades només en part, els títols de l'ATM només tenen preu als trajectes de dins de l'àmbit. L'import dels títols de diversos viatges és el del títol sencer. Els transbords gratuïts de l'ATM no hi consten.
- Totes inclouen les regles de reserva del transport a demanda (`booking_rules.txt`).
- Cada versió és una [release](https://github.com/teisa-bus/teisa-dades-obertes/releases). La seva etiqueta és el `feed_version` de `feed_info.txt`. Les versions anteriors es poden descarregar des de la llista de releases.
- Els canvis de cada versió són al [CHANGELOG.md](CHANGELOG.md).
- Per rebre un avís quan es publiqui una versió nova, feu *Watch → Custom → Releases* en aquest repositori.

## Avisos de servei (GTFS-Realtime)

Els avisos vigents que afecten el servei (parades anul·lades o traslladades, desviaments, retards, horaris especials…) es publiquen en format [GTFS-Realtime](https://gtfs.org/documentation/realtime/) (*Service Alerts*):

<https://teisa-bus.github.io/teisa-dades-obertes/alertes.pb>

- El feed es regenera tres vegades al dia (a les 10:07, a les 14:07 i a les 18:07, hora de Madrid) a partir de [avisos/alertes.json](avisos/alertes.json). Els avisos caducats en surten sols.
- Els identificadors de línia (`route_id`) i parada (`stop_id`) són els del GTFS publicat.
- Els textos són en català i cada avís enllaça a la seva pàgina del web de TEISA.

## Horari de cada línia (PDF)

L'horari vigent de cada línia té una adreça fixa, amb el codi de la línia (`route_short_name` del GTFS):

`https://teisa-bus.github.io/teisa-dades-obertes/horaris/<codi>.pdf` (per exemple, <https://teisa-bus.github.io/teisa-dades-obertes/horaris/L001.pdf>)

- És l'enllaç que porta el camp `route_url` del GTFS. Quan canvia un horari, l'adreça és la mateixa i el PDF és el nou.
- Si un PDF inclou diverses línies, és a l'adreça de cada una.
- Excepció: L019 i L061 no tenen PDF en aquesta adreça. El seu `route_url` enllaça el web de TEISA.

## Contingut del repositori

| Carpeta o fitxer | Contingut |
| --- | --- |
| [gtfs/](gtfs/) | Fitxers `.txt` de la darrera versió de GTFS Teisa |
| [gtfs-flex/](gtfs-flex/) | Fitxers `.txt` de la darrera versió de GTFS Flex Teisa |
| [fares-v2/](fares-v2/) | Fitxers `.txt` de tarifes de les versions Fares V2. Substitueixen `fare_attributes.txt` i `fare_rules.txt`; la resta de fitxers són els mateixos |
| [horaris/](horaris/) | PDF d'horaris publicats al web, amb el nom de les línies ([README](horaris/README.md)) |
| [avisos/](avisos/) | Avisos vigents publicats al web i `alertes.json`, la font del feed GTFS-Realtime ([README](avisos/README.md)) |
| [tarifes/](tarifes/) | Targetes, abonaments i títols de l'ATM que valen als busos de TEISA, amb preus i condicions ([README](tarifes/README.md)) |
| [documents/](documents/) | Carta de serveis, polítiques, informació per als usuaris i certificats ([README](documents/README.md)) |
| [CHANGELOG.md](CHANGELOG.md) | Canvis de cada versió del GTFS, la més nova a dalt |
| [LICENSE](LICENSE) | Text de la llicència CC BY 4.0 |

## Abast

- El GTFS descriu el servei programat. No inclou les incidències en temps real ni totes les afectacions puntuals, que es publiquen com a avisos.
- La font oficial dels horaris, dels avisos i dels documents és el web de TEISA. Si hi ha cap diferència, preval el web.
- Els preus del bitllet senzill són al GTFS. Les targetes i els abonaments són a [tarifes/](tarifes/), amb les condicions, i a les versions Fares V2 del GTFS; els de l'ATM i els de TMG són d'aquestes entitats, i la font oficial és el seu web.

## Llicència

- **GTFS, horaris, avisos i tarifes**: llicència [Creative Commons Reconeixement 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ca), que trobareu a [LICENSE](LICENSE). Es poden reutilitzar i modificar, també amb finalitats comercials, sempre que se'n citi la font.
- **Carpeta [documents/](documents/)**: llicència [Creative Commons Reconeixement-SenseObraDerivada 4.0 Internacional (CC BY-ND 4.0)](https://creativecommons.org/licenses/by-nd/4.0/deed.ca), que trobareu a [documents/LICENSE](documents/LICENSE). Es poden copiar i redistribuir sense modificar-los i citant la font. Els certificats d'aquesta carpeta en queden fora: els emeten tercers i en conserven els drets.

Per citar la font:

> Font: TEISA (Transports Elèctrics Interurbans, SA).

Cap de les dues llicències no inclou els logotips ni les marques que apareixen als documents.

## Contacte

- Telèfon: 972 20 48 68
- Correu: operacions@teisa-bus.com
