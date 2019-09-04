* copy file script
```js
const fsExtra = require('fs-extra');

var connect = require('connect')
var serveStatic = require('serve-static')

const execCopy = (src, dest) => {
  fsExtra.copy(src, dest, err => {
    if (err) console.log(err);
  });
};
```