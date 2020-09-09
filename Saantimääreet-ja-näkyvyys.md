# Näkyvyys
Muuttujien ja metodien käyttöä sovelluksen eri osissa säädellään saantimääreiden (Access Modifier) avulla. Yhdessä nimiavaruuksien (Name Space) kanssa hallitaan koodin osien näkyvyyttä ja nimien uudelleen käyttöä.

## Saantimääreet

| Määre | Käyttöalue |
|---|---|
| public | Muuttujaa tai metodia voi käyttää koko sovelluksessa |
| private | Muuttujaa tai metodia voi käyttää ainoastaa sen lohkon sisällä, jossa se on määritelty |
| protected | Muuttujaa tai metodia voi käyttää luokan tai sen ominaisuudet perivän luokan sisällä |
| internal | Muuttujaa tai metodia voi käyttää vain saman assemblyn (exe- tai dll-tiedosto) sisällä |
