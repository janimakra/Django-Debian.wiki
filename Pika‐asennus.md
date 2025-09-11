# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aimmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla.

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella (`root`) voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `jani` käyttämälläsi tunnuksella.'

```
su -l
```
```
usermod -aG sudo jani
```
Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus
```
sudo apt-get install postgres postgres-contrib
```
```
sudo apt-get install nginx
```
```
sudo apt install git
```
```
sudo apt install python3-pip
```
```
apt install python3-venv
```

## Tietokannan luonti
Aseta postgres-käyttäjän salasana
```
sudo passwd postgres
```
Vaihda käyttäjäksi postgres
```
sudo su postgres
```
Käynnistä SQL-tulkki
```
psql
```

## Repositorion kloonaus

## Virtuaaliympäristön luonti

## Migraatio (Django)

## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

## NGINX-konfiguraatio

