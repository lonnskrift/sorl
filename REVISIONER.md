# Revisionshistorik

Här beskrivs varje version av Sorl P1: vad som ingår, vad som är testat och vad som ändras till nästa version.

## Rev A – första prototypen

**December 2026**

![3D-modell av Sorl P1 rev A med locket lyft](bilder/sorl-p1-rev-a-3d.png)

![Sorl P1 rev A under test med högtalare och batterihållare](bilder/sorl-p1-rev-a-prototyp.jpg)

**Film:** rev A spelar sorl på batterier. Slå på ljudet.

<!-- Dra in filmen sorl-p1-rev-a-test.mp4 på tomraden nedanför i GitHubs redigerare. -->


Den första versionen av kretskort, kapsling och firmware. Två kretskort är tillverkade och monterade, och kapslingen är 3D-printad.

### Innehåll

- Kretskort med mikrokontroller (RP2350), klass D-förstärkare och strömförsörjning från 3 × AA eller USB-C
- 3D-printad kapsling med plats för kretskort, högtalare och batterihållare
- Firmware med 7 samtidiga röster, 16 volymsteg, diskret läge och batterivakt
- Ljudbibliotek med inspelat svenskt tal från 42 talare, lika många kvinnor som män

### Testat

- Sorl startar och spelar sorl både på batterier och via USB-C.
- Volymknapparna och lysdioden fungerar.
- Firmware kan uppdateras via USB-C.

### Kända brister

- Lysdioden lyser bara rött, eftersom tvåfärgslysdioden är fel ansluten på kretskortet. Lägena visas därför med blinkmönster i stället för färg.
- Batterisladden kläms mellan batterihållaren och kapslingen.
- Skruvhålen kräver en ovanlig skruvlängd (M2 × 18 mm).
- Ljudnivå, maskeringseffekt och batteritid är ännu inte uppmätta.

### Till rev B

- Lysdioden ansluts rätt, så att både rött och grönt fungerar.
- Kapslingen får ett spår för batterisladden och skruvhål för en vanlig skruvlängd.
