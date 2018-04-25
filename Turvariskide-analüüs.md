
Testisime oma projekti  SQL injectioni eest. Koostasime URL'i  jasaatsime päringu aadressile: localhost:9000/viewprof/1%20OR%201=1
JPA võtab kogu URL ja kontrollib seda kui id'd.
Kuna sellise id'ga ei ole meil andmebaasis midagi, siis süsteem ei kuva midagi, näitab ainult vormi.