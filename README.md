# biri-shaders

**biri-shaders** is a fork of [Biri](https://github.com/barrulus/biri) that combines its features with the shader system from [niri-shaders](https://github.com/Sileyesi/niri-shaders).

The project preserves Biri's functionality while adding support for custom GLSL shaders on windows and shader effects from niri-shaders.

## Features

- All major features of [Biri](https://github.com/barrulus/biri).
- Shaders for individual windows.
- Custom GLSL shader support.
- Shader effects and presets from niri-shaders.
- Shader pipeline support.

## Installation and building

Make sure you have all dependencies required to build the original Niri.

```bash
git clone https://github.com/228bobi4/biri-shaders 
cd biri-shaders
cargo build --release
sudo mv ./target/release/niri /usr/bin/niri
```

## Configuration

biri-shaders uses the Niri configuration format and preserves compatibility with Biri settings.

Additional configuration options from niri-shaders are available for window shaders.

**Note:** Biri's `shader` option for scoped shaders has been renamed to `scoped-shader` to avoid conflicts with the window shader system from niri-shaders.

## Credits

- [Biri](https://github.com/barrulus/biri)
- [niri-shaders](https://github.com/Sileyesi/niri-shaders)
- [Niri](https://github.com/YaLTeR/niri)
