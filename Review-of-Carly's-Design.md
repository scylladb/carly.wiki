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

### Namespace: cassandra

This namespace contains code used by the tests in `test/' and is taken from
Datastax, with slight modifications. The modifications were needed so that the
tests will be able to run against more general setups than originally allowd by
the Datastax code (e.g. docker containers).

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
        }))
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

    (try
      (load-file "setup.clj")
      (catch java.io.FileNotFoundException e))

That is, it tries to load such a file, and silently ignores it if it doesn't exist.
