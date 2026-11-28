# OpenE2EE design

This repository is `@open-e2ee/design`: the carrier mark, tokens, typography,
and the `oe-design` CLI. The OpenE2EE workspace instructions also apply here.

## Checks

Development needs Node.js 22 or later and `rsvg-convert` from librsvg. Run
these commands before you open a pull request:

```bash
npm run check
npm run pack:check
bash scripts/verify-design-contract.sh
```

`npm run check` builds, tests, and then fails if a generated file differs from
the committed file. Commit the generated distribution with the source change.

Pull requests target `main`, and CI runs on each pull request. Each condition
of the design contract must pass.

## Delivery

Consumers install a pinned GitHub release tag. A tag install runs no build
step, so the committed distribution must be current at each tag.
