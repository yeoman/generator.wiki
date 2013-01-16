# test-remote
   - [remote package](#remote-package)
<a name=""></a>

<a name="remote-package"></a>
# remote package
env.remote(name).

```js
var env = generators();
env.remote('mklabs/generators#generator-backbone', done);
```

init from remote.

```js
generators(['mklabs/generators#generator-angular', 'mklabs/generators#generator-chromeapp'])
  .run(done);
```

