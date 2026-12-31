# Uporabniške zgodbe

Sistem ima dve vlogi: **stranka**, ki naroča, in **restavracija**, ki objavlja meni in obdela naročilo od sprejema do dostave. Dostavljalec je del restavracije ([ADR-003](adr/0003-dostava-v-restavraciji.md)).

## Stranka

| # | Kot stranka želim … | da … | API |
|---|---|---|---|
| S1 | pregledati restavracije in jih filtrirati po kuhinji | izberem, kje bom naročil | `GET /v1/restavracije` |
| S2 | videti meni restavracije s cenami in razpoložljivostjo | vem, kaj lahko naročim | `GET /v1/restavracije/{id}/jedi` |
| S3 | izbrati jedi in količine ter oddati naročilo z naslovom dostave | restavracija dobi naročilo | `POST /v1/narocila` |
| S4 | videti trenutni status svojega naročila | vem, kdaj bo hrana prišla | `GET /v1/narocila/{id}` |
| S5 | plačati sprejeto naročilo | restavracija ga lahko odda v dostavo | `POST /v1/narocila/{id}/placilo` |
| S6 | preklicati naročilo, dokler še ni plačano | si lahko premislim | `POST /v1/narocila/{id}/preklic` |
| S7 | oceniti dostavljeno naročilo | drugi vedo, kakšna je restavracija | `POST /v1/narocila/{id}/ocena` |

## Restavracija

| # | Kot restavracija želim … | da … | API |
|---|---|---|---|
| R1 | videti naročila svoje restavracije, filtrirana po statusu | vem, kaj moram pripraviti | `GET /v1/narocila?restavracijaId=` |
| R2 | sprejeti ali zavrniti novo naročilo | ne sprejmem naročila, ki ga ne morem izpolniti | `POST /v1/narocila/{id}/sprejem`, `/zavrnitev` |
| R3 | dodati jed v meni | jo stranke lahko naročijo | `POST /v1/restavracije/{id}/jedi` |
| R4 | spremeniti ceno ali razpoložljivost jedi | je meni vedno točen | `PATCH /v1/restavracije/{id}/jedi/{jedId}` |
| R5 | odstraniti jed iz menija | je stranke ne morejo več naročiti | `DELETE /v1/restavracije/{id}/jedi/{jedId}` |
| R6 | označiti, da je naš dostavljalec prevzel plačano naročilo in ko ga je dostavil | stranka vidi, kje je njeno naročilo | `POST /v1/narocila/{id}/prevzem`, `/dostava` |

## Potek naročila

| Status | Kdo ukrepa | Možni naslednji koraki |
|---|---|---|
| CAKA_NA_SPREJEM | restavracija, stranka | sprejem, zavrnitev (R2), preklic (S6) |
| SPREJETO | stranka | plačilo (S5), preklic (S6) |
| PLACANO | restavracija | prevzem (R6) |
| V_DOSTAVI | restavracija | dostava (R6) |
| DOSTAVLJENO | stranka | ocena (S7) |
| ZAVRNJENO, PREKLICANO | — | končno stanje |