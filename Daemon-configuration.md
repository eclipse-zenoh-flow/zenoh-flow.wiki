To run, a Zenoh-Flow needs the following information:

- _(optional)_ `name`: the name to associate to this daemon. If none is given it will default to
  the value of the environment variable `$HOSTNAME`.  
  :bulb: It is recommended to provide a name as it is what the [mapping][Mapping] section relies on
  to associate a node to a runtime. It becomes mandatory to provide one when several Zenoh-Flow
  daemons are running on the same host machine.

- `pid_file`: where, when it is running, the _Process ID_ of the daemon can be found.

- `path`: reserved for later usage, it is unused now.

- `extensions`: the path where the daemon can find the extensions files required to run nodes
  implemented in a programming language other than Rust (namely [Python][Zenoh-Flow-Python]).

- `zenoh_config`: where and how the daemon can connect to a running zenohd.

- `worker_pool_size`: the number of workers that process data flow instantiations. These workers are
  not responsible for running nodes but to orchestrate the deployment of data flows. We suggest
  leaving this number to its default value.
  
Below is an example configuration:

```yaml
name: zenoh-flow-daemon-0
pid_file: /var/zenoh-flow/runtime.pid
path: /etc/zenoh-flow
extensions: /etc/zenoh-flow/extensions.d/
zenoh_config: /etc/zenoh-flow/zenoh-daemon.json
worker_pool_size: 4
```

[Mapping]: https://github.com/eclipse-zenoh/zenoh-flow/wiki/Data-flow-descriptor#optional-mapping 
[Zenoh-Flow-Python]: https://github.com/ZettaScaleLabs/zenoh-flow-python
