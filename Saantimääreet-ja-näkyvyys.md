# Näkyvyys
Muuttujien ja metodien käyttöä sovelluksen eri osissa säädellään saantimääreiden (Access Modifier) avulla. Yhdessä nimiavaruuksien (Name Space) kanssa hallitaan koodin osien näkyvyyttä ja nimien uudelleen käyttöä.

## Saantimääreet

| Määre | Käyttöalue |
|---|---|
| public | Muuttujaa tai metodia voi käyttää koko sovelluksessa |
| private | Muuttujaa tai metodia voi käyttää ainoastaa sen lohkon sisällä, jossa se on määritelty |
| protected | Muuttujaa tai metodia voi käyttää luokan tai sen ominaisuudet perivän luokan sisällä |
| internal | Muuttujaa tai metodia voi käyttää vain saman assemblyn (exe- tai dll-tiedosto) sisällä |
| protected internal | Muuttujaa tai metodia voi käyttää samassa assemblyssä tai perivän luokan sisällä |
| private protected | Muuttujaa tai metodia voi käyttää ainostaan luokan tai perivän luokan sisällä |

## Nimiavaruudet
Nimiavaruuksilla hallitaan komponenttien, erityisesti luokkien näkyvyyttä. Komponentit voidaan määritellä eri tiedostoissa. Jos komponentti kuuluu samaan nimiavaruuteen, siihen voidaan viitata suoraan. Jos käytetään eri nimiavaruutta, se pitää sisällyttää komponentin "polkuun" tai käyttää `using`-määrettä
