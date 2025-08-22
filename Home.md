# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavass kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:


![alt](https://github.com/TiViOpetus/Django-Debian/raw/main/docs/Pictures/periaatekaavio.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille että lähiverkon ja langattoman lähiverkon verkon käyttäjille. Django-sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustapalvelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-PostgreSQL-liikenne voidaan jättää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.

## NGINX
NGINX (Engine X) on Web- ja välityspalvelin (reverse proxy), jolla voidaan suojata varsinaisia web-palvelimia hyökkäyksiltä tai tehdä kuormituksen tasausta (load balancing). [Esimerkki NGINX-palvelimen käyttämisestä edustapalvelimena](https://github.com/TiViOpetus/Jtuki/wiki/NGINX-palvelin).

## Gunicorn
Gunicorn (Green Unicorn) on **WSGI**-palvelin (Web Server Gateway Interface), jonka tehtävänä on ottaa selaimen tai edustapalvelimen sille lähettämät HTTP- tai HTTPS-sanomat ja muuntaa ne Django-sovelluksen ymmärtämiksi funktioiksi. Django luo tätä tarkoitusta varten tiedoston, joka sisältää tarvittavat funktiot. Palvelinta ei kannata käyttää suoraan tuotantopalvelimena, koska siinä ei ole riittävää suojausta.

## Django
Django on Python-pohjainen kehitysympäristö Web-sovellusten tekemiseen. Django-sovellusta voi ajaa ilman erillistä web-palvelinta. Sovelluskehitysvaiheessa palvelin käynnistetään komennolla `python manage.py runserver`. Sovelluskehityspalvelinta ei saa käyttää tuotantotarkoituksiin, se on vain testaamista ja debuggaamista varten.

## PostgreSQL
PostgreSQL on relaatio- ja tapahtumankäsittelytietokantapalvelin, joka tukee useita eri ohjelmointikieliä. Se toimii useiden eri sovellusten tietovarastona ja siihen on saatavilla monia laajennuksia, kuten **PostGIS**, joka on yleisin paikkatietojen käsittelyyn käytetty työkalu.

Pages 8
Find a page…
[Home](https://github.com/TiViOpetus/Django-Debian/wiki)
[1. Debian](https://github.com/TiViOpetus/Django-Debian/wiki/1.-Debian)
[2. PostgreSQL](https://github.com/TiViOpetus/Django-Debian/wiki/2.-PostgreSQL)
[3. NGINX](https://github.com/TiViOpetus/Django-Debian/wiki/3.-NGINX)
[4. Python ympäristö](https://github.com/TiViOpetus/Django-Debian/wiki/4.-Python-ymp%C3%A4rist%C3%B6)
[5. Django](https://github.com/TiViOpetus/Django-Debian/wiki/5.-Django)
[6. Gunicorn](https://github.com/TiViOpetus/Django-Debian/wiki/6.-Gunicorn)
[7. Sovelluksen suojaaminen](https://github.com/TiViOpetus/Django-Debian/wiki/7.-Sovelluksen-suojaaminen)
Clone this wiki locally
https://github.com/TiViOpetus/Django-Debian.wiki.git
Footer
