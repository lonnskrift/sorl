# Sorl P1

![3D-modell av Sorl P1, första prototypen](bilder/sorl-p1-rev-a-3d.png)

Sorl P1 försvårar obehörig avlyssning och överhörning genom att maskera tal med ett sorl av röster. Den ryms i fickan, drivs med batterier och saknar radio, mikrofon och nätverk.

En produkt från [Lönnskrift](https://lonnskrift.se).

> **Status:** Under utveckling. Sorl P1 är inte CE-märkt och säljs inte ännu.

## Så fungerar den

Sorl spelar upp flera röster som pratar i mun på varandra, i slumpmässig ordning och med pauser som i ett vanligt samtal. Sorlet har samma frekvensinnehåll som tal och gör det svårt att följa en enskild röst. Därför maskerar det tal effektivare än till exempel vitt brus vid samma ljudnivå.

Ljudet skapas i enheten. Ingenting spelas in och ingenting skickas någonstans.

## Passar för

- Ledningsgrupps-, styrelse- och krisledningsmöten
- Förhandlingar och känsliga personalsamtal
- Möten på resa, i hotellrum och i tillfälliga lokaler

## Det här försvårar Sorl

- Avlyssning via mikrofoner nära Sorl, till exempel i telefoner, datorer och smarta högtalare på mötesbordet.
- Överhörning till angränsande rum, korridorer och öppna kontorsytor.

## Det här skyddar Sorl inte mot

- Mikrofoner som sitter närmare den som pratar än Sorl gör, till exempel en inspelare som någon bär på sig.
- Avancerad avlyssning med flera mikrofoner och signalbehandling, som delvis kan skilja sorlet från samtalet.
- Läppläsning, insyn i skärmar och anteckningar, och deltagare som för vidare vad som sägs.

Sorl ersätter inte de skyddsåtgärder som gäller för säkerhetsskyddsklassificerade uppgifter. Lämna telefoner och andra uppkopplade enheter utanför rummet när sådana uppgifter ska diskuteras.

## Användning

1. Sätt i tre AA-batterier, eller driv Sorl via USB-C.
2. Slå på med skjutomkopplaren. Lysdioden blinkar grönt och sorlet börjar.
3. Placera Sorl närmare mikrofonerna än de som pratar, till exempel mitt bland telefonerna på bordet.
4. Höj volymen tills samtalet är svårt att uppfatta en bit bort men fortfarande går att föra.

### Knappar

| Gör så här | Det här händer |
|---|---|
| Tryck på VOL+ eller VOL− | Volymen ändras ett steg. Ett rött blink betyder att du har nått lägsta eller högsta läget. |
| Håll VOL+ eller VOL− intryckt | Volymen ändras steg för steg tills du släpper. |
| Håll båda knapparna i två sekunder | Diskret läge: lysdioden släcks. Gör samma sak igen för att tända den. |
| Håll VOL− när du slår på | Antalet röster ökar ett steg: 5, 6, 7, 8 och sedan 5 igen. Lysdioden blinkar det nya antalet. |

Inställningarna sparas automatiskt och finns kvar nästa gång du slår på Sorl.

### Lysdioden

| Lysdioden | Betyder |
|---|---|
| Kort grönt blink var fjärde sekund | Sorl är igång. |
| Kort rött blink var fjärde sekund | Batterierna börjar ta slut. |
| Rött blinkande och inget ljud | Batterierna är slut. Visas även i diskret läge. |

## Teknisk data

| Egenskap | Värde |
|---|---|
| Maskering | 5–8 samtidiga röster med svenskt tal, 7 som standard |
| Volym | 16 steg om 2,5 dB |
| Högtalare | 36 mm, 1 W |
| Strömförsörjning | 3 × AA eller USB-C (USB laddar inte batterierna) |
| Radio, mikrofon och nätverk | Saknas |
| Lagrad data | Endast inställningar |
| Mikrokontroller | Raspberry Pi RP2350 |

Ljudnivå och batteritid mäts under betatestet och läggs till här.

## Säkerhet

- Sorl saknar radio, mikrofon och nätverk och kan därför inte spela in eller skicka vidare något som sägs i rummet.
- USB-C används för ström och för att uppdatera firmware. När Sorl är igång syns den inte som någon USB-enhet i datorn.
- Det enda som sparas i enheten är volym, antal röster och om lysdioden är tänd.
- Prototypen tar i dag emot osignerad firmware via USB.

### Rapportera sårbarheter

Har du hittat en säkerhetsbrist? Rapportera den privat via fliken **Security** → **Report a vulnerability** här på GitHub. Skriv inte om den i ett öppet ärende.

## Det här publiceras inte

Kretsschema, källkod och ljudbibliotek publiceras inte. Ljudbiblioteket är viktigast att skydda: den som vet exakt vilka ljud som spelas kan i princip räkna bort dem ur en inspelning.

## Utveckling

- [x] Första prototypen framtagen: kretskort, kapsling och firmware
- [x] Första ljudbiblioteket med svenskt tal
- [ ] Test av prototypen (pågår)
- [ ] Förbättrad prototyp inför betatestet
- [ ] Mätning av ljudnivå, maskeringseffekt och batteritid
- [ ] Betatest
- [ ] Signerad firmware som enheten kontrollerar vid varje start, så att bara firmware från Lönnskrift kan köras
- [ ] EMC-provning och CE-märkning
- [ ] Försäljningsstart

## Revisioner

| Revision | Datum | Status |
|---|---|---|
| Rev A | December 2026 | Första prototypen. Fungerar och testas. |

Vad varje revision innehåller, vad som är testat och kända brister finns i [REVISIONER.md](REVISIONER.md).

## Kontakt

Vill du testa Sorl eller veta mer? Hör av dig via [lonnskrift.se](https://lonnskrift.se).

## Tack

Tack till Fab Lab Halmstad vid Högskolan i Halmstad för hjälpen med att 3D-printa prototypens kapsling.

## Rättigheter

© 2026 Lönnskrift. Alla rättigheter förbehållna. Innehållet får läsas men inte kopieras eller återanvändas utan skriftligt tillstånd.
