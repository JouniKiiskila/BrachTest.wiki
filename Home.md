# Funktiokirjasto

Kirjaston funktioilla luodaa ja puretaan sanomia.

## Pura_sanoma-funktio

Funktion syntaksi
`def luo_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja):`

* arvot: lista sanomaan kuuluvista mittaustuloksista
* Alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jo
Funktion toiminta

Esimerkkejä funktion käytöstä`def luo_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja):`
```
python
sanoma = luo_sanoma(([3000,4000,5000,0], '<','>','|',127))
   print(sanoma)

<3000|4000|5003|3|122>
```

