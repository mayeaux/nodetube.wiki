You can boot NodeTube via Docker with the following:

OS-X installation via Homebrew:

`$ brew cask install docker`

`$ brew cask install virtualbox` <-- High Sierra may give you an error, follow these instructions: https://matthewpalmer.net/blog/2017/12/10/install-virtualbox-mac-high-sierra/index.html

`$ brew install docker-compose docker-machine`

Then: 

`$ docker run .`

`$ eval "$(docker-machine env default)"`

`$ docker-compose build`

`$ docker-compose up`

