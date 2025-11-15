# Aja XWiki lokaalisti:

`docker-compose up -d`

# Julkaise AWS pilveen

## Luo EC2-instanssi

1. Avaa AWS Console -> EC2 -> Launch Instance
2. Valitse käyttöjärjestelmä: Ubuntu 22.04 LTS
3. Instanssityyppi: t3.micro (pitäisi olla ilmainen ensimmäisen vuoden)
4. Avaa Security Groupiin portti 80
5. Käynnistä instanssi
6. Avaa instanssin komentorivi AWS EC2 palvelusta:

## Asenna Docker ja Docker Compose

```
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
sudo apt-get install -y docker-compose-plugin
docker compose version
```

## Kopioi docker-compose.yml palvelimelle

```
mkdir -p ~/xwiki
cd ~/xwiki
touch docker-compose.yml
nano docker-compose.yml
```

Kopioi lokaali docker-compose tiedoston sisältö ja liitä CTRL + V ja CTRL + S

## Käynnistä docker-compose AWS pilvessä

```
docker compose up -d
```

- Sinun pitäisi nyt päästä XWikiin käsiksi (url näkyy AWS EC2 instanssin sivulla)
