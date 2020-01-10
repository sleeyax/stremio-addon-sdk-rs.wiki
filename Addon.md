## Project setup
Create a new Rust project using cargo: `cargo new --bin my-awesome-addon`.

Open your `Cargo.toml` file and add the following dependencies:
```toml
[dependencies]
stremio-core = { git = "https://github.com/stremio/stremio-core" }
stremio-addon-sdk = {git = "https://github.com/sleeyax/stremio-addon-sdk/"}
semver = "*"
futures = "0.1"
tokio = { version = "0.2", features = ["full"] }
```

That's it!

## Building an addon
Here's some code for starters:
```rust
use stremio_addon_sdk::server::serve_http;
use stremio_addon_sdk::server::ServerOptions;
use stremio_addon_sdk::builder::Builder;

use stremio_core::types::addons::{Manifest, ManifestResource, ManifestCatalog, ManifestExtra, ResourceResponse, ResourceRef};

use futures::future;
use semver::Version;

#[tokio::main]
async fn main() {
    // build the manifest
    let manifest =  Manifest {
        id: String::from("com.tutorial.addon"),
        name: String::from("Rust Tutorial Addon"),
        version: Version::new(1, 0, 0),
        resources: vec![
            ManifestResource::Short(String::from("catalog")),
            ManifestResource::Short(String::from("stream"))
        ],
        types: vec![String::from("movie"), String::from("series")],
        catalogs: vec![
            ManifestCatalog {
                type_name: String::from("movie"),
                id: String::from("my-aweome-movies"),
                name: Some(String::from("Rust tutorial addon")),
                extra: ManifestExtra::default()
            }
        ],
        id_prefixes: Some(vec![String::from("tt")]),
        description: Some(String::from("Rust tutorial addon")),
        background: Some(String::from("https://i.imgur.com/P3JQEmD.jpg")),
        logo: Some(String::from("https://i.imgur.com/M6pQlDh.jpg")),
        contact_email: None,
        addon_catalogs: vec![],
        behavior_hints:  Default::default()
    };

    // build the addon interface
    let interface = Builder::new(manifest)
        .define_catalog_handler(|_resource: &ResourceRef| {
            // define your catalogs here
            // ...
            Box::new(future::ok(ResourceResponse::Metas {metas: vec![]}))
        })
        .define_stream_handler(|_resource: &ResourceRef| {
            // get your streams here
            // ...
            Box::new(future::ok(ResourceResponse::Streams {
                streams: vec![] 
            }))
        })
        //.define_meta_handler(handler: Handler)
        //.define_subtitles_handler(handler: Handler)
        .build();

    // HTTP server settings
    let options = ServerOptions {
        cache_max_age: 24 * 3600 * 7, // cache all responses for 7 days
        port: 1337
    };

    // runs HTTP server forever using tokio
    serve_http(interface, options);
}
```

This should be enough to get you started! For a more complete example, take a look at the [example addon](https://github.com/sleeyax/stremio-addon-sdk/tree/master/example-addon).