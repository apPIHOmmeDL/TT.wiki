
Testisime oma projekti SQL injectioni eest. 

Koostasime URL'i ja saatsime päringu aadressile: localhost:9000/viewprof/1%20OR%201=1

JPA võtab kogu stringi kui väärtust ning ei lahuta seda erinevateks käsu osadeks.
Kuna sellise id'ga ei ole meil andmebaasis midagi, siis süsteem ei kuva midagi.

Fronendis kasutame Skeleton frameworki, mis võib ka olla turvariskiks aga kuna see on nii populaarne siis ilmselt on see turvarisk minimaalne.

Me ei kasuta tundmatuid kolmanda osapoolte tarkvara.
Gitil on automaatne kontroll ja saadab kohe teavituse kui on tekkinud turvarisk.