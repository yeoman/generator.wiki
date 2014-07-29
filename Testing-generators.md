Yo currently pulls in a specific, stable SHA of the `yeoman-generator` repo,
which is used during installation. If you wish to update your local clone
of Yo to use a more recent SHA of what exists in master branch of the 
`yeoman-generator` repo, you should modify the dependencies property in `package.json`.

If you wish to develop on the `yeoman-generator` code base, and debug locally, a
common way to do so is to rely on [`npm link`](https://npmjs.org/doc/link.html).

1. git clone the `yeoman-generator` repo locally
2. `cd` into the cloned repository and run `npm link`. This will install the 
   required dependencies and the package globally, using a symbolic link
   to your local version
3. If you want to install sub generators, you need to do so in the
   context of `yeoman-generator` package linked earlier. `cd` into the sub
   generators package you have cloned locally and run `npm link`.
4. You now have everything linked and known on the system. Next, we need to
   link the sub generator repo into the parent one (`yeoman-generator`
   cloned and linked in steps 1 & 2).

### Synopsis

    # clone and link generators package
    $ mkdir -p ~/yeoman-test/ && cd ~/yeoman-test/
    $ git clone git@github.com:yeoman/generators.git
    $ cd generators
    $ npm link

    # clone and link your sub generators
    $ cd ~/yeoman-test/
    $ git clone git@github.com:yeoman/generator-webapp.git
    $ cd generator-webapp && npm link
    $ cd ~/yeoman-test/
    $ git clone git@github.com:yeoman/generator-mocha.git
    $ cd generator-mocha && npm link

    # cd back into yeoman-generator package, link it to the sub generators
    $ cd ~/yeoman-test/generators
    $ npm link generator-webapp
    $ npm link generator-mocha

    # test it out
    $ mkdir -p ~/yeoman-test/webapp && cd ~/yeoman-test/webapp
    $ yo --help
    # should list both webapp and mocha namespace

    $ yo webapp
    # should behave as expected

You now have your system setup for testing and debugging locally. Note
that you can also link or install the sub generators locally to your
project (in the example above, `~/yeoman-test/webapp`).

Note that the sub generators rely on the `yeoman-generator` package to be able
to access the API defined in `generators.Base`, thus they'll use the
package installed locally, which differs from your linked version. You can link 
`yeoman-generator` in each sub generator package to make them point to your 
local and linked versions.

Just avoid linking the sub generator from within `yeoman-generator`, 
or you might end up in a symbolic link loop scenario.

To enable the sub generators discovery, simply rely on locally installed
or linked package in your test project.
