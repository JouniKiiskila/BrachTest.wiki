# Funktiokirjasto

Kirjaston funktioilla luodaa ja puretaan sanomia.

## Pura_sanoma-funktio

Funktion syntaksihttps://github.com/JouniKiiskila/BrachTest/wiki/_new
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
Funktio palauttaa merkkijonen, joka koostuu alkumerkistä, arvoista,varmistussummasta ja loppu merkistä

Funktion syntaksi
`def pura_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja):`

* arvot: lista sanomaan kuuluvista mittaustuloksista
* Alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jo

Funktion toiminta

Palauttaa arvolistan, virhekoodin ja tarkistussumman

| Koodi| Virheilmoitus | Syy |
|---|---|---|
0 | Data OK | Sanoma purettu onnistuneesti
1 | Alkumerkki puuttuu | Viestiä ei ole luettu alusta asti
2 | Loppumerkki puuttuu | Viestiä ei ole luettu loppuun asti
3 | Sanoma ei sisällä tarvittavaa dataa, viestissä ainoastaan varmiste | Data, varmistussumma tai erotin puuttuu
4 | Sanoma vahingoittunut, varmistussumma ei täsmää | sanoman sisältö muuttunut siirros aikana


Funktion toiminta

![Vuokaavio funktion toiminnasta](https://github.com/JouniKiiskila/BrachTest/blob/development/docs/pictures/puraSanomaFC.png)

Esimerkki funktion käytöstä

```
python
purettu_sanoma = pura_sanoma(sanoma, '<','>','|',127)
   print(purettu_sanoma)
[['3000', '4000', '5000', '0'], 0, 'Data OK']

```








