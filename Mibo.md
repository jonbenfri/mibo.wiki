# Notes

* Update node/npm to latest versions:
  * `sudo su # switch to root user on Debian`
  * `curl -sL https://deb.nodesource.com/setup_11.x | bash -`
  * `apt-get install -y nodejs`
  * `exit # go back to non-root user`
  * `npm install -g npm`
  * `npm -v # >=6.9.0`
  * `node -v # >=10.15.3`
  * See [Installation instructions for other distros](https://github.com/nodesource/distributions#installation-instructions)
* Follow [TensorFlow.js Setup Tutorial](https://www.tensorflow.org/js/tutorials/setup)
* Use `require` not `import` (EC5 > EC6):
  * `import * as tf from '@tensorflow/tfjs';  // Do not do this`
  * `const tf = require('@tensorflow/tfjs');  // Do this`
