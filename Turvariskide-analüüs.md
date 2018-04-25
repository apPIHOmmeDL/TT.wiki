
Testisime oma projekti SQL injectioni eest. 

Koostasime URL'i ja saatsime päringu aadressile: localhost:9000/viewprof/1%20OR%201=1

JPA võtab kogu stringi kui väärtust ning ei lahuta seda erinevateks käsu osadeks.
Kuna sellise id'ga ei ole meil andmebaasis midagi, siis süsteem ei kuva midagi.

Frontendis kasutame Skeleton frameworki, mis võib ka olla turvariskiks aga kuna see on väga populaarne, siis ilmselt on see turvarisk minimaalne.

Me ei kasuta tundmatuid kolmandate osapoolte tarkvara.

Kuna Gitil on automaatneturvalisuse kontroll, mis saadab kohe teavituse kui on tekkinud turvarisk, oleme koheselt informeeritud avastatud turvariskidest.