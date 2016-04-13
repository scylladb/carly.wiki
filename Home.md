# Carly - Testing ScyllaDB Using Jepsen

Carly is a Clojure project designed to run [Jepsen](https://github.com/aphyr/jepsen) tests on [Scylla](https://github.com/scylladb/scylla), 
in order to test its performance under various network failure scenarios.

## Setup

Use the AWS image _ami-321ed952_ and launch a `c4.8xlarge` instance. This image has two volumes, one for the root filesystem and an additional, large (`250G`) volume for running `scylla` servers in [lxd](https://linuxcontainers.org/lxd/getting-started-cli) containers.

The image comes with five running Fedora22 containers, you can see them like so:

`$ lxc list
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
`
