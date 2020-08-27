# Yleinen testausympäristö
Testausympäristö on virtualisoitu Windows 10 työasema. Virtuaalikoneen asetukset on seuraavassa taulukossa:

| Asetus | Arvo |
|---|---|
| VMWare versio | 15.5 |
| Prosesoriytimien määrä | 2 |
| Keskusmuisti | 2 GB |
| Levytila | 60 GB |
| Verkot | NAT 192.168.196.0/24 |

## NAT verkon asetukset
Testauksessa tarvittavat palvelimet käyttävät osoitesarjaan `192.168.196.0/24` kuuluvia osoitteita. NAT-verkon IP-osoite voidaan muuttaa VMWaren `Edit`-valikosta avaamalla `Network Editor`.

![Kuvassa näkyy VMWaren verkkoeditorin dialogi-ikkuna](https://github.com/MikaVainio/Testausharjoitus/blob/master/Docs/Pictures/VirtualNetworkEditor.png)

## Käyttöjärjestelmä
Käyttöjärjestelmänä on Microsoft Windows 10 pro 64 bit käännös 2004. 


Verkon IP-osoitteen vaihtamiseen tarvitaan pääkäyttöoikeudet. Painamalla `Change Settings`-painiketta ikkunaan lisätään osa, jossa osoitesarja ja maski voidaan vaihtaa.

![Kuvassa näkyvät IP-osoite ja verkkopeite](https://github.com/MikaVainio/Testausharjoitus/blob/master/Docs/Pictures/Verkkoasetukset.png)



