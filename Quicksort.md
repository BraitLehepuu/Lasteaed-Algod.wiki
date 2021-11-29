Quicksort on sorteerimisalgoritm, mis töötab jaga-ja-valitse (divide-and-conquer) põhimõttel. Algoritm valib sorteerimata reas ühe elemendi, mida kasutab etalonina (pivot), viib kõik temast väiksemad elemendid ühele ja suuremad teisele poole ning jätkab tööd rekursiivselt, kuni kõik elemendid on sorteeritud.

Quicksort kasutab elementide asukohtade vahetamiseks reas kahte pointerit, mille osutatavad elemendid vahetuvad, kui vasakpoolne on pivotist suurem ja parempoolne on väiksem. Pointerid liiguvad reas järjest üksteise poole.

Kui pointerid kohtuvad, algab sorteerimine uuesti eraldi pivotist vasakul asuva poole peal ning parema poole peal. Lõpus pannakse tekkinud sorteeritud lõigud kokku.

Quicksort on keerulisem ja kiirem kui Bubblesort: kui Bubblesortil kulub n elemendi sorteerimiseks keskmiselt nn võrdlemist, siis Quicksortil kulub keskmiselt n log n võrdlemist.