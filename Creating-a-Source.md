
In Zenoh-Flow, a Source _fetches_ data from the outside world in order to process them. A prime
example would be the temperature and the humidity captured by a sensor.

There are — for now — two ways to create a Source in Zenoh-Flow, depending on the programming
language you favor:
- a shared library (Rust)
- a script (Python)

## Shared library

Assuming you want to create a Source called `my-source`, enter the following in a terminal:

```
cargo new --lib my-source
```

Modify the `Cargo.toml` to add these dependencies:

```toml
[dependencies]
async-trait = "0.1.50"  # Zenoh-Flow’s nodes traits are asynchronous
zenoh-flow = { git = "https://github.com/ZettaScaleLabs/zenoh-flow.git", branch = "dev/v0.4.0" }
```

⚠️ _Once we release 0.4.0 on crates.io, the Zenoh-Flow dependency will simply be `zenoh-flow =
"0.4"`._

Now modify `lib.rs` to (i) implement the Zenoh-Flow traits and (ii) include your logic.

Below you can find commented boilerplate code to do (i).

```rust
use async_trait::async_trait;
use zenoh_flow::prelude::*;

// MySource is where you implement your business' logic. `Output` is a structure provided by
// Zenoh-Flow through which you send `Data` to the next node in your data flow.
//
// The way to pass an `Output` is through a Factory --- see below.
//
// That structure is the place where a state can be saved. For concurrency reasons, the state must
// implement `Send` and `Sync` (`Arc` and `Mutex` structures can be helpful, in particular their
// `async_std` variant).
struct MySource {
    output: Output,
}

#[async_trait]
impl Node for MySource {
    async fn iteration(&self) -> Result<()> {
        // Add your business logic here, the ultimate step is to produce a structure that implements
        // the `ZFData` trait.
        let data = todo!();
        self.output
            .send_async(Data::from(data), None)
            .await
    }
}

// `MySourceFactory` is how Zenoh-Flow will "produce" `MySource`.
//
// Currently Zenoh-Flow does not reuse a Factory if the same node is used several times in the
// same data flow. However this is a planned feature that would also allow you to leverage a
// state to span different nodes.
struct MySourceFactory;

#[async_trait]
impl SourceFactoryTrait for RandomSourceFactory {
    async fn new_source(
        &self,
        // The `context` provides information about the Zenoh-Flow daemon on which the generated
        // node MySource will be executed.
        context: &mut Context,
        // The `configuration`(1) is a re-export of `serde_json::Value`(2). It behaves as a
        // dictionary and allows accessing configuration variables defined in the descriptor.
        configuration: &Option<Configuration>,
        // The `Outputs` are encapsulated `flume::Senders` that were created by Zenoh-Flow. It is
        // a HashMap whose keys match what was defined in the descriptor file.
        mut outputs: Outputs,
    ) -> Result<Option<Arc<dyn Node>>> {
        let output = outputs.take("output").unwrap();

        Ok(Some(Arc::new(RandomSource { output })))
    }
}

// The `export_source_factory!` macro is required to properly expose the symbol and information
// about the version of the Rust compiler and Zenoh-Flow, to Zenoh-Flow.
//
// It allows Zenoh-Flow to detect, at runtime, a version mismatch between the Zenoh-Flow daemon and
// the shared library (be it on the version of the Rust compiler or of Zenoh-Flow itself).
export_source_factory!(register);

fn register() -> Result<Arc<dyn SourceFactoryTrait>> {
    Ok(Arc::new(RandomSourceFactory) as Arc<dyn SourceFactoryTrait>)
}
```

(1): [Configuration](https://github.com/eclipse-zenoh/zenoh-flow/wiki/Configuration-(v0.4.0))
(2): [serde_json::Value](https://docs.rs/serde_json/latest/serde_json/enum.Value.html)


## Python script

TODO: Add a reference to the auto-generated Python docs.