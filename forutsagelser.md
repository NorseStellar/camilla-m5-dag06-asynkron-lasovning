# Förutsägelser: asynkron kod

Regler:

1. Titta på snutten i `snuttar/sNN.js` (eller på sidan `index.html`). **Kör den inte än.**
2. Skriv din gissning i tabellen: utskrifterna i den ordning du tror att de kommer, separerade med `|`.
3. Kör snutten (knappen _Kör_). Skriv vad som faktiskt skrevs ut.
4. Hade du rätt? Skriv en regel med egna ord för varje snutt du gissade fel på.

| Snutt | Min gissning (i ordning) | Faktisk utskrift | Rätt? | Min regel om jag hade fel |
| | | | | |
| 1 | 1: Beställer kaffe| 2: Läser tidningen| | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |

Snutt 1
1: Beställer kaffe
2: Läser tidningen
3: Kaffet är klart

Snutt 2
A
C
B

Snutt 3
start
noll
kort
lång

Snutt 4
inuti promise
efter
then: klart

Snutt 5
sync
promise
timeout

Snutt 6
först?
6
7

Snutt 7
fel: slut på mjölk
städar

Snutt 8
Beställer
sätter mig
bullen klar
kaffet klart

Snutt 9
väntar på båda
["kaffe" "bulle"]
trodde: bulle kaffe

Snutt 10
1
6
3
2
4
5

Snutt 11
c
ab

## Tre meningar med egna ord

1. JavaScript väntar inte på `setTimeout`, utan kör den vanliga koden först - då den är klar körs callbacken då timern är slut.
2. En promise har tre tillstånd: pending, fulfilled, rejected,
3. `then` körs alltid om ett promise är fulfilled.
