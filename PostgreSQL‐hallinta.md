# Hallinnan mahdollistaminen
Jotta pääkäyttäjät pääsevät hallitsemaan PostgreSQL-palvelinta verkkoyhteyden kautta ilman SSH-tunnelointia, on aktivoitava verkkokortti kuuntelemaan TCP-porttia `5432` ja sallittava yhteydet VMWare NAT -verkon IP-osoitteista. Tämä edellyttää muutoksia `postgresql.conf` ja `pg_hba.conf` tiedostoihin. Ne löytyvät `/etc/postgresql/17/main`-hakemistosta. Muokkaaminen vaatii pääkäyttöoikeudet.

## postgresql.conf

Tiedostoon lisätään rivi `listen_addresses` otsikon Connections and authentication alle:

```
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'          # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
#reserved_connections = 0               # (change requires restart)
```

## pg_hba.conf

Tiedostoon lisätään seuraavat rivit sallimaan tietokantojen käyttö ja replikointi oman lähiverkon `192.168.196.0/24` osoitteista:
```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv4 intranet
host    all             all             192.168.196.0/24        scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             192.168.196.0/24        scram-sha-256
host    replication     all             ::1/128                 scram-sha-256
```

# pgAdmin 4
Hallintaa varten asennetaan **pgAdmin 4** Windows-virtuaalikoneeseen. Ohjelma ladataan [pgadmin.org:n sivuilta](https://www.pgadmin.org/download/pgadmin-4-windows/).  Jos asennuksen jälkeen yhteyden muodostus `postgres`- tunnuksella ei onnistu, muutetaan tilapäisesti `pg_hba.conf`-tiedostosta oman lähiverkon salausmetodiksi `trust` ja varmistetaan, että pääkäyttötunnuksella on määritelty salasana. Tämän jälkeen testataan yhteyden muodostus. Jos se toimii, voidaan palauttaa salaus alkuperäiseksi tai käyttää Windows-pohjaisen palvelimen `md5`-asetusta.

# DBeaver
Tietokantojen käsittelyä ja datan syöttämistä varten asennetaan **DBeaver Community edition**, [dbeaver.io:n sivuilta](https://dbeaver.io/download/). Ohjelman versiossa 25.2 on virhe postgreSQL:n JDBC-ajurin latauslinkissä. Tästä syystä ajuri pitää ladata erikseen [postgresql.org:n ajurisivulta](https://jdbc.postgresql.org/download/). 

![alt](https://private-user-images.githubusercontent.com/24242044/496547937-29a01979-e5d9-4ff7-8f73-9fbbc48fa35c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTkzOTcyOTgsIm5iZiI6MTc1OTM5Njk5OCwicGF0aCI6Ii8yNDI0MjA0NC80OTY1NDc5MzctMjlhMDE5NzktZTVkOS00ZmY3LThmNzMtOWZiYmM0OGZhMzVjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDAyVDA5MjMxOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTIxZWZmZjRlOWUzOWU2NWQxZDYxOTU5MWVjYWZjYzA1MzI0ZDRmMzEyMTQxOTg4M2NhMjk4YjA0MDQzYTE2MjcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.z0SVofXPG5LtRe_yvaYMWUC5uJb91kL7Idrks1W973Q)

1. Siirry ajurin asetuksiin
2. Valitse Library-välilehti
3. Poista alkuperäiset linkit, mutta jätä lisenssitiedosto
4. Lisää ladattu ajuri (se kannattaa kopioida omaan hakemistoon, esim. `C:\JDBC` Tallenna asetukset ja testaa yhteyden toiminta.

# SQL Power Architect
### Linux komentorivi sovelluksen avaamista varten
```
cd Lataukset/SQL-Power-Architect-generic-1.0.9/architect-1.0.9 
```
```
java -jar architect.jar
```
Tietokantojen taulujen suunnitteluun ja luontiskriptien tekemiseen voi käyttää SQL Power Architect -sovellusta. Sen voi ladata [Best of BI:n sivustota](https://bestofbi.com/architect-download/). Seuraavassa kuvassa on sovelluksen avulla suunniteltu laiterekisteri.

![alt](https://github.com/janimakra/Django-Debian/blob/main/DOCS/Pictures/vmware_RBvqEu8Gga.png)


# Tietokantaraportointi
Tietokantoihin tallennetusta tidosta saadaan muodostettua erilaisia raportteja kyselyiden (query) avulla. Toistuvaan raportointiin tarvittavat kyselyta tallennetaan näkyminä (view) tietokantaan. Aikaisemmin käytettiin erilaisia raporttigeneraattoreita paperitulosteiden luomiseen. Nykyisin tehdään yleensä tiedonsiirto johonkin laskentatyökaluun, kuten Exceliin.
