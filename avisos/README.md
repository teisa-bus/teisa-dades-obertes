# Avisos de TEISA

Avisos vigents publicats a l'apartat [Actualitat](https://www.teisa-bus.com/ca/actualitat) del web de TEISA. La font oficial és el web: si hi ha cap diferència, preval el web.

- **Nom**: `AAAA-MM-DD - Núm. - Títol`. La data és la que mostra el web; el número és el de l'avís al web.
- **Vigent**: afectació temporal en curs o futura, o canvi que encara no ha entrat en vigor. Quan un avís deixa de ser vigent, passa a la carpeta `arxiu/`.
- **Sense PDF**: alguns avisos no tenen PDF al web. En aquest cas només hi ha l'enllaç a l'avís.
- **Data de revisió**: 31/12/2026.
- **Darrer avís revisat al web: núm. 1511.** Els avisos amb un número més alt encara no s'han revisat.

## Avisos estructurats i feed GTFS-Realtime

[alertes.json](alertes.json) recull en format estructurat els avisos vigents que afecten el servei: línies, parades o horaris. No hi van els de tarifes ni d'oficines. A partir d'aquest fitxer, tres vegades al dia (a les 10:07, a les 14:07 i a les 18:07, hora de Madrid) es genera el feed GTFS-Realtime (*Service Alerts*) <https://teisa-bus.github.io/teisa-dades-obertes/alertes.pb>, del qual els avisos caducats surten sols.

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
| 31/12/2026 | [1511](https://www.teisa-bus.com/ca/actualitat/cavalcades2027dimarts5degener/1/1511) | CAVALCADES 2027 (dimarts 5 de gener) | Línies amb pas per Anglès, Arbúcies, Cassà de la Selva, Castellfollit de la Roca, la Batllòria, la Cellera de Ter, Santa Cristina d'Aro, Sant Celoni i Sant Hilari Sacalm; L009, L010, L046 (Barcelona); AVE (Figueres); L3, L4, L6, L063, L001 (Girona); L6, L16 (Sarrià de Ter) | 05/01/2027 (franges horàries per municipi; vegeu el PDF) | [PDF](<2026-12-31 - 1511 - CAVALCADES 2027 (dimarts 5 de gener).pdf>) |
| 31/12/2026 | [1510](https://www.teisa-bus.com/ca/actualitat/afectacionsl3cavalcadadereisdesantaeugeniaicangibertdelpla/1/1510) | Afectacions L3 (Cavalcada de Reis de Santa Eugènia i Can Gibert del Pla) | L3 | 03/01/2027 (de 18:15 a 19:30, només sentit Salt) | [PDF](<2026-12-31 - 1510 - Afectacions L3 (Cavalcada de Reis de Santa Eugènia i Can Gibert del Pla).pdf>) |
| 29/12/2026 | [1509](https://www.teisa-bus.com/ca/actualitat/afectacionsbarcelonadijous31dedesembre/1/1509) | Afectacions Barcelona (dijous 31 de desembre) | L009, L010, L046 | 31/12/2026 | [PDF](<2026-12-29 - 1509 - Afectacions Barcelona (dijous 31 de desembre).pdf>) |
| 29/12/2026 | [1508](https://www.teisa-bus.com/ca/actualitat/afectacionsgironadijous31dedesembre/1/1508) | Afectacions Girona (dijous 31 de desembre) | L6, L16, L063, L001 | 31/12/2026 (de 16:00 a 19:00) | [PDF](<2026-12-29 - 1508 - Afectacions Girona (dijous 31 de desembre).pdf>) |
| 24/12/2026 | [1507](https://www.teisa-bus.com/ca/actualitat/augmentserveisdirectesliniagironastfeliudeguixols/1/1507) | Augment serveis directes (línia Girona-St. Feliu de Guíxols) | L011 | Des del 04/01/2027 (de dilluns a divendres feiners) | [PDF](<2026-12-24 - 1507 - Augment serveis directes (línia Girona-St. Feliu de Guíxols).pdf>) |
| 23/12/2026 | [1506](https://www.teisa-bus.com/ca/actualitat/horarisdelrumbus2027/1/1506) | Horaris del RUMBUS 2027 | L080 | Des de l'01/01/2027 | [PDF](<2026-12-23 - 1506 - Horaris del RUMBUS 2027.pdf>) |
| 15/12/2026 | [1501](https://www.teisa-bus.com/ca/actualitat/serveisolotestudiantsbarcelonaiuabfestesdenadal/1/1501) | Serveis Olot Estudiants (Barcelona i UAB) FESTES DE NADAL | L009, L010, L015, L027 (serveis d'estudiants) | Fins al 15/01/2027 | [PDF](<2026-12-15 - 1501 - Serveis Olot Estudiants (Barcelona i UAB) FESTES DE NADAL.pdf>) |
| 11/12/2026 | [1500](https://www.teisa-bus.com/ca/actualitat/horarisespecialsdenadal2026/1/1500) | Horaris especials de Nadal 2026 | Diverses (vegeu el PDF) | 25/12/2026, 01/01/2027 i 06/01/2027 | [PDF](<2026-12-11 - 1500 - Horaris especials de Nadal 2026.pdf>) |
| 30/11/2026 | [1486](https://www.teisa-bus.com/ca/actualitat/retardssantceloniobresc35/1/1486) | Retards Sant Celoni (obres C-35) | Línies amb pas per Sant Celoni | Des del 23/11/2026, durant 4 mesos | Sense PDF |
| 30/11/2026 | [1481](https://www.teisa-bus.com/ca/actualitat/novetatstvalor/1/1481) | Novetats T-Valor! | Línies integrades a l'ATM de Girona | Des de l'01/01/2027; validació fins al 31/08/2027 | [PDF](<2026-11-30 - 1481 - Novetats T-Valor!.pdf>) |
| 01/06/2026 | [1403](https://www.teisa-bus.com/ca/actualitat/oficinadebarcelonainoperativa/1/1403) | Oficina de Barcelona inoperativa | — | Des del 02/06/2026, fins a nou avís | Sense PDF |
| 10/03/2026 | [1354](https://www.teisa-bus.com/ca/actualitat/paradesanulladesl6direcciocorreus/1/1354) | Parades anul·lades L6 (direcció Correus) | L6 | Des del 23/02/2026, fins a nou avís | [PDF](<2026-03-10 - 1354 - Parades anul·lades L6 (direcció Correus).pdf>) |
