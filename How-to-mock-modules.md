> FeatherTest already includes [require-cache-mock](https://github.com/seebigs/require-cache-mock) for use in your specs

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
// configure your mocks
require.cache.mock('../src/subdir/two.js', { name: 'mocked' });

// require resources as usual
var one = require('../src/one.js');

// run your tests
describe('two.js should be mocked', function (expect) {
    expect(one.two.name).toBe('mocked');
});

// be sure to disable mocks for subsequent spec files
require.cache.mock.stopAll();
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
