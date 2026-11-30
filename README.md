<div align="center">

# Taproot Site

Marketing site for Taproot

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE.md)

</div>

## Overview

Taproot Site is the public-facing site for [Taproot](https://taproot.omni.dev), built with [TanStack Start](https://tanstack.com/start) and React.

## Prerequisites

- [Bun](https://bun.sh) 1.3+

## Development

```bash
bun i
bun dev
```

## Brand Kit

The logo, favicons, and app icons come from the Omni product catalog (omni-api owns every product logo), not from hand-kept files. `bun brand:sync` pulls the kit for the `productId` in `src/lib/config/app.config.ts` into `public/brand/`, and the output is committed so builds never depend on the network.

```bash
bun brand:sync
```

Run it again whenever the logo changes in the catalog, then commit `public/brand/` and `public/favicon.ico`. A network failure or unknown product prints a warning and leaves the committed kit in place. The header, landing hero, and 404 page render `/brand/mark.svg`.

## Building

```bash
bun build
bun start
```

## License

The code in this repository is licensed under Apache 2.0, &copy; [Omni LLC](https://omni.dev). See [LICENSE.md](LICENSE.md) for more information.
