# Carly Code Layout

The `carly` Clojure code is located in the `carly/` folder - this is the main part of the repository.
Inside you will find a Clojure project that contains both the tests and supporting code.

## The `carly/jepsen` Dependency
If you look inside `project.clj` you will find that Carly depends on `carly/jepsen`. Originnaly, Datastax wrote their Jepsen tests by forking Jepsen and adapting it to their needs. In turn, we forked their work into `scylladb/jepsen`. The Jepsen repository itself contains a lot of unneeded code, not related to Jepsen per se, but to testing other systems (e.g. Apache Zookeeper). It is also more correct to have Jepsen as a dependency, and write tests *using* it.

Therefore I added a branch to `scylladb/jepsen` called `carly_oriented`. This branch supplies the `carly/jepsen` dependency. To install it, clone it and then

    $ lein install
