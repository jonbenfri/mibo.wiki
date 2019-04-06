# Notes

* Ensure node/npm are latest versions (Debian as root)
  * `curl -sL https://deb.nodesource.com/setup_11.x | bash -`
  * `apt-get install -y nodejs`
  * `sudo npm install -g npm`
  * `npm -v # >=6.9.0`
  * `node -v # >=10.15.3`
* Follow [TensorFlow.js Setup Tutorial](https://www.tensorflow.org/js/tutorials/setup)
* Use `require` not `import` (EC5 > EC6):
  * `import * as tf from '@tensorflow/tfjs';  // Do not do this`
  * `const tf = require('@tensorflow/tfjs');  // Do this`
