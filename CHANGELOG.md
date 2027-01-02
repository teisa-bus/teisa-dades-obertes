# Control de canvis del GTFS

Versions de GTFS Teisa i GTFS Flex Teisa, la més nova a dalt. Cada versió es pot descarregar des de les [releases](https://github.com/teisa-bus/teisa-dades-obertes/releases). La versió és el `feed_version` de `feed_info.txt`.

## 2027_v16 (02/01/2027)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Verda** (Castelló d'Empúries - Empuriabrava): el servei dels dies de classe ja no surt l'1 i el 15 de febrer, el 30 d'abril ni el 3 de maig de 2027, que són dies sense classe.
- **L065** (Girona - Sant Hilari Sacalm): l'expedició de Sant Hilari a Girona de les 19:25 del 6 de gener tenia el sentit (`direction_id`) de l'anada. Ara té el de la tornada. L'hora i les parades no canvien.
- La resta d'horaris, les línies, les parades i els preus no canvien.

## 2027_v15 (31/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Empresa** (`agency.txt`): el nom passa de «Teisa Interurbans» a «TEISA», i l'`agency_id`, de `98` a `1`. Si feu servir l'`agency_id` d'una versió anterior, l'heu d'actualitzar. El feed d'avisos GTFS-Realtime fa servir el codi nou.
- **Bus urbà de Roses** (L1 i L2): preu del bitllet senzill de 2027, 2,00 €, a Fares V1 i a Fares V2.
- **Bus urbà de Castelló d'Empúries** (Groga, Verda i Vermella): preu del bitllet senzill de 2027, 1,20 €, a Fares V1 i a Fares V2.
- **L5** (Vilafant - Figueres): preu del bitllet senzill de 2027, 1,55 €, a Fares V1 i a Fares V2. A Fares V2 també hi ha les targetes de Fisersa que hi valen. Aquestes targetes no es carreguen als busos de TEISA.
- **Família nombrosa**: a les versions Fares V2 hi ha el preu del bitllet amb descompte, un 20% per a la categoria general i un 50% per a l'especial. És a totes les línies, menys als busos urbans.
- **AVE** (Figueres - Estació AVE): a les versions Fares V2 consta que és gratuït per a qui té bitllet de tren.
- Amb aquests preus, totes les línies tenen preu de bitllet senzill. Encara no hi ha les targetes de Roses ni de Castelló d'Empúries.
- Els horaris, les línies, les parades i la resta de preus no canvien.

## 2027_v14 (31/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **SE1** (Caldes de Malavella - Sant Andreu Salou): preu del bitllet senzill de 2027, 1,80 €, a Fares V1 i a Fares V2. Encara no hi ha preus a les línies L1, L2, L5, Groga, Verda i Vermella.
- **Targeta Valor a la L065 i la RP4, i Valor Universitària a la L025, la L032, la L065, la L073, la L076 i la RP4**: a les versions Fares V2 hi ha el preu per viatge dels trajectes que surten de l'àmbit de l'ATM de l'àrea de Girona.
- Els horaris, les línies, les parades i la resta de preus no canvien.

## 2027_v13 (31/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Títols de l'ATM a la L059** (Girona - Banyoles - Olot - Camprodon - Vallter 2000), **la L078** (Bicibus) **i la SE1** (Caldes de Malavella - Sant Andreu Salou): a les versions Fares V2 ja hi ha els preus. La SE1 encara no té preu de bitllet senzill.
- **Targeta Valor a la L025, la L032, la L073 i la L076**: a les versions Fares V2 hi ha el preu per viatge dels trajectes que surten de l'àmbit de l'ATM de l'àrea de Girona.
- Els horaris, les línies, les parades, el bitllet senzill i la resta de targetes no canvien.

## 2027_v12 (31/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **T-€IXBUS** (L028 Girona - Vic - Manresa - Lleida): a les versions Fares V2 hi ha el preu per viatge amb aquesta targeta, segons les tarifes de 2027.
- Els horaris, les línies, les parades, el bitllet senzill i la resta de targetes no canvien.

## 2027_v11 (31/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Tarifes en dues versions**: cada GTFS es publica ara amb Fares V1 i amb Fares V2. Els horaris, les línies i les parades són iguals a totes dues.
  - **Fares V1** (`gtfs-teisa.zip` i `gtfs-flex-teisa.zip`, amb els mateixos enllaços de sempre): el preu del bitllet senzill, a `fare_attributes.txt` i `fare_rules.txt`.
  - **Fares V2** (`gtfs-teisa-fares-v2.zip` i `gtfs-flex-teisa-fares-v2.zip`, nous): el bitllet senzill, les targetes de TEISA, les del bus urbà d'Olot (TPO) i de Girona, i els títols de l'ATM de l'àrea de Girona. Els fitxers són a la carpeta `fares-v2/`.
- **Títols de l'ATM a les línies integrades només en part**: a Fares V2 només tenen preu els trajectes amb l'origen i la destinació dins de l'àmbit de l'ATM de l'àrea de Girona.
- **Preu dels títols de diversos viatges** (T-10, T-50/30, T-10/120…): és el del títol sencer, no el de cada viatge. El nom del títol diu quants viatges o quants dies inclou.
- **Bus urbà d'Olot** (LA, LB, LC i LD): preu del bitllet senzill de 2027, 1,40 €. Encara no hi ha preus a les línies L1, L2, L5, Groga, Verda, Vermella i SE1.

## 2027_v10 (30/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- Preus del bitllet senzill de 2027 a 77 de les 88 línies (`fare_attributes.txt`, `fare_rules.txt` i el camp `zone_id` de `stops.txt`). Encara no hi ha preus a les línies L1, L2, L5, LA, LB, LC, LD, Groga, Verda, Vermella i SE1.
- L015 i L027 (Bellaterra): només s'hi pot viatjar amb origen o destinació a la U.A.B. Ja no hi consten trajectes entre la resta de parades.

## 2027_v9 (30/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **L056 Brunyola - Vilobí (Escola Madrenys)**: deixa de formar part del GTFS. Se'n treuen la línia (`route_id` `L056`), els viatges i les dues parades que només feia servir aquesta línia: «Brunyola - Plaça de Brunyola» (`P0297`) i «Vilobí d'Onyar - Escola Madrenys (direcció Santa Coloma)» (`P0298`).
- **Enllaços als horaris** (`route_url`): 86 línies passen a enllaçar una adreça fixa per línia, `https://teisa-bus.github.io/teisa-dades-obertes/horaris/<codi>.pdf`, on el codi és el `route_short_name` (per exemple, [L001.pdf](https://teisa-bus.github.io/teisa-dades-obertes/horaris/L001.pdf)). Quan canviï un horari, l'adreça serà la mateixa i el PDF serà el nou.
  - L019 Olot - Riudaura i L061 Olot - Sant Privat d'en Bas - Hostalets d'en Bas continuen enllaçant el web de TEISA.
- Els horaris, els calendaris i els identificadors de la resta de línies no canvien.

## 2027_v8 (29/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **L011 Girona - Sant Feliu de Guíxols - S'Agaró**: des del 04/01/2027, quatre expedicions de dilluns a divendres feiners tornen a parar a «Girona - UdG Montilivi» (`P0408`), segons l'[horari publicat](https://www.teisa-bus.com/pdf/pdf_linies18.pdf) el 29/12/2026. Són les de les 14:45 i les 19:45 des de Girona (hi passen a les 14:50 i a les 19:50), la de les 08:00 des de Llagostera (a les 08:30) i la de les 13:55 des de Llagostera Residencial (a les 14:30).
  - En aquestes quatre expedicions també canvien algunes hores de pas entre Girona i Llambilles.
  - La parada només es fa de l'1 de setembre al 30 de juny. Al juliol i a l'agost, les mateixes expedicions circulen sense parar-hi.
  - Els `trip_id` acabats en `8274` d'aquestes expedicions se substitueixen per dos: un d'acabat en `8288` (setembre - juny) i un d'acabat en `8289` (juliol i agost).

## 2027_v7 (24/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Codis de parada** (`stop_id` i `stop_code`): el `stop_id` de les 949 parades passa a ser el codi propi de TEISA, el mateix que `stop_code` (per exemple, `P0200` en lloc de `21054`). Si feu servir els `stop_id` d'una versió anterior, els heu d'actualitzar. El nom i la posició de cada parada no canvien, i serveixen per relacionar els identificadors antics amb els nous. El feed d'avisos GTFS-Realtime fa servir els codis nous.
- **Codis nous**: 506 parades estrenen `stop_code`, del `P0373` al `P0878`. Són les que tenien un codi antic (302), les que no en tenien cap (203) i «Figueres - Rambla (direcció Vilafant)», que compartia el `P0357` amb «Platja d'Aro - Estació d'autobusos». Ara no hi ha cap codi repetit. La resta de `stop_code` no canvien.
- Els horaris, els calendaris i els `route_id` no canvien.

## 2027_v6 (24/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Codis de línia** (`route_id`): el `route_id` de les 89 línies passa a ser el codi propi de TEISA, el mateix que `route_short_name` (per exemple, `L011` en lloc de `1671`). Si feu servir els `route_id` d'una versió anterior, els heu d'actualitzar. Els `stop_id` no canvien. El feed d'avisos GTFS-Realtime fa servir els codis nous.
- **L011 Girona - Sant Feliu de Guíxols - S'Agaró**: horari nou a partir del 04/01/2027, segons l'[avís 1507](https://www.teisa-bus.com/ca/actualitat/augmentserveisdirectesliniagironastfeliudeguixols/1/1507). Fins al 03/01/2027 es manté l'horari anterior.
  - De dilluns a divendres feiners hi ha 16 serveis directes per sentit (abans, 3), amb parada a Girona, Quart, Santa Cristina d'Aro i Sant Feliu de Guíxols, i canvien les hores d'altres expedicions.
  - Els dissabtes, diumenges i festius circulen les mateixes expedicions que abans.
- **Parada nova «Sant Feliu de Guíxols - Vilartagues»** (`26678`, direcció estació, i `26679`, direcció Girona): hi paren la L011 i el Bicibus (L078) des del 04/01/2027, i la L038 al juliol i a l'agost.

## 2027_v5 (23/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Enllaços als horaris** (`route_url`): L026 Olot - Batet, L031 Olot - Oix, L068 Maià de Montcal - Beuda - Besalú i L059 Vallter 2000 enllacen el PDF vigent; abans n'enllaçaven una versió anterior. Els horaris i els calendaris no canvien.

## 2027_v4 (23/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **Contacte del feed**: el correu de contacte (`feed_contact_email`) passa a ser operacions@teisa-bus.com. Els horaris i els calendaris no canvien.

## 2027_v3 (22/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- **L080 Les Preses - Olot - Santa Pau (Rumbus)**: calendari de serveis del 2027, de l'01/01/2027 al 31/12/2027. Les expedicions vermelles circulen del 20 al 29 de març, cada dia del 21 de juny al 31 d'agost, i els caps de setmana i festius indicats de setembre a l'8 de desembre. Sense servei els dies 1 i 6 de gener i 25 i 26 de desembre.
- **L042 Olot - Santa Pau** (i el tram a demanda Santa Pau - Mieres): calendari del 2027 complet, els dies marcats en gris al mateix horari.

## 2027_v2 (16/12/2026)

- **Vigència**: de l'01/11/2026 al 31/12/2027.
- Primera versió publicada en aquest repositori. Canvis respecte de la 2027_v1, del 14/12/2026:
  - **L6, sentit Sarrià**: com que no es pot circular per la pl. Catalunya i les parades de la Pujada de les Pedreres i l'av. Sant Francesc continuen anul·lades, les 110 expedicions passen per la parada nova «Girona - Comissaria Mossos d'Esquadra» (26677). L'hora de pas en aquesta parada és estimada (`timepoint=0`). Les hores publicades no canvien. Avisos 1354 i 1502.
  - **L063 Girona - Sant Gregori**, segons l'horari del 04/12/2026:
    - L'expedició de les 15:30 de Girona (feiners) torna a parar a la Rambla Xavier Cugat a les 15:42 i fa el recorregut habitual.
    - Sentit Girona: la parada del c. Roberto Bolaño passa a l'hora de sortida + 12 minuts (abans, + 11) a les 53 expedicions.
  - **Serveis d'estudiants d'Olot (L009, L010, L015 i L027)**: calendari de Nadal segons l'avís 1501, del 15/12/2026. No circulen entre l'últim servei abans de festes i la data en què es reprenen, tal com indica l'avís.
