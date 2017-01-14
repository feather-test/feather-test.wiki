> Use [mock-require](https://github.com/boblauer/mock-require) in your specs

## Example Project
```
myProject/
  |--test/
  |  |--spec.js
  |--src/
  |  |--subdir/
  |  |  |--two.js
  |  |--one.js
```

### test/spec.js
```js
var mock = require('mock-require');

// configure your mocks
mock('../src/subdir/two.js', { name: 'mocked' });

// require resources as usual
var one = require('../src/one.js');

// run your tests
describe('two.js should be mocked', function (expect) {
    expect(one.two.name).toBe('mocked');
});

// be sure to disable mocks for subsequent spec files
mock.stopAll();
```

### src/one.js
```js
var two = require('./subdir/two.js');

module.exports = { two: two };
```

### src/subdir/two.js
```js
module.exports = { name: 'two' };
```
