# Control de canvis del GTFS

Versions de GTFS Teisa i GTFS Flex Teisa, la més nova a dalt. Cada versió es pot descarregar des de les [releases](https://github.com/teisa-bus/teisa-dades-obertes/releases). La versió és el `feed_version` de `feed_info.txt`.

## 2027_v2 (16/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Validació**: validador oficial de GTFS de MobilityData 9.0.0, sense errors. Dona 15 avisos: 10 parades sense expedicions i 5 parades massa properes.
- Primera versió publicada en aquest repositori. Canvis respecte de la 2027_v1, del 14/12/2026:
  - **L6, sentit Sarrià**: com que no es pot circular per la pl. Catalunya i les parades de la Pujada de les Pedreres i l'av. Sant Francesc continuen anul·lades, les 110 expedicions passen per la parada nova «Girona - Comissaria Mossos d'Esquadra» (26677). L'hora de pas en aquesta parada és estimada (`timepoint=0`). Les hores publicades no canvien. Avisos 1354 i 1502.
  - **L063 Girona - Sant Gregori**, segons l'horari del 04/12/2026:
    - L'expedició de les 15:30 de Girona (feiners) torna a parar a la Rambla Xavier Cugat a les 15:42 i fa el recorregut habitual.
    - Sentit Girona: la parada del c. Roberto Bolaño passa a l'hora de sortida + 12 minuts (abans, + 11) a les 53 expedicions.
  - **Serveis d'estudiants d'Olot (L009, L010, L015 i L027)**: calendari de Nadal segons l'avís 1501, del 15/12/2026. No circulen entre l'últim servei abans de festes i la data en què es reprenen, tal com indica l'avís.
