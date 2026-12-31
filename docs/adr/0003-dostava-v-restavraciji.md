# ADR-0003: Dostavo izvaja restavracija

Status: sprejeto

Datum: 2026-12-31

## Kontekst

Naročilo po plačilu preide še skozi prevzem (`V_DOSTAVI`) in dostavo (`DOSTAVLJENO`). Nekdo mora ta dva prehoda sprožiti, sicer naročilo nikoli ni dostavljeno in ga stranka ne more oceniti.

Sistem ima dve vlogi, stranko in restavracijo. Dostavljalec v domeni ni opredeljen.

## Odločitev

Dostavljalec je zaposlen v restavraciji, ne pri ponudniku aplikacije. Prevzem in dostavo zato označi restavracija, z istimi pravicami, s katerimi sprejema in zavrača naročila.

Aplikacija posreduje med stranko in restavracijo; za samo dostavo poskrbi restavracija.

## Posledice

- (+) sistem ostane pri dveh vlogah; ni treba nove vloge, zaslonov ali dodeljevanja naročil dostavljalcem
- (+) restavracija vodi naročilo od sprejema do dostave na enem mestu
- (-) dostavljalec nima svojega pogleda; restavracija mora status posodobiti v njegovem imenu
- (-) sistem ne pozna lokacije dostavljalca, zato stranka vidi le status, ne položaja

## Alternative

- **Dostavljalec kot tretja vloga**: lastni seznam plačanih naročil ter gumba za prevzem in dostavo. Zavrnjeno, ker doda vlogo in zaslone, ki ne prinesejo nove poslovne vrednosti.
- **Samodejni prehodi po času**: naročilo po določenem času samo preide v dostavo in dostavljeno. Zavrnjeno, ker status ne bi odražal dejanskega stanja.