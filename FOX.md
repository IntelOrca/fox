# Fox

Fox is a small fork of [T3 Code](https://github.com/pingdotgg/t3code): the latest **stable**
upstream release plus a few patches. Builds are versioned `<upstream stable>-fox.<n>`
(e.g. `0.1.13-fox.1`) and show a **Fox** pill next to "T3 Code" in the sidebar.

## Install / update

Windows x64 and Linux x64:

```
npm i -g https://github.com/IntelOrca/fox/releases/latest/download/t3.tgz
t3
```

The `t3` launcher downloads the matching CLI from this repository's releases, and `t3 update`
reads them too.

## Patches

Each patch is its own branch on top of the upstream stable tag. `fox` (the default branch) is
the stable tag with every patch merged in.

| Branch | What |
|---|---|
| `patch/fox-release` | Releases come from IntelOrca/fox; `Fox release` workflow |
| `patch/fox-branding` | Fox pill and "T3 Code (Fox)" title on `-fox.` versions |
| `patch/agy-limits` | Antigravity usage limits via `agy` CLI ([upstream #43788](https://github.com/pingdotgg/t3code/pull/43788)) |

## Releasing

Actions → **Fox release** → Run workflow on `fox` with a version such as `0.1.13-fox.2`.
