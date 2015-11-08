Apep allows any custom state object to be threaded through generators. 

Every [[execution|API#execution]] function takes an optional user data argument

```js
const p = pep.choice('a', pep.getUd, 'c');

pep.run(p, 'b') === 'abc'
p.run('b') === 'abc'
```

The [[getUd, setUd, and modifyUd|API#state-interaction]] all interact with the user data. The user data is shared for the entire execution of a generator. It is highly recommended that the user data be an immutable object. 
