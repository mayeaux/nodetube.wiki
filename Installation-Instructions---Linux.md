Following installation instructions are for Ubuntu:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh`

`sudo bash nodesource_setup.sh`

`sudo apt-get -y install \`
    `nodejs git build-essential nginx youtube-dl python-setuptools python-dev build-essential tcptrack  vnstat nethogs redis-server build-essential libssl-dev libcurl4-gnutls-dev libexpat1-dev gettext unzip ffmpeg`

`sudo apt-get update`
`sudo apt-get upgrade`

`git clone git@github.com:mayeaux/nodetube.git`
`npm install`