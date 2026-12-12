# Sandshrew

Yet another sand game. You can play the web version here: [https://shetr.github.io/sandshrew/](https://shetr.github.io/sandshrew/). Heavily inspired by [Sandspiel](https://github.com/MaxBittker/sandspiel) and [Noita](https://noitagame.com/).

## Build web app

First update the packages:

```bash
npm update
```

Install rust. Then add the wasm32-unknown-unknown target, install wasm-bindgen and wasm-opt:

```bash
rustup target add wasm32-unknown-unknown
cargo install -f wasm-bindgen-cli --version 0.2.100
npm install -g wasm-opt
```

Then run build:

```bash
npm run build
```