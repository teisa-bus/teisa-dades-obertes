# Avisos de TEISA

Avisos vigents publicats a l'apartat [Actualitat](https://www.teisa-bus.com/ca/actualitat) del web de TEISA. La font oficial és el web: si hi ha cap diferència, preval el web.

- **Nom**: `AAAA-MM-DD - Núm. - Títol`. La data és la que mostra el web; el número és el de l'avís al web.
- **Vigent**: afectació temporal en curs o futura, o canvi que encara no ha entrat en vigor. Quan un avís deixa de ser vigent, passa a la carpeta `arxiu/`.
- **Sense PDF**: alguns avisos no tenen PDF al web. En aquest cas només hi ha l'enllaç a l'avís.
- **Data de revisió**: 19/12/2026.
- **Darrer avís revisat al web: núm. 1505.** Els avisos amb un número més alt encara no s'han revisat.

## Avisos estructurats i feed GTFS-Realtime

[alertes.json](alertes.json) recull en format estructurat els avisos vigents que afecten el servei: línies, parades o horaris. No hi van els de tarifes ni d'oficines. A partir d'aquest fitxer, cada 12 hores es genera el feed GTFS-Realtime (*Service Alerts*) <https://teisa-bus.github.io/teisa-dades-obertes/alertes.pb>, del qual els avisos caducats surten sols.

| Camp | Contingut |
| --- | --- |
| `id`, `avis` | Identificador de l'alerta i número de l'avís al web |
| `url` | Pàgina de l'avís al web de TEISA |
| `periodes` | Períodes de vigència (`inici` i `final`, ISO 8601 amb zona horària; `final` buit vol dir fins a nou avís) |
| `causa`, `efecte` | Valors de GTFS-Realtime (per exemple, `CONSTRUCTION` i `STOP_MOVED`) |
| `afecta` | Empresa (`agency_id`), línies (`route_id`) i parades (`stop_id`) del GTFS publicat |
| `titol`, `text` | Resum de l'avís, en català |
| `nota` | Aclariments sobre com s'ha interpretat l'avís; no va al feed |

## Avisos vigents

| Data | Núm. | Títol | Línies | Vigència | Document |
| --- | --- | --- | --- | --- | --- |
| 18/12/2026 | [1505](https://www.teisa-bus.com/ca/actualitat/canviubicacioparadalladodilluns21dedesembre/1/1505) | Canvi ubicació parada Lladó (dilluns 21 de desembre) | L008 | 21/12/2026 | [PDF](<2026-12-18 - 1505 - Canvi ubicació parada Lladó (dilluns 21 de desembre).pdf>) |
| 18/12/2026 | [1504](https://www.teisa-bus.com/ca/actualitat/afectacionsl6tallcxuncladesarriadeterdiumenge20desembre/1/1504) | Afectacions L6 (tall c. Xuncla de Sarrià de Ter) Diumenge 20 desembre | L6 | 20/12/2026, de 08:00 a 13:00 | [PDF](<2026-12-18 - 1504 - Afectacions L6 (tall c. Xuncla de Sarrià de Ter) Diumenge 20 desembre.pdf>) |
| 17/12/2026 | [1503](https://www.teisa-bus.com/ca/actualitat/labatlloriaparadaanullada19desembre/1/1503) | La Batllòria (parada anul·lada 19 desembre) | L067 (expedició Barcelona - Sant Hilari de les 09:30) | 19/12/2026 | [PDF](<2026-12-17 - 1503 - La Batllòria (parada anul·lada 19 desembre).pdf>) |
| 16/12/2026 | [1502](https://www.teisa-bus.com/ca/actualitat/novetatsl6reactivacioparadesplpompeufabraiplmercatdellleo/1/1502) | Novetats L6 (reactivació parades pl. Pompeu Fabra i pl. Mercat del Lleó) | L6 | Des del 21/12/2026 | [PDF](<2026-12-16 - 1502 - Novetats L6 (reactivació parades pl. Pompeu Fabra i pl. Mercat del Lleó).pdf>) |
| 15/12/2026 | [1501](https://www.teisa-bus.com/ca/actualitat/serveisolotestudiantsbarcelonaiuabfestesdenadal/1/1501) | Serveis Olot Estudiants (Barcelona i UAB) FESTES DE NADAL | L009, L010, L015, L027 (serveis d'estudiants) | Fins al 15/01/2027 | [PDF](<2026-12-15 - 1501 - Serveis Olot Estudiants (Barcelona i UAB) FESTES DE NADAL.pdf>) |
| 11/12/2026 | [1500](https://www.teisa-bus.com/ca/actualitat/horarisespecialsdenadal2026/1/1500) | Horaris especials de Nadal 2026 | Diverses (vegeu el PDF) | 25/12/2026, 01/01/2027 i 06/01/2027 | [PDF](<2026-12-11 - 1500 - Horaris especials de Nadal 2026.pdf>) |
| 30/11/2026 | [1486](https://www.teisa-bus.com/ca/actualitat/retardssantceloniobresc35/1/1486) | Retards Sant Celoni (obres C-35) | Línies amb pas per Sant Celoni | Des del 23/11/2026, durant 4 mesos | Sense PDF |
| 30/11/2026 | [1481](https://www.teisa-bus.com/ca/actualitat/novetatstvalor/1/1481) | Novetats T-Valor! | Línies integrades a l'ATM de Girona | Des de l'01/01/2027; validació fins al 31/08/2027 | [PDF](<2026-11-30 - 1481 - Novetats T-Valor!.pdf>) |
| 30/08/2026 | [1424](https://www.teisa-bus.com/ca/actualitat/afectacionsl6obresplpompeufabra/1/1424) | Afectacions L6 (obres pl. Pompeu Fabra) | L6 | Des del 03/08/2026 fins al 20/12/2026 (avís 1502) | [PDF](<2026-08-30 - 1424 - Afectacions L6 (obres pl. Pompeu Fabra).pdf>) |
| 01/06/2026 | [1403](https://www.teisa-bus.com/ca/actualitat/oficinadebarcelonainoperativa/1/1403) | Oficina de Barcelona inoperativa | — | Des del 02/06/2026, fins a nou avís | Sense PDF |
| 10/03/2026 | [1354](https://www.teisa-bus.com/ca/actualitat/paradesanulladesl6direcciocorreus/1/1354) | Parades anul·lades L6 (direcció Correus) | L6 | Des del 23/02/2026, fins a nou avís | [PDF](<2026-03-10 - 1354 - Parades anul·lades L6 (direcció Correus).pdf>) |
