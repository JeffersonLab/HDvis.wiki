
## nodejs on Ubuntu

HDvis uses node.js stack (webpack, Babel and others) but first one needs to install node.js itself. The caveat is that if one just use `apt install node.js` it uses node.js LTS of version 4 which is pretty old (current version is 8). There are many ways to -skin a cat- install a nodejs on ubuntu, here we use `nvm` - **node version manager**. 

The [Node Version Manager GitHub page](https://github.com/creationix/nvm) [![Build Status](https://travis-ci.org/creationix/nvm.svg?branch=master)][3] [![nvm version](https://img.shields.io/badge/version-v0.33.2-yellow.svg)][4]

```bash
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
```
Then install node.js

```bash
nvm install node
```

# yarn

Yarn is a alternative to npm node.js package manager. One could have a fun googling "yarn vs npm". It has [a good documentation here](https://yarnpkg.com/en/docs/install). 

For Ubuntu:

```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
```


[1]: https://github.com/creationix/nvm.git
[2]: https://github.com/creationix/nvm/blob/v0.33.2/install.sh
[3]: https://travis-ci.org/creationix/nvm
[4]: https://github.com/creationix/nvm/releases/tag/v0.33.2
[Urchin]: https://github.com/scraperwiki/urchin
[Fish]: http://fishshell.com