Quicksort on sorteerimisalgoritm, mis töötab jaga-ja-valitse (divide-and-conquer) põhimõttel. Algoritm valib sorteerimata reas ühe elemendi, mida kasutab etalonina (pivot), viib kõik temast väiksemad elemendid ühele ja suuremad teisele poole ning jätkab tööd rekursiivselt, kuni kõik elemendid on sorteeritud.

Quicksort kasutab elementide asukohtade vahetamiseks reas kahte pointerit, mille osutatavad elemendid vahetuvad, kui vasakpoolne on pivotist suurem ja parempoolne on väiksem. Pointerid liiguvad reas järjest üksteise poole.

Kui pointerid kohtuvad, algab sorteerimine uuesti eraldi pivotist vasakul asuva poole peal ning parema poole peal. Lõpus pannakse tekkinud sorteeritud lõigud kokku.

Quicksort on keerulisem ja kiirem kui Bubblesort: kui Bubblesortil kulub n elemendi sorteerimiseks keskmiselt nn võrdlemist, siis Quicksortil kulub keskmiselt n log n võrdlemist.

Meie veebilehel demonstreeritav Quicksorti programm võib harva teha vigu, sorteerides ridu, milles leidub omavahel võrdseid elemente. Nimelt võib selliseid ridu sorteerides juhtuda, et nii pivot kui ka mõlemad pointerid osutavad võrdsetele elementidele.

![](https://scontent-hel3-1.xx.fbcdn.net/v/t1.15752-9/260370963_411959317065893_568597601124158630_n.png?_nc_cat=102&ccb=1-5&_nc_sid=ae9488&_nc_ohc=Kssfls-W2n0AX-OIuZw&_nc_ht=scontent-hel3-1.xx&oh=7c473a9d3cdd29de6ad3d73215af70dd&oe=61D489A8)
Joonis 1. Kaks sorteeritavat rida

Programmi on selliste juhtude tarbeks instrueeritud liigutama just nimelt vasakut pointerit. See aga põhjustab tõrkeid, kui kahe pointeri vahele jäävate elementide seas on pivotist väiksemaid elemente. Kuna programm ei vaatle elemente, mis ei ole pivot ja millele pointerid ei osuta, on võimatu panna teda juhtumipõhiselt otsustama, kumba pointerit sellises olukorras liigutada.

Meie veebilehel on see lahendatud, keelates elementide mitmekordne esinemine sorteeritavas reas.