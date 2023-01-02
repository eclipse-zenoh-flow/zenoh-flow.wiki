In Zenoh-Flow, a Sink receives data from upstream Sources or Operators. A Sink typically connects a
data flow to the "outside world": by, for example, writing the result of previous computations to a
database. In the object detection pipeline scenario, the Sink would be the node that outputs what
was detected.

There are — for now — two ways to create a Sink in Zenoh-Flow, depending on the programming
language you favor:
- A shared library (Rust).
- A script (Python).

For Zenoh-Flow to be able to load our Sink, it must be accompanied by a descriptor.

## Descriptor

The content of the descriptor is relatively straight-forward, it must specify:
1. an id (for display purposes),
1. _[optional]_ some [configuration](https://github.com/eclipse-zenoh/zenoh-flow/wiki/Configuration-(v0.4.0)),
1. _[optional]_ some [vars](https://github.com/eclipse-zenoh/zenoh-flow/wiki/Vars-(v0.4.0)),
1. its input(s) --- i.e. the data it requires,
1. an uri --- i.e. where to find its actual implementation.

Below is a descriptor fit for the code we are going to write next:

```yaml
id: my-sink

# This configuration is not used and serves as an example.
configuration:
  value: not-used

# This vars section is not used and serves as an example.
vars:
  FOO: not-used
  
inputs:
  - id: input
    type: String

# Linux:
uri: file:///absolute/path/to/the/implementation/libmy_operator.so
# MacOS:
# uri: file:///absolute/path/to/the/implementation/libmy_operator.dylib
# Windows:
# uri: file:///absolute/path/to/the/implementation/my_operator.dll
```

## Shared library

Assuming you want to create a Sink called `my-sink`, enter the following in a terminal:

```
cargo new --lib my-sink
```

Modify the `Cargo.toml` to add these dependencies and tell rustc that you want a library that can
be dynamically loaded:

```toml
[dependencies]
async-trait = "0.1.50"  # Zenoh-Flow’s nodes traits are asynchronous
zenoh-flow = { git = "https://github.com/ZettaScaleLabs/zenoh-flow.git", branch = "dev/v0.4.0" }

[lib]
crate-type=["cdylib"]
```

⚠️ _Once we release 0.4.0 on crates.io, the Zenoh-Flow dependency will simply be `zenoh-flow =
"0.4"`._

Now modify `lib.rs` to (i) implement the Zenoh-Flow traits and (ii) include your logic.

Below you can find commented boilerplate code to do (i).

```rust
use async_trait::async_trait;
use zenoh_flow::prelude::*;

// MySink is where you implement your business' logic.
//
// `Input` is a structure provided by Zenoh-Flow through which you receive data from upstream nodes.
// The way to pass an `Input` is through its Constructor --- see below.
//
// That structure is also where a state can be saved. For concurrency reasons, the state must
// implement `Send` and `Sync` (`Arc` and `Mutex` structures can be helpful, in particular their
// `async_std` variant).
//
// The `export_sink` macro is required to properly expose the symbol and information about the
// version of the Rust compiler and Zenoh-Flow, to Zenoh-Flow.
//
// It allows Zenoh-Flow to detect, at runtime, a version mismatch between the Zenoh-Flow daemon and
// the shared library (be it on the version of the Rust compiler or of Zenoh-Flow itself).
#[export_sink]
struct MySink {
    input: Input<String>,
}

#[async_trait]
impl Node for MySink {
    async fn iteration(&self) -> Result<()> {
        // Add your business logic here.
        let data_to_process = self.input.recv().await?;
        println!("This is what was received: {:?}", data_to_process);
    }
}

#[async_trait]
impl Sink for MySink {
    async fn new(
        // The `context` provides information about the Zenoh-Flow daemon on which the generated
        // node MyOperator will be executed.
        context: Context,
        // The `configuration`(1) is a re-export of `serde_json::Value`(2). It behaves as a
        // dictionary and allows accessing configuration variables defined in the descriptor.
        configuration: Option<Configuration>,
        // The `Inputs` are encapsulated `flume::Receivers` created by Zenoh-Flow. It is a HashMap
        // whose keys match what was defined in the descriptor file.
        mut inputs: Inputs,
    ) -> Result<Self> {
        let input = inputs.take("input").expect("No input named 'input' found");
        Ok(MySink { input })
    }
}
```

(1): [Configuration](https://github.com/eclipse-zenoh/zenoh-flow/wiki/Configuration-(v0.4.0))
(2): [serde_json::Value](https://docs.rs/serde_json/latest/serde_json/enum.Value.html)


## Python script

TODO: Add a reference to the auto-generated Python docs.