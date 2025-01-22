**Table of Contents**

- [Zenoh-Flow Daemon Configuration File](#zenoh-flow-daemon-configuration-file)
- [Setting the Zenoh-Flow Daemon UUID](#setting-the-zenoh-flow-daemon-uuid)

---


To start a Zenoh-Flow Daemon, at least a _name_ must be given. This name is a human-readable chain of characters that is meant to facilitate interactions.

The command below starts a Zenoh-Flow Daemon named `alice`:

```shell
cargo run -p zfctl -- daemon start alice
```

It is also possible to pass this information through a configuration file that additionally allows specifying the path to _extensions_: shared libraries that enable executing nodes implemented in another programming langage than Rust (for instance, in [Python][Zenoh-Flow-Python]).

## Zenoh-Flow Daemon Configuration File

This file contains the following fields:
- a `name`: the name to associate to this daemon.
- _(optional)_ `extensions`: the path where the daemon can find the extensions files.

```yaml
name: zenoh-flow-daemon-0
extensions: /etc/zenoh-flow/extensions.d/
```

The Zenoh-Flow Daemon can then be launched using:

```shell
cargo run -p zfctl -- daemon start -c path/to/configuration.yaml
```

## Setting the Zenoh-Flow Daemon UUID

As you may have noticed, launching for instance `zfctl daemon list`, each Zenoh-Flow Daemon is also attributed a unique identifier. In order to assign a Node to a Zenoh-Flow Daemon, this unique identifier must be specified in the [mapping][Mapping] section of a data flow descriptor.

This identifier is equal to the Zenoh Identifier of the underlying Zenoh Session.

Hence to modify this value, a valid Zenoh configuration should be provided to `zfctl` using the `-z` option.

The following configuration sets the Zenoh Identifier of the Zenoh Session --- and, thus, of the Zenoh-Flow Daemon --- to `11111111111111111111111111111111`.

```json
{
  "id": "11111111111111111111111111111111",
}
```

```shell
cargo run -p zfctl -- -z path/to/zenoh_configuration.json daemon start alice
```

If we launch this command after, you will see this output:

```shell
cargo run -p zfctl -- daemon list
```

```
+----------------------------------+-------+
| Identifier                       | Name  |
+==========================================+
| 11111111111111111111111111111111 | alice |
+----------------------------------+-------+
```

[Mapping]: https://github.com/eclipse-zenoh-flow/zenoh-flow/wiki/Data-flow-descriptor#optional-mapping 
[Zenoh-Flow-Python]: https://github.com/eclipse-zenoh-flow/zenoh-flow-python
