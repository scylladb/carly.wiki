# Carly - Testing ScyllaDB Using Jepsen

Carly is a Clojure project designed to run [Jepsen](https://github.com/aphyr/jepsen) tests on [Scylla](https://github.com/scylladb/scylla), 
in order to test its performance under various network failure scenarios.

## Setup

Use the AWS image _ami-321ed952_ and launch a `c4.8xlarge` instance. This image has two volumes, one for the root filesystem and an additional, large (`250G`) volume for running `scylla` servers in [lxd](https://linuxcontainers.org/lxd/getting-started-cli) containers.

The image comes with five running Fedora22 containers, you can see them like so:

