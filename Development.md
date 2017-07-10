
## nodejs on Ubuntu

HDvis uses node.js stack (webpack, bower and others) but first one needs to install node.js itself. The caveat is that if one just use `apt install node.js` it uses node.js LTS of version 4 which is pretty old (current version is 8). There are many ways to -skin a cat- install a nodejs on ubuntu, here we use `nvm` - node version manager. 

The [Node Version Manager GitHub page](https://github.com/creationix/nvm) [![Build Status](https://travis-ci.org/creationix/nvm.svg?branch=master)][3] [![nvm version](https://img.shields.io/badge/version-v0.33.2-yellow.svg)][4] [![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/684/badge)](https://bestpractices.coreinfrastructure.org/projects/684)

```bash
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
```



[1]: https://github.com/creationix/nvm.git
[2]: https://github.com/creationix/nvm/blob/v0.33.2/install.sh
[3]: https://travis-ci.org/creationix/nvm
[4]: https://github.com/creationix/nvm/releases/tag/v0.33.2
[Urchin]: https://github.com/scraperwiki/urchin
[Fish]: http://fishshell.com