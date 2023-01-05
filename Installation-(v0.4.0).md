Zenoh-Flow is, for now, built from sources.

## Requirements

The following dependencies are required:
- git
- Rust: https://www.rust-lang.org/tools/install
- Zenoh: https://zenoh.io/docs/getting-started/installation/
- (optional -- for Zenoh-Flow Python bindings) Python 3: https://www.python.org/downloads/


## Configuring and starting Zenoh

Zenoh-Flow uses Zenoh under the hood for the interactions between Zenoh-Flow daemons and the command
line tool. To make these interactions possible, at least one Zenoh router in your network must have
a storage subscribing on specific key expressions. So before building Zenoh-Flow let us start a
Zenoh router.

The following configuration satisfies these requirements:

```json
{
    "listen":{
        "endpoints":["tcp/0.0.0.0:7887"]
    },
    "plugins_search_dirs":["/usr/lib/"],
    "plugins": {
        "storage_manager": {
            "storages": {
                "zfrpc": {
                    "key_expr":"zf/runtime/**",
                    "volume": "memory",
                },
                "zf":{
                    "key_expr":"zenoh-flow/**",
                    "volume": "memory",
                }
            }
        }
    }
}
```

Put this in, for instance, `$HOME/.config/zenoh/zenoh.json` and then open a terminal and start
Zenoh:

```bash
zenohd -c $HOME/.config/zenoh/zenoh.json
```

(Optional) If you want to see additional logging information you can prepend the previous command
with `RUST_LOG=debug`.

```bash
RUST_LOG=debug zenohd -c $HOME/.config/zenoh/zenoh.json
```


## Building Zenoh-Flow

```bash
git clone https://github.com/eclipse-zenoh/zenoh-flow \
&& cd zenoh-flow \
&& cargo build --release --all-targets
```

This will produce two executables:
1. `zenoh-flow-daemon`: a background process that will execute your data flow.
2. `zfctl`: a command line tool to interact with Zenoh-Flow daemons.


## Configuring and starting a Zenoh-Flow daemon

In the Zenoh-Flow git repository you cloned, there is the file
`zenoh-flow/zenoh-flow-daemon/etc/runtime.yaml` which contains the following:

```yaml
    name: zenoh-flow-daemon-0
    pid_file: /var/zenoh-flow/runtime.pid
    path: /etc/zenoh-flow
    extensions: /etc/zenoh-flow/extensions.d
    zenoh_config: /etc/zenoh-flow/zenoh-daemon.json
    worker_pool_size: 4
```

:warning: The line `zenoh_config: /etc/zenoh-flow/zenoh-daemon.json` tells the daemon where to
locate the configuration file that tells it where and how to connect to a Zenoh router.

We provide a file in the same folder `zenoh-flow/zenoh-flow-daemon/etc/zenoh-daemon.json` that
contains:

```json
{
    "listen":{
        "endpoints":["tcp/0.0.0.0:7997"],
    },
    "mode":"peer",
}
```

:warning: **You need to make sure that (i) the path of `zenoh_config` and (ii) the value
for the `endpoints` key are correct.**

Once the values are correct you can open a new terminal and start a Zenoh-Flow daemon:

```bash
./target/release/zenoh-flow-daemon -c ./zenoh-flow/zenoh-flow-daemon/etc/runtime.yaml
```

:warning: If you want to start several Zenoh-Flow daemons on the same host, you need to create as
many `runtime.yaml` configuration files and, for each, you need to at least change the `name` key.
If you do not provide any `name` in the configuration file, Zenoh-Flow will by default take the
value of the `$HOST` environment variable.


## Configuring and starting `zfctl`

Let us preface this section by saying that _you do not need_ to have a Zenoh-Flow daemon running on
the same host as `zfctl`.

The command-line tool `zfctl` is meant to be used by _client devices_ to interact with Zenoh-Flow
daemons through Zenoh. So the only requirement is for `zfctl` to be able to talk to a Zenoh router
that is connected to some Zenoh-Flow daemons and that was configured with the correct storages (see
the section "Configuring and starting Zenoh").

To connect `zfctl` to Zenoh, we provide the file `zenoh-flow/zfctl/.config/zfctl-zenoh.json` that
contains:

```json
{
    "connect":{
        "endpoints":["tcp/0.0.0.0:7887"],
    },
    "mode":"client",
}
```

:warning: **Check that the value for the `endpoints` key is correct.**

Assuming that you started everything on the same machine, you can open a terminal and enter:

```bash
./target/release/zfctl list runtimes
```

Which should output something similar to this:

```
+--------------------------------------+----------------------+--------+
| UUID                                 | Name                 | Status |
+--------------------------------------+----------------------+--------+
| 73ee4d1f-d3ac-4688-ad8c-724bb3d551ba | zenoh-flow-daemon-0  | Ready  |
+--------------------------------------+----------------------+--------+
```

If you do have this output then you now have a working installation of Zenoh-Flow and your machine!

## (Optional) Zenoh-Flow Python

If you would like to implement your nodes in Python instead of Rust, you have to perform additional
steps that are detailed here: https://github.com/ZettaScaleLabs/zenoh-flow-python/tree/wip/0.4

In short, you need to:
- compile the specific wrappers we created,
- tell Zenoh-Flow about these wrappers via an "extension" file.

## Get nightly releases

If you are not interested in building Zenoh Flow, and you are running an apt-based system (i.e., Debian or Ubuntu),
you can add the nightly APT repository and install Zenoh Flow with your package manager.

```
echo "deb [trusted=yes] https://download.eclipse.org/zenoh/zenoh-flow/debian-repo/nightly/ /" | sudo tee -a /etc/apt/sources.list.d/zenoh-flow.list > /dev/null
sudo apt update
sudo apt install zenoh-flow-daemon zfctl
```

Then you can start the daemon with `zenoh-flow-daemon`.