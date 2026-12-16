# Dades obertes de TEISA

Horaris programats de les línies de TEISA en format [GTFS](https://gtfs.org), els PDF d'horaris i els avisos que es publiquen al [web de TEISA](https://www.teisa-bus.com).

## Descàrrega del GTFS

Els enllaços següents apunten sempre a la darrera versió:

| Fitxer | Enllaç |
| --- | --- |
| GTFS Teisa | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-teisa.zip> |
| GTFS Flex Teisa | <https://github.com/teisa-bus/teisa-dades-obertes/releases/latest/download/gtfs-flex-teisa.zip> |

- **GTFS Teisa** és el GTFS estàndard. A les expedicions de transport a demanda que funcionen amb una finestra horària, hi consta una hora fixa.
- **GTFS Flex Teisa** conté les mateixes dades, però aquestes expedicions porten la finestra horària de [GTFS-Flex](https://gtfs.org/community/extensions/flex/) (`start_pickup_drop_off_window` i `end_pickup_drop_off_window`).
- Totes dues inclouen les regles de reserva del transport a demanda (`booking_rules.txt`).
- Cada versió és una [release](https://github.com/teisa-bus/teisa-dades-obertes/releases). La seva etiqueta és el `feed_version` de `feed_info.txt`. Les versions anteriors es poden descarregar des de la llista de releases.
- Els canvis de cada versió són al [CHANGELOG.md](CHANGELOG.md).
- Per rebre un avís quan es publiqui una versió nova, feu *Watch → Custom → Releases* en aquest repositori.

## Contingut del repositori

| Carpeta o fitxer | Contingut |
| --- | --- |
| [gtfs/](gtfs/) | Fitxers `.txt` de la darrera versió de GTFS Teisa |
| [gtfs-flex/](gtfs-flex/) | Fitxers `.txt` de la darrera versió de GTFS Flex Teisa |
| [horaris/](horaris/) | PDF d'horaris publicats al web, amb el nom de les línies ([README](horaris/README.md)) |
| [avisos/](avisos/) | Avisos vigents publicats al web ([README](avisos/README.md)) |
| [CHANGELOG.md](CHANGELOG.md) | Canvis de cada versió del GTFS, la més nova a dalt |
| [LICENSE](LICENSE) | Text de la llicència CC BY 4.0 |

## Abast

- El GTFS descriu el servei programat. No inclou les incidències en temps real ni totes les afectacions puntuals, que es publiquen com a avisos.
- La font oficial dels horaris i dels avisos és el web de TEISA. Si hi ha cap diferència, preval el web.

## Llicència

Les dades i els documents d'aquest repositori es publiquen amb la llicència [Creative Commons Reconeixement 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ca). Es poden reutilitzar, també amb finalitats comercials, sempre que se'n citi la font:

> Font: TEISA (Transports Elèctrics Interurbans, SA), amb llicència CC BY 4.0.

La llicència no inclou els logotips ni les marques que apareixen als documents.

## Contacte

teisa-bus@teisa-bus.com
