<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# meta-iceoryx2 for NVIDIA Holoscan

This fork provides Yocto recipes for iceoryx2 as used by
[NVIDIA Holoscan SDK](https://github.com/nvidia-holoscan/holoscan-sdk) and
its integrations. The upstream recipe layer is
[Eclipse meta-iceoryx2](https://github.com/eclipse-iceoryx/meta-iceoryx2).
The recipes that require Holoscan-specific changes select their sources
from the [NVIDIA iceoryx2 fork](https://github.com/nvidia-holoscan/iceoryx2).

## Dependencies and supported releases

The recipe layer depends on:

- [openembedded-core](https://git.openembedded.org/openembedded-core)
- `meta-oe` from [meta-openembedded](https://git.openembedded.org/meta-openembedded),
  which also provides GoogleTest for the C++ unit tests.

### Branches and release tags

Each recipe branch's `conf/layer.conf` declares its compatible Yocto series.
Series branches advance when a newer Holoscan SDK release is validated for
the corresponding Yocto series.

| Reference | Role | Yocto series |
| --- | --- | --- |
| [`nvidia`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/nvidia) | Fork documentation and administration, with independent history. | — |
| `holoscan-sdk/master` | Planned Holoscan development branch following `master` of `openembedded-core` and `meta-openembedded` (`meta-oe`). | Current Yocto development series |
| [`holoscan-sdk/blacksail`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/holoscan-sdk/blacksail) | Series branch for the latest validated Holoscan SDK release on Blacksail. | Yocto 6.1 (Blacksail) |
| [`holoscan-sdk/wrynose`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/holoscan-sdk/wrynose) | Series branch for the latest validated Holoscan SDK release on Wrynose. | Yocto 6.0 (Wrynose LTS) |
| `holoscan-sdk-X.Y.Z` | Immutable provider-layer snapshot for a validated SDK release. | See tagged layer metadata |
| [`main`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/main) | General upstream-derived recipe history. | See branch metadata |
| [`blacksail`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/blacksail) | Legacy ref retained for existing checkouts. | Yocto 6.1 (Blacksail) |
| [`wrynose`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/wrynose) | Legacy ref retained for existing checkouts. | Yocto 6.0 (Wrynose LTS) |
| [`master`](https://github.com/nvidia-holoscan/meta-iceoryx2/blob/master/README.md#dependencies-and-supported-releases) | Legacy ref for the documented OpenEmbedded development setup from the Blacksail series. For SDK 5.0.0, use [`holoscan-sdk-5.0.0`](https://github.com/nvidia-holoscan/meta-iceoryx2/tree/holoscan-sdk-5.0.0). | Yocto 6.1 (Blacksail) |

For reproducible distro builds, pin the full provider-layer commit selected
by a validated SDK release tag. The recipes' `SRCREV` values select the
iceoryx2 implementation commits.

## Contributions

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution routes and review
details.

## Security

See [SECURITY.md](SECURITY.md) for private vulnerability reporting.

## License

The recipe layer in this fork is licensed under either the
[Apache License 2.0](LICENSE-APACHE) or the [MIT License](LICENSE-MIT), at
your option.

The documentation on the `nvidia` branch is licensed under the
[Apache License 2.0](LICENSE-APACHE).
