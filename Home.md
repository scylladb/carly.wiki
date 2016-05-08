# Carly - Testing ScyllaDB Using Jepsen

Carly is a Clojure project designed to run [Jepsen](https://github.com/aphyr/jepsen) tests on [Scylla](https://github.com/scylladb/scylla),
in order to test its performance under various network failure scenarios.

## CAVEAT EMPTOR

Carly is still in its early stages. Things are not in the best condition that they can be.

## History

At first, we adapted the tests from [Cassandra's Jepsen](https://github.com/riptano/jepsen) clone into our [own](https://github.com/scylladb/jepsen), and Carly represents an attempt to make the separation between Jepsen, Cassandra and Scylla code more orderly and easy to follow.

## Initial Setup and Sanity Check

Use the AWS image _ami-fd20c090_ (N. Virginia) and launch a `c4.8xlarge` instance. This image has two volumes, one for the root file system and an additional, large (`250G`) volume for running `scylla` servers in [lxd](https://linuxcontainers.org/lxd/getting-started-cli) containers.

The image comes with five running Fedora 22 containers, you can see them like so:

    $ lxc list
    +----------+---------+-------------------+------+------------+-----------+
    |   NAME   |  STATE  |       IPV4        | IPV6 |    TYPE    | SNAPSHOTS |
    +----------+---------+-------------------+------+------------+-----------+
    | abraham  | RUNNING | 10.0.3.68 (eth0)  |      | PERSISTENT | 0         |
    +----------+---------+-------------------+------+------------+-----------+
    | benjamin | RUNNING | 10.0.3.51 (eth0)  |      | PERSISTENT | 0         |
    +----------+---------+-------------------+------+------------+-----------+
    | isaac    | RUNNING | 10.0.3.150 (eth0) |      | PERSISTENT | 0         |
    +----------+---------+-------------------+------+------------+-----------+
    | yaakov   | RUNNING | 10.0.3.47 (eth0)  |      | PERSISTENT | 0         |
    +----------+---------+-------------------+------+------------+-----------+
    | yosef    | RUNNING | 10.0.3.95 (eth0)  |      | PERSISTENT | 0         |
    +----------+---------+-------------------+------+------------+-----------+


to run tests, go to the `~/work/carly_git/carly` directory. First, pull any updates:

    $ git pull


Now, a quick sanity check test is the `null-test`, which you can run like so

    $ lein test :only  cassandra.core-test/null-test

You should see output similar to this:

    (WARN ignoring checkouts directory /home/ubuntu/work/carly_git/carly/checkouts/jepsen/checkouts/knossos as it does not contain a project.clj file.)
    WARNING: update already refers to: #'clojure.core/update in namespace: clojure.math.combinatorics, being replaced by: #'clojure.math.combinatorics/update
    INFO  carly.core - found 5 containers at [:10.0.3.150 :10.0.3.47 :10.0.3.51 :10.0.3.68 :10.0.3.95]
    WARNING: run! already refers to: #'clojure.core/run! in namespace: gnuplot.core, being replaced by: #'gnuplot.core/run!
    WARNING: run! already refers to: #'clojure.core/run! in namespace: jepsen.core, being replaced by: #'jepsen.core/run!
    WARNING: run! already refers to: #'clojure.core/run! in namespace: jepsen.tests, being replaced by: #'jepsen.core/run!

    lein test cassandra.core-test
    INFO  scylla.instance - 10.0.3.51 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.150 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.47 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.68 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.95 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.51 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.51 SETUP
    INFO  scylla.instance - 10.0.3.51 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.51 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.47 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.47 SETUP
    INFO  scylla.instance - 10.0.3.47 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.95 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.95 SETUP
    INFO  scylla.instance - 10.0.3.95 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.47 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.95 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.150 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.150 SETUP
    INFO  scylla.instance - 10.0.3.150 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.150 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.68 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.68 SETUP
    INFO  scylla.instance - 10.0.3.68 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.68 has stopped ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.47 deleted data files
    INFO  scylla.instance - :10.0.3.47 configuring ScyllaDB
    INFO  scylla.instance - :10.0.3.47 configure! finished
    INFO  scylla.distributions.fedora22rpms - :10.0.3.68 deleted data files
    INFO  scylla.instance - :10.0.3.68 configuring ScyllaDB
    INFO  scylla.instance - :10.0.3.68 configure! finished
    INFO  scylla.distributions.fedora22rpms - :10.0.3.95 deleted data files
    INFO  scylla.instance - :10.0.3.95 configuring ScyllaDB
    INFO  scylla.instance - :10.0.3.95 configure! finished
    INFO  scylla.distributions.fedora22rpms - :10.0.3.150 deleted data files
    INFO  scylla.instance - :10.0.3.150 configuring ScyllaDB
    INFO  scylla.distributions.fedora22rpms - :10.0.3.51 deleted data files
    INFO  scylla.instance - :10.0.3.51 configuring ScyllaDB
    INFO  scylla.instance - :10.0.3.150 configure! finished
    INFO  scylla.instance - :10.0.3.51 configure! finished
    INFO  scylla.common - :10.0.3.68 sleep grace period
    INFO  scylla.common - :10.0.3.47 sleep grace period
    INFO  scylla.common - :10.0.3.150 sleep grace period
    INFO  scylla.common - :10.0.3.95 sleep grace period
    INFO  scylla.common - :10.0.3.51 sleep grace period
    INFO  scylla.distributions.fedora22rpms - :10.0.3.68 SETUP DONE
    INFO  scylla.distributions.fedora22rpms - :10.0.3.47 SETUP DONE
    INFO  scylla.distributions.fedora22rpms - :10.0.3.150 SETUP DONE
    INFO  scylla.distributions.fedora22rpms - :10.0.3.95 SETUP DONE
    INFO  scylla.distributions.fedora22rpms - :10.0.3.51 SETUP DONE
    INFO  jepsen.core - Worker 1 starting
    INFO  jepsen.core - Worker 4 starting
    INFO  jepsen.core - Worker 0 starting
    INFO  jepsen.core - Worker 2 starting
    INFO  jepsen.core - Worker 3 starting
    INFO  jepsen.core - Worker 2 done
    INFO  jepsen.core - Worker 3 done
    INFO  jepsen.core - Worker 0 done
    INFO  jepsen.core - Worker 1 done
    INFO  jepsen.core - Worker 4 done
    INFO  jepsen.core - Run complete, writing
    INFO  jepsen.store - Wrote /home/ubuntu/work/carly_git/carly/store/cassandra /20160413T153844.000+0300/history.txt
    INFO  jepsen.store - Wrote /home/ubuntu/work/carly_git/carly/store/cassandra /20160413T153844.000+0300/results.edn
    INFO  jepsen.core - Analyzing
    INFO  jepsen.core - Analysis complete
    INFO  jepsen.store - Wrote /home/ubuntu/work/carly_git/carly/store/cassandra /20160413T153844.000+0300/history.txt
    INFO  jepsen.store - Wrote /home/ubuntu/work/carly_git/carly/store/cassandra /20160413T153844.000+0300/results.edn
    INFO  scylla.instance - 10.0.3.150 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.47 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.51 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.95 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.68 stopping ScyllaDB
    INFO  scylla.instance - 10.0.3.47 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.150 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.95 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.51 has stopped ScyllaDB
    INFO  scylla.instance - 10.0.3.68 has stopped ScyllaDB
    INFO  jepsen.core - Everything looks good! ヽ(‘ー`)ノ

    {:valid? true,
     :linearizable-prefix [],
     :worlds (#knossos.core.World{:model #jepsen.model.NoOp{},
                                  :fixed [],
                                  :pending #{},
                                  :index 0})}


    Ran 1 tests containing 1 assertions.
    0 failures, 0 errors.


If this worked, your setup is probably OK.

## Brief Overview of How the Setup Works and How to Change Things

### Using LXD Containers

The default setup run the Scylla nodes on LXD containers. We already saw how to list the running containers. If you wish to remove a container (e.g. the `isaac` container)

    $ lxc stop isaac
    $ lxc delete isaac

To create a new container

    $ lxc launch f22ssh newton

Here, `f22ssh` is the name of an image the new container, `newton` will be based upon (specifically, `f22ssh` is a Fedora 22 installation with and `ssh` server and the public key corresponding to `private_key_rsa` above, so it's ready for use).

### How Carly Knows about Scylla Nodes
Carly's configuration includes the following:

* what type of nodes are we using (e.g. Debian/Ubuntu/Fedora)
* where are these nodes (IP addresses)
* root access credentials
* further parameters, depending on the node type (e.g. a repository to install `scylla` from)

Preprepared setups can be found in the `src/carly/setups.clj` file. Here are the important bits from this file:

```clojure
(def SETUPS
  {
    :fedora22rpms
    {
      :nodes (core/lxd-containers-ips)
      :ssh   {:username "root" :strict-host-key-checking false :private-key-path "private_key_rsa"}
      :db    (scylla.distributions.fedora22rpms/factory "https://s3.amazonaws.com/downloads.scylladb.com/rpm/unstable/fedora/master/149/scylla.repo")
    }
  })

(def default
    (SETUPS :fedora22rpms))
```

So, the `nodes` are obtained automatically from `lxd`. This means that if you
want more nodes, just add more containers. You *could*, however, specify

```clojure
    :nodes [:10.0.3.15 :10.0.3.16] ; any custom list of IPs as clojure keywords
```

The `ssh` key details the
credentials to access the nodes, the private key path is relative to where you
run `lein test` from.

The last line make the `:fedora22rpms` setup the one actually used. As you can see this setup includes information about the repository to install Scylla packages from.

### Running You Own Setup

The `src/carly/setups.clj` file has preconfigured setups and is part of the Carly repository. What if you want to change it a bit, e.g. use a different repository for the RPMs?

In fact, when Carly starts, it loads a file called `setup.clj` - if this file exists. So, to customize the setup, create a `setup.clj` file in the `carly/` folder (i.e. where carly's `project.clj` file is located). Here is an example:


```clojure
(def repo-url "https://s3.amazonaws.com/downloads.scylladb.com/rpm/unstable/fedora/master/165/scylla.repo")

(def default
  (merge (SETUPS :fedora22rpms)
         {
           :db (scylla.distributions.fedora22rpms/factory repo-url)
           :debug { :url repo-url }
         }))
```

This uses the `:fedora22rpms` setup, only augmenting it to use a different repository:

    INFO  carly.setups - default test setup: {:nodes [:10.0.3.150 :10.0.3.47 :10.0.3.51 :10.0.3.68 :10.0.3.95], :ssh {:username root, :strict-host-key-checking false, :private-key-path private_k
    ey_rsa}, :db #object[scylla.distributions.fedora22rpms$factory$reify__5305 0xac417a2 scylla.distributions.fedora22rpms$factory$reify__5305@ac417a2], :cassandra-stress-executable /home/ubuntu
    /work/scylla-tools-java/tools/bin/cassandra-stress, :debug {:url https://s3.amazonaws.com/downloads.scylladb.com/rpm/unstable/fedora/master/165/scylla.repo}}


## Running More Tests

The `lein` tool lets you run either a single test, or tests belonging to a namespace. Thus, you can run

    $ lein test :only  cassandra.batch-test/batch-isolate-node

in order to run the `cassandra.batch-test/batch-isolate-node` test, or you can

    $ lein test :batch

in order to run all tests in the cassandra.batch-test namespace.

The tests themselves are located in the `test/cassandra` directory.

## Running All Current Tests
This command will run all tests that are known to have passed:

    $ lein test :batch :map :set

## Producing JUnit output format

You can have JUnit style reports if you run `lein test2junit` instead of `lein test` everywhere.

## Current State of Carly

Currently, Carly is dependant on the AWS image to work properly, as there are all sorts of issues with the particular changes to Jepsen done previously. In the future, we might exert more effort to separate these dependencies better.
