# bidama-keiyu

keiyu (経由): by way of — run one command with every proxy variable naming a relay, set for that child alone (exec_into), so a destination-locked relay is reached per command and never through a global environment

keiyu (経由): a blue bidama: by way of — run one command with every proxy variable naming a relay, set for that child alone (exec_into), so a destination-locked relay is reached per command and never through a global environment

## Use

In a project's Bluefile:

```
source("bidama-keiyu", "github:pleme-io/bidama-keiyu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("keiyu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/keiyu/keiyu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/keiyu` with its history.
