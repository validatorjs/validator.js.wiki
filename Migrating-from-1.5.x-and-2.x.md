## Introduction

Version 3 saw the library simplified considerably. The library now exports all validation and sanitization methods on the top level `validator` object. The list of methods are available in the [README](https://github.com/chriso/validator.js).

```javascript
var validator = require('validator');

validator.isInt('foo'); => false
validator.trim('   foo   '); => 'foo'
```

## Validators

Validators in prior versions of the library were chained together and would throw when validation fails

```javascript
var check = require('validator').check;

check('foo').isLen(3, 10).isInt(); // => throws an error with 'Invalid integer' as the message
```

The chaining API was removed in version 3 as it was deemed too unintuitive. The library now exports all validation methods on the `validator` object and each method now returns either `true` or `false`.

```javascript
var validator = require('validator');

validator.isInt('foo'); => false
validator.isEmail('foo@bar.com'); => true
```

## Sanitizers

Prior versions of the library sanitized strings as follows

```javascript
var sanitize = require('validator').sanitize;

sanitize('   foo   ').trim(); => 'foo'
```

Version 3 exports all sanitization methods on the top level `validator` object and each method returns the sanitized string

```javascript
var validator = require('validator');

validator.trim('   foo   '); => 'foo'
```