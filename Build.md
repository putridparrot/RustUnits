# Build

cargo build --verbose
cargo test --verbose

# Deploy to crates.io

Increase the version in Cargo.toml and merge to main. The Build workflow publishes any version that isn't on crates.io yet, using the trusted publisher set up on crates.io.
