<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Contributing

Open pull requests for generally applicable Yocto recipe changes in
[Eclipse meta-iceoryx2](https://github.com/eclipse-iceoryx/meta-iceoryx2).
Sign off your commits with `git commit -s`.

Place iceoryx2 source patches next to the recipe that applies them. Give each
patch an `Upstream-Status:` tag for the `patch-status` QA check, following the
[OpenEmbedded patch guidelines](https://docs.yoctoproject.org/contributor-guide/recipe-style-guide.html#patch-upstream-status).

Target `nvidia` for changes to the fork documentation. For Holoscan-specific
recipe changes, target the relevant recipe branch and include the SDK release
line, Yocto series, selected iceoryx2 commit, and validation results.
