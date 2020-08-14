Following installation instructions are for Ubuntu:
```
sudo apt-get install curl

curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

sudo apt-get -y install \
    npm nodejs git build-essential nginx youtube-dl python-setuptools python-dev build-essential tcptrack vnstat nethogs redis-server build-essential libssl-dev libcurl4-gnutls-dev libexpat1-dev gettext unzip ffmpeg

sudo apt-get update
sudo apt-get upgrade

git clone git@github.com:mayeaux/nodetube.git
cd nodetube
npm install
```
finally install [MongoDB](https://www.mongodb.org/downloads) and start it's service
```
# Now you can start your app
npm start

#If you're developing locally, you can boot the app with nodemon with:
npm run dev
```