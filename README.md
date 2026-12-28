# interactor-motion-creation-guest

Text-to-motion and style-driven motion models run on the sandbox's ggml runtime as a guest program, for fitting a dress in motion.

This repository is a fork of [interactor-motion-guest](https://github.com/V-Sekai-fire/interactor-motion-guest), and it builds the same `motion.elf`.

## What it is for

The guest generates body motion inside the sandbox from a prompt or a style, so a garment can be checked for clipping while the avatar moves. A Lean route table maps every input of the headset's controller profile to a motion or a named use, and it does not build while any input lacks a route. [RFD66606-2277](https://github.com/V-Sekai-fire/manuals-weftspun/tree/main/rfd/2277-curvenet-cage-refit-and-unified-expressions-in-modular-avatar) owns the in-motion fit.

## Build and run

```sh
tools/build.sh --out build
```

This writes the ELF with a list of the commits it was built against and the licences of what is linked into it. It finds `contract-runtime-guest` and `repository-riscv64-sysroot` through `GUEST_RUNTIME_ROOT` and `RISCV64_SYSROOT`, or under `WEFT_ROOT`, the goal manifest's workspace.

The guest program builds from this checkout, its vendored model ports and the goal manifest's sibling checkouts of `contract-runtime-guest`, `contract-ggml-rd`, `ggml` and `repository-riscv64-sysroot`. It then runs under the sandbox's emulator, natively translated and interpreted, and the two runs must agree:

```sh
elixir tools/build.exs
elixir tools/check_bintr.exs --elf=build/rv64/motion.elf
```

The route table builds on its own:

```sh
cd routes
lake build
```

## Status

This repository is archived. The work goes on in [interactor-motion-guest](https://github.com/V-Sekai-fire/interactor-motion-guest).

The `guest` workflow builds `motion.elf` and compares its translated and interpreted runs. Releases come from `interactor-motion-guest`.

## Licence

MIT. See [LICENSE](LICENSE). The vendored motion model ports are Apache-2.0.