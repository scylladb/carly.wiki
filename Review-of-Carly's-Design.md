# Review of Carly's Design

The purpose of this document is to explain the structure of Carly's code, as it
is not as readable as I would like it to be.

## Coverge Branch

This document refers to the `converge` branch in the `carly` repo, which
contains the latest developments.

## The `carly/jepsen` Dependency

This dependency taken care of by the `Makefile` target `from_scratch` - so no
need to do this yourself. If you want to understand it better, read on:

If you look inside `project.clj` you will find that Carly depends on
`carly/jepsen`. Originnaly, Datastax wrote their Jepsen tests by forking Jepsen
and adapting it to their needs. In turn, we forked their work into
`scylladb/jepsen`. The Jepsen repository itself contains a lot of unneeded
code, not related to Jepsen per se, but to testing other systems (e.g. Apache
Zookeeper). It is also more correct to have Jepsen as a dependency, and write
tests *using* it.

Therefore I added a branch to `scylladb/jepsen` called `carly_oriented`. This
branch supplies the `carly/jepsen` dependency. If you ever need to install in
manually, clone it and then

    $ lein install

## Carly Code Layout

The `carly` Clojure code is located in the `carly/` folder - this is the main
part of the repository.  Inside you will find a Clojure project that contains
both the tests and supporting code. There are a few namespaces in the `src/`
directory.

### Namespace: cassandra and cassandra.core-test

This namespace contains code used by the tests in `test/' and is taken from
Datastax, with slight modifications. The modifications were needed so that the
tests will be able to run against more general setups than originally allowd by
the Datastax code (e.g. docker containers).

The prototype for all tests comes from two places: 

1. The function `cassandra.core/cassandra-test` defined in
   `cassandra/core.clj`, which is in turn used by lots of other more
   specialiezed functions (e.g `batch-set-test` which defines the prototype for
   batch tests, uses this function).

2. The function `core-test/run-test!`, which is used in all of the `deftest` definitions throught the `test/` subtree.

### Namespace: carly

You can think of Carly as an extension of Jepsen (Jepsen is named after the
famous singer [Carly Jepsen](https://en.wikipedia.org/wiki/Carly_Rae_Jepsen)).
If starting from scratch, the correct design would have been to leave Jepsen
alone, and develop tests using it. Datastax, however, hacked Jepsen's code
instead. Since this is a bad idea (i.e. it is hard to distinguish what is
Jepsen's core code and what belongs to Datastax) I decided to add any "test
library" code to a new namespace, called `carly`, so any further adaptations
and changes will not be mixed in with Jepsen's core code (which we take from
`carly/jepsen` as explained earlier).

`carly/` currently has the files:

    src/carly/
    ├── checkers.clj
    ├── core.clj
    ├── docker.clj
    ├── hacks.clj
    ├── hooks.clj
    ├── lxd.clj
    ├── setups.clj
    └── utility.clj

Let's go over the important ones. 


#### setups.clj

The `setups.clj` file defines the various setups that Carly can use. Let's take a look at a typical *setup*:

```clojure
{
 :nodes (docker/container-ips)
 :ssh   {:username "root" :strict-host-key-checking false :private-key-path "private_key_rsa"}
 :db    (scylla.distributions.centos7docker/factory "http://downloads.scylladb.com/rpm/unstable/centos/master/latest/scylla.repo")
 :cassandra-stress-executable (str (System/getenv "HOME") "/scylla-tools-java/tools/bin/cassandra-stress")
}
```

A *setup* therefore includes the `:nodes`, which are the ip addresses of the
nodes that Jepsen will run against, in this example, they come from the
function `docker/container-ips` that fetches this information from docker. 

The `:db` key should contain an object that exposes Jepsen `DB` protocol. This
object has methods to setup and teardown a Scylla node. This object is what is expected to run
on the nodes specified by `:nodes`.

The `:cassandra-stress-executable` is the path to the `cassandra-stress` tool, this
is needed by some tests and this is the way to configure it.

The setup that actually runs is returned by the `default` function, defined in this file. The user can override this by putting a `setup.clj` file in Carly's project directory (i.e. the directory where you run `lein test` from). `setups.clj` has the following code to load it:

```clojure
(try
  (load-file "setup.clj")
  (catch java.io.FileNotFoundException e))
```

That is, it tries to load such a file, and silently ignores it if it doesn't exist.

#### docker.clj

If you look at `test/cassandra/core_test.clj` you will find the line

```clojure
(use-fixtures :each carly.docker/setup!)
```

This tells leiningen's test system to run the `carly.docker/setup!` function before each test. This function is simple enough to quote here:


```clojure
(defn setup!
  [test]
  (destroy-containers!)
  (build-containers! HOW-MANY "haarcuba/scylla_systemd")
  (Thread/sleep 5000)
  (test))
```

In short, it sets up new shiny docker containers for our tests. There is an
overlap of juristictions here with the `DB` protocol that has setup and
teardown functionality, but I found this is the most convinient way to do it
(since some information must be known before `DB` can run, such as the node IP
address).

The rest of `docker.clj` has functions that serve the `setup!` function, no
need to elaborate on them here. The one exception is the `setup-ssh!` function
which is worth explaining. Jepsen works via `ssh`. Therefore some setup is
needed to provide `ssh` access to the containers. Keys are generated once when
setting up carly. 

    $ make generate-keys
    
The Makefile's `from_scratch` target depends on `generate-keys`, so this step
is rarely needed.  After this is done, the `setup-ssh!` function puts the
proper keys into place in the newly formed containers.

#### hacks.clj

This file contains dirty ugly hacks into Jepsen. When I needed to make changes into the Jepsen code, I made a hack here instead. A good example is the line

```clojure
(hack 'jepsen.store 'path path-use-test-metadata-for-test-name)
```

This replaces `jepsen.store/path` with `path-use-test-metadata-for-test-name`. This hack was needed to change the name pattern used by Jepsen when saving logs. Originally it used the `:name` key from the test object. While this is sensible, the way Datastax defined `:name` resulted in a string that had no clear connection to the name used in the `deftest` macro that actually defined the test. This was annoying and made the conneciton between tests and their logs hard to follow. This hack remedies the situation.

Hacks, by their nature are hard to follow. I tried to put them all into one place to help.

### Namespace: scylla

This namespace has everything to do with scylla specifically. It defines the functions needed to setup and teardown scylla instance nodes. E.g., `scylla.checkers` implements Jepsen "checker" objects to check various aspects of scylla [currently there's only one such checker, the `verify-scylla-lives` checker].

The `scylla.distributions` namespace contains various implementations of the Jepseon `DB` protocol, in different settings. The most updated distribution is `centos7docker`. They also implement the `scylla.instance/Instace` protocol, that specifies how Scylla is stopped and started on a particular type of instance, where are Scylla's logs, what is the package manager, etc.

Since recent development was on the `centos7docker` platform, it may be that the other ones are broken.
