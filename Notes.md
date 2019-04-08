# Camera

* Pi camera runs off GPU
* USB camera runs off CPU

# Software Environment Setup

* Update node/npm to latest versions:
  * `sudo su # switch to root user on Debian`
  * `curl -sL https://deb.nodesource.com/setup_11.x | bash -`
  * `apt-get install -y nodejs`
  * `exit # go back to non-root user`
  * `sudo npm install -g npm` # Global update of npm version
  * `npm -v # >=6.9.0`
  * `node -v # >=10.15.3`
  * See [Installation instructions for other distros](https://github.com/nodesource/distributions#installation-instructions)
* Follow [TensorFlow.js Setup Tutorial](https://www.tensorflow.org/js/tutorials/setup)
* Use `require` not `import` (EC5 > EC6):
  * `import * as tf from '@tensorflow/tfjs';  // Do not do this`
  * `const tf = require('@tensorflow/tfjs');  // Do this`
* [Install yarn](https://yarnpkg.com/en/docs/install#debian-stable)
  * `curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`
  * `echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`
  * `sudo apt-get update && sudo apt-get install --no-install-recommends yarn`
