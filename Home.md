# Carly - Testing ScyllaDB Using Jepsen

Carly is a Clojure project designed to run [Jepsen](https://github.com/aphyr/jepsen) tests on [Scylla](https://github.com/scylladb/scylla),
in order to test its performance under various network failure scenarios.

## CAVEAT EMPTOR

Carly is still in its early stages. Things are not in the best condition that they can be.

## History

At first, we adapted the tests from [Cassandra's Jepsen](https://github.com/riptano/jepsen) clone into our [own](https://github.com/scylladb/jepsen), and Carly represents an attempt to make the separation between Jepsen, Cassandra and Scylla code more orderly and easy to follow.

## Initial Setup and Sanity Check

In the following, I assume that you cloned the Carly git repository into `~/carly_git`, and checked out the `converge` branch. Go into that directory.

    $ git clone -b converge https://github.com/scylladb/carly ~/carly_git

### Ubuntu 14.04 Tips

We need an up-to-date Java, so look [here](http://ubuntuhandbook.org/index.php/2014/02/install-oracle-java-6-7-or-8-ubuntu-14-04/).

### Docker

We use [docker](https://www.docker.com) for our test containers running Scylla.
If you do not have docker installed on your machine, you can use the following helper

    $ make install-docker

note that you must logout and login again to access docker, due to group permission issues. Once docker is up and running, do

    $ docker pull haarcuba/fromscylla:p2

### Setting up the Carly/Jepsen environment

run this:

    $ make from_scratch

It will git-clone and install various projects in your home directory (i.e. no `sudo` stuff), including [leiningen](http://leiningen.org), a specialized Jepsen for running Scylla and the [Scylla java tools](https://github.com/scylladb/scylla-tools-java). These are just some dependencies that Carly needs.


### Running a Sanity Test

Change into the `~/carly_git/carly` directory, and run

    $ CONTAINERS=5 CPUS_PER_CONTAINER=2 ~/bin/lein test :sanity


This will run the sanity tests using 5 containers, and allocate 2 CPUs per container. By default, Carly assumes 4 CPUs per container and uses 5 containers. If you do not have enough CPUs, use the `CONTAINERS` and `CPUS_PER_CONTAINER` environment variables to account for this.

You should see output similar to this:

    WARNING: update already refers to: #'clojure.core/update in namespace: clojure.math.combinatorics, being replaced by: #'clojure.math.combinatorics/update
    WARNING: run! already refers to: #'clojure.core/run! in namespace: gnuplot.core, being replaced by: #'gnuplot.core/run!
    WARNING: run! already refers to: #'clojure.core/run! in namespace: jepsen.core, being replaced by: #'jepsen.core/run!
    2016-07-07 00:21:41,154 INFO  carly.hacks: hack: replacing jepsen.store/path
    2016-07-07 00:21:41,156 INFO  carly.hacks: hack: replacing jepsen.store/save!
    2016-07-07 00:21:41,157 INFO  carly.hacks: hack: replacing jepsen.core/snarf-logs!
    2016-07-07 00:21:41,312 INFO  carly.setups: default test setup: #object[carly.setups$default 0x59ac60d1 carly.setups$default@59ac60d1]
    WARNING: run! already refers to: #'clojure.core/run! in namespace: jepsen.tests, being replaced by: #'jepsen.core/run!

    lein test cassandra.core-test
    2016-07-07 00:21:42,974 INFO  carly.docker: building container carly0
    2016-07-07 00:22:04,083 INFO  carly.docker: building container carly1
    2016-07-07 00:22:04,763 INFO  carly.docker: building container carly2
    2016-07-07 00:22:06,115 INFO  carly.docker: building container carly3
    2016-07-07 00:22:07,375 INFO  carly.docker: building container carly4
    2016-07-07 00:22:15,166 INFO  carly.hooks: starting test cassandra sanity check
    2016-07-07 00:22:15,167 INFO  carly.hooks: nodes for this test are #{:172.17.0.6 :172.17.0.2 :172.17.0.4 :172.17.0.3 :172.17.0.5}
    2016-07-07 00:22:15,167 INFO  carly.hooks: scylla service on nodes: ([:172.17.0.6 false] [:172.17.0.5 false] [:172.17.0.4 false] [:172.17.0.3 false] [:172.17.0.2 false])
    2016-07-07 00:22:15,841 INFO  scylla.distributions.centos7docker: :172.17.0.4 setup
    2016-07-07 00:22:15,841 INFO  scylla.distributions.centos7docker: :172.17.0.2 setup
    2016-07-07 00:22:15,841 INFO  scylla.distributions.centos7docker: :172.17.0.5 setup
    2016-07-07 00:22:15,841 INFO  scylla.distributions.centos7docker: :172.17.0.6 setup
    2016-07-07 00:22:15,841 INFO  scylla.distributions.centos7docker: :172.17.0.3 setup
    2016-07-07 00:22:15,846 INFO  scylla.instance: package! :install (:libfaketime :psmisc :epel-release)
    2016-07-07 00:22:15,846 INFO  scylla.instance: package! :install (:libfaketime :psmisc :epel-release)
    2016-07-07 00:22:15,846 INFO  scylla.instance: package! :install (:libfaketime :psmisc :epel-release)
    2016-07-07 00:22:15,846 INFO  scylla.instance: package! :install (:libfaketime :psmisc :epel-release)
    2016-07-07 00:22:15,846 INFO  scylla.instance: package! :install (:libfaketime :psmisc :epel-release)
    2016-07-07 00:22:23,875 INFO  scylla.distributions.centos7docker: :172.17.0.5 deleted data files
    2016-07-07 00:22:23,875 INFO  scylla.distributions.centos7docker: :172.17.0.6 deleted data files
    2016-07-07 00:22:23,875 INFO  scylla.distributions.centos7docker: :172.17.0.3 deleted data files
    2016-07-07 00:22:23,875 INFO  scylla.distributions.centos7docker: :172.17.0.4 deleted data files
    2016-07-07 00:22:23,875 INFO  scylla.distributions.centos7docker: :172.17.0.2 deleted data files
    2016-07-07 00:22:23,876 INFO  scylla.instance: :172.17.0.4 configuring ScyllaDB
    2016-07-07 00:22:23,876 INFO  scylla.instance: :172.17.0.5 configuring ScyllaDB
    2016-07-07 00:22:23,876 INFO  scylla.instance: :172.17.0.2 configuring ScyllaDB
    2016-07-07 00:22:23,876 INFO  scylla.instance: :172.17.0.3 configuring ScyllaDB
    2016-07-07 00:22:23,876 INFO  scylla.instance: :172.17.0.6 configuring ScyllaDB
    2016-07-07 00:22:24,114 INFO  scylla.instance: :172.17.0.2 configure! finished
    2016-07-07 00:22:24,114 INFO  scylla.instance: :172.17.0.6 configure! finished
    2016-07-07 00:22:24,114 INFO  scylla.instance: :172.17.0.4 configure! finished
    2016-07-07 00:22:24,114 INFO  scylla.instance: :172.17.0.5 configure! finished
    2016-07-07 00:22:24,114 INFO  scylla.instance: :172.17.0.3 configure! finished
    2016-07-07 00:22:24,423 INFO  scylla.distributions.centos7docker: :172.17.0.2 :start @ 2016-07-07 00:22:24
    2016-07-07 00:22:24,423 INFO  scylla.distributions.centos7docker: :172.17.0.3 :start @ 2016-07-07 00:22:24
    2016-07-07 00:22:24,423 INFO  scylla.distributions.centos7docker: :172.17.0.4 :start @ 2016-07-07 00:22:24
    2016-07-07 00:22:24,423 INFO  scylla.distributions.centos7docker: :172.17.0.5 :start @ 2016-07-07 00:22:24
    2016-07-07 00:22:24,423 INFO  scylla.distributions.centos7docker: :172.17.0.6 :start @ 2016-07-07 00:22:24
    2016-07-07 00:22:26,129 INFO  scylla.common: :172.17.0.2 sleep grace period
    2016-07-07 00:22:26,229 INFO  scylla.common: :172.17.0.6 sleep grace period
    2016-07-07 00:22:26,229 INFO  scylla.common: :172.17.0.5 sleep grace period
    2016-07-07 00:22:26,730 INFO  scylla.common: :172.17.0.4 sleep grace period
    2016-07-07 00:22:26,730 INFO  scylla.common: :172.17.0.3 sleep grace period
    2016-07-07 00:22:56,130 INFO  scylla.distributions.centos7docker: :172.17.0.2 setup done
    2016-07-07 00:22:56,229 INFO  scylla.distributions.centos7docker: :172.17.0.6 setup done
    2016-07-07 00:22:56,229 INFO  scylla.distributions.centos7docker: :172.17.0.5 setup done
    2016-07-07 00:22:56,730 INFO  scylla.distributions.centos7docker: :172.17.0.4 setup done
    2016-07-07 00:22:56,730 INFO  scylla.distributions.centos7docker: :172.17.0.3 setup done
    2016-07-07 00:22:56,737 WARN  com.datastax.driver.core.FrameCompressor: Cannot find Snappy class, you should make sure the Snappy library is in the classpath if you intend to use it. Snappy compression will not be available for the protocol.
    2016-07-07 00:22:56,737 WARN  com.datastax.driver.core.FrameCompressor: Cannot find LZ4 class, you should make sure the LZ4 library is in the classpath if you intend to use it. LZ4 compression will not be available for the protocol.
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.policies.DCAwareRoundRobinPolicy: Using data-center name 'datacenter1' for DCAwareRoundRobinPolicy (if this is incorrect, please provide the correct datacenter name with DCAwareRoundRobinPolicy constructor)
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.3:9042 added
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.2:9042 added
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.5:9042 added
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.4:9042 added
    2016-07-07 00:22:57,104 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.6:9042 added
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.policies.DCAwareRoundRobinPolicy: Using data-center name 'datacenter1' for DCAwareRoundRobinPolicy (if this is incorrect, please provide the correct datacenter name with DCAwareRoundRobinPolicy constructor)
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.3:9042 added
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.2:9042 added
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.5:9042 added
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.4:9042 added
    2016-07-07 00:23:02,811 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.6:9042 added
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.policies.DCAwareRoundRobinPolicy: Using data-center name 'datacenter1' for DCAwareRoundRobinPolicy (if this is incorrect, please provide the correct datacenter name with DCAwareRoundRobinPolicy constructor)
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.3:9042 added
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.2:9042 added
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.5:9042 added
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.4:9042 added
    2016-07-07 00:23:02,874 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.6:9042 added
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.policies.DCAwareRoundRobinPolicy: Using data-center name 'datacenter1' for DCAwareRoundRobinPolicy (if this is incorrect, please provide the correct datacenter name with DCAwareRoundRobinPolicy constructor)
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.3:9042 added
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.2:9042 added
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.5:9042 added
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.4:9042 added
    2016-07-07 00:23:02,938 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.6:9042 added
    2016-07-07 00:23:03,015 INFO  com.datastax.driver.core.policies.DCAwareRoundRobinPolicy: Using data-center name 'datacenter1' for DCAwareRoundRobinPolicy (if this is incorrect, please provide the correct datacenter name with DCAwareRoundRobinPolicy constructor)
    2016-07-07 00:23:03,015 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.3:9042 added
    2016-07-07 00:23:03,016 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.2:9042 added
    2016-07-07 00:23:03,016 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.5:9042 added
    2016-07-07 00:23:03,016 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.4:9042 added
    2016-07-07 00:23:03,016 INFO  com.datastax.driver.core.Cluster: New Cassandra host /172.17.0.6:9042 added
    2016-07-07 00:23:03,051 INFO  jepsen.core: Worker 4 starting
    2016-07-07 00:23:03,051 INFO  jepsen.core: Worker 2 starting
    2016-07-07 00:23:03,051 INFO  jepsen.core: Worker 1 starting
    2016-07-07 00:23:03,052 INFO  jepsen.core: Worker 0 starting
    2016-07-07 00:23:03,051 INFO  jepsen.core: Worker 3 starting
    2016-07-07 00:23:04,057 INFO  jepsen.util: 4	:invoke	:add	2
    2016-07-07 00:23:04,058 INFO  jepsen.util: 0	:invoke	:add	3
    2016-07-07 00:23:04,057 INFO  jepsen.util: 3	:invoke	:add	4
    2016-07-07 00:23:04,058 INFO  jepsen.util: 1	:invoke	:add	0
    2016-07-07 00:23:04,057 INFO  jepsen.util: 2	:invoke	:add	1
    2016-07-07 00:23:04,084 INFO  jepsen.util: 1	:ok	:add	0
    2016-07-07 00:23:04,085 INFO  jepsen.util: 2	:ok	:add	1
    2016-07-07 00:23:04,085 INFO  jepsen.util: 3	:ok	:add	4
    2016-07-07 00:23:04,085 INFO  jepsen.util: 4	:ok	:add	2
    2016-07-07 00:23:04,085 INFO  jepsen.util: 0	:ok	:add	3
    2016-07-07 00:23:05,087 INFO  jepsen.util: 2	:invoke	:add	5
    2016-07-07 00:23:05,087 INFO  jepsen.util: 1	:invoke	:add	6
    2016-07-07 00:23:05,087 INFO  jepsen.util: 3	:invoke	:add	9
    2016-07-07 00:23:05,087 INFO  jepsen.util: 4	:invoke	:add	7
    2016-07-07 00:23:05,087 INFO  jepsen.util: 0	:invoke	:add	8
    2016-07-07 00:23:05,090 INFO  jepsen.util: 3	:ok	:add	9
    2016-07-07 00:23:05,091 INFO  jepsen.util: 2	:ok	:add	5
    2016-07-07 00:23:05,091 INFO  jepsen.core: Worker 3 done
    2016-07-07 00:23:05,091 INFO  jepsen.core: Worker 2 done
    2016-07-07 00:23:05,091 INFO  jepsen.util: 1	:ok	:add	6
    2016-07-07 00:23:05,091 INFO  jepsen.util: 0	:ok	:add	8
    2016-07-07 00:23:05,091 INFO  jepsen.core: Worker 1 done
    2016-07-07 00:23:05,091 INFO  jepsen.util: 4	:ok	:add	7
    2016-07-07 00:23:05,091 INFO  jepsen.core: Worker 0 done
    2016-07-07 00:23:05,092 INFO  jepsen.core: Worker 4 done
    2016-07-07 00:23:05,095 INFO  cassandra.batch: Tearing down client with conn #object[com.datastax.driver.core.SessionManager 0x7e68e49 com.datastax.driver.core.SessionManager@7e68e49]
    2016-07-07 00:23:05,095 INFO  cassandra.batch: Tearing down client with conn #object[com.datastax.driver.core.SessionManager 0x2519f886 com.datastax.driver.core.SessionManager@2519f886]
    2016-07-07 00:23:05,096 INFO  cassandra.batch: Tearing down client with conn #object[com.datastax.driver.core.SessionManager 0x68fc1782 com.datastax.driver.core.SessionManager@68fc1782]
    2016-07-07 00:23:05,095 INFO  cassandra.batch: Tearing down client with conn #object[com.datastax.driver.core.SessionManager 0x35c1cbd0 com.datastax.driver.core.SessionManager@35c1cbd0]
    2016-07-07 00:23:05,099 INFO  cassandra.batch: Tearing down client with conn #object[com.datastax.driver.core.SessionManager 0x5343acea com.datastax.driver.core.SessionManager@5343acea]
    2016-07-07 00:23:05,170 INFO  jepsen.core: Run complete, writing
    2016-07-07 00:23:05,178 INFO  carly.hacks: SAFERUN ((jepsen.store/write-results! test))
    2016-07-07 00:23:05,179 INFO  carly.hacks: SAFERUN ((jepsen.store/write-fressian! test))
    2016-07-07 00:23:05,179 INFO  carly.hacks: SAFERUN ((jepsen.store/write-history! test))
    2016-07-07 00:23:05,179 INFO  carly.hacks: SAFERUN ((jepsen.store/update-symlinks! test))
    2016-07-07 00:23:05,186 INFO  jepsen.store: Wrote /home/ubuntu/carly_git/carly/store/sanity-check/20160707T002215.000Z/history.txt
    2016-07-07 00:23:05,192 INFO  jepsen.store: Wrote /home/ubuntu/carly_git/carly/store/sanity-check/20160707T002215.000Z/results.edn
    2016-07-07 00:23:05,201 INFO  carly.hacks: exception of type java.nio.file.NoSuchFileException for: ((jepsen.store/update-symlinks! test))
    2016-07-07 00:23:05,206 INFO  jepsen.core: Analyzing
    2016-07-07 00:23:05,207 INFO  carly.checkers: happy checker always happy :)
    2016-07-07 00:23:05,207 INFO  scylla.checkers: verifying scyllas are alive. bootstrapped nodes are #{}
    2016-07-07 00:23:06,324 INFO  jepsen.core: Analysis complete
    2016-07-07 00:23:06,324 INFO  carly.hacks: SAFERUN ((jepsen.store/write-history! test))
    2016-07-07 00:23:06,324 INFO  carly.hacks: SAFERUN ((jepsen.store/update-symlinks! test))
    2016-07-07 00:23:06,324 INFO  carly.hacks: SAFERUN ((jepsen.store/write-fressian! test))
    2016-07-07 00:23:06,324 INFO  carly.hacks: SAFERUN ((jepsen.store/write-results! test))
    2016-07-07 00:23:06,325 INFO  carly.hacks: exception of type java.nio.file.NoSuchFileException for: ((jepsen.store/update-symlinks! test))
    2016-07-07 00:23:06,325 INFO  jepsen.store: Wrote /home/ubuntu/carly_git/carly/store/sanity-check/20160707T002215.000Z/history.txt
    2016-07-07 00:23:06,336 INFO  jepsen.store: Wrote /home/ubuntu/carly_git/carly/store/sanity-check/20160707T002215.000Z/results.edn
    2016-07-07 00:23:06,337 INFO  scylla.distributions.centos7docker: SAFERUN ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,337 INFO  scylla.distributions.centos7docker: SAFERUN ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,337 INFO  scylla.distributions.centos7docker: SAFERUN ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,337 INFO  scylla.distributions.centos7docker: SAFERUN ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,337 INFO  scylla.distributions.centos7docker: SAFERUN ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,438 INFO  scylla.distributions.centos7docker: :172.17.0.5 :finish @ 2016-07-07 00:23:06
    2016-07-07 00:23:06,438 INFO  scylla.distributions.centos7docker: :172.17.0.3 :finish @ 2016-07-07 00:23:06
    2016-07-07 00:23:06,438 INFO  scylla.distributions.centos7docker: :172.17.0.6 :finish @ 2016-07-07 00:23:06
    2016-07-07 00:23:06,438 INFO  scylla.distributions.centos7docker: :172.17.0.2 :finish @ 2016-07-07 00:23:06
    2016-07-07 00:23:06,438 INFO  scylla.distributions.centos7docker: :172.17.0.4 :finish @ 2016-07-07 00:23:06
    2016-07-07 00:23:06,439 INFO  scylla.distributions.centos7docker: :172.17.0.4 writing logs to  /tmp/scylla.log 2016-07-07 00:22:24 - 2016-07-07 00:23:06
    2016-07-07 00:23:06,439 INFO  scylla.distributions.centos7docker: :172.17.0.2 writing logs to  /tmp/scylla.log 2016-07-07 00:22:24 - 2016-07-07 00:23:06
    2016-07-07 00:23:06,439 INFO  scylla.distributions.centos7docker: :172.17.0.3 writing logs to  /tmp/scylla.log 2016-07-07 00:22:24 - 2016-07-07 00:23:06
    2016-07-07 00:23:06,439 INFO  scylla.distributions.centos7docker: :172.17.0.6 writing logs to  /tmp/scylla.log 2016-07-07 00:22:24 - 2016-07-07 00:23:06
    2016-07-07 00:23:06,439 INFO  scylla.distributions.centos7docker: :172.17.0.5 writing logs to  /tmp/scylla.log 2016-07-07 00:22:24 - 2016-07-07 00:23:06
    2016-07-07 00:23:06,568 INFO  scylla.distributions.centos7docker: exception of type java.lang.ArrayIndexOutOfBoundsException for: ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,568 INFO  scylla.distributions.centos7docker: exception of type java.lang.ArrayIndexOutOfBoundsException for: ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,570 INFO  scylla.distributions.centos7docker: exception of type java.lang.ArrayIndexOutOfBoundsException for: ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,571 INFO  scylla.distributions.centos7docker: exception of type java.lang.ArrayIndexOutOfBoundsException for: ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,573 INFO  scylla.distributions.centos7docker: exception of type java.lang.ArrayIndexOutOfBoundsException for: ((record-time :finish node) (let [logfile (create-logs! node) local-store (str (jepsen.store/path! test (name node) scylla.log))] (jepsen.control/download logfile local-store)))
    2016-07-07 00:23:06,573 INFO  carly.hacks: SAFERUN ((original-snarf-logs! test))
    2016-07-07 00:23:06,581 INFO  jepsen.core: Everything looks good! ヽ(‘ー`)ノ

    {:happy {:valid? true, :happy true},
     :verify-scylla-lives {:valid? true,
                           :scylla-running ([:172.17.0.6 true]
                                            [:172.17.0.5 true]
                                            [:172.17.0.4 true]
                                            [:172.17.0.3 true]
                                            [:172.17.0.2 true])},
     :valid? true}


    Ran 1 tests containing 1 assertions.
    0 failures, 0 errors.
    

If this worked, your setup is probably OK. The sanity test has a `happy` checker, that doesn't really check anything, and also the `verify-scylla-lives` checker - that verifies that none of the scylla instances crashed during the test.

Of course, when running any test other that `:sanity`, real checkers will be used.

## Running More Tests

Running all of the tests takes quite a bit of time. You can have a shorter run if you run one test from each test namespace using:

    $ lein test :first-in-file

Also, we currently have good experience using this subest, which includes quite a few test

    $ lein test :no-slow

## Producing JUnit output format

You can have JUnit style reports if you run `lein test2junit` instead of `lein test` everywhere.
