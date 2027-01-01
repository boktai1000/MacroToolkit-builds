# Macro Toolkit with fixes (unofficial builds)

[The official addon](https://github.com/NumyAddon/MacroToolkit) plus the fixes listed below, until they are in an official release. GitHub makes a new build by itself when the author releases a new version or a fix changes.

**Unofficial.** If something breaks, try the [official version](https://github.com/NumyAddon/MacroToolkit) before you report it to the author.

## Newest build: 2.4.2-build.1

[**Download**](https://github.com/boktai1000/MacroToolkit-builds/releases/download/2.4.2-build.1/MacroToolkit-2.4.2-build.1.zip) · Jan 01, 2027, 04:55 UTC · [all builds](https://github.com/boktai1000/MacroToolkit-builds/releases)

Official [2.4.2](https://github.com/NumyAddon/MacroToolkit/releases/tag/v2.4.2) + 1 fix

**Fixes in this build**
- [#101](https://github.com/NumyAddon/MacroToolkit/pull/101) Shorten: leave the code of /run and /script lines alone

## Install and update

- instawow: `instawow install github:boktai1000/MacroToolkit-builds`, from then on `instawow update`
- By hand: unzip `MacroToolkit` and `MacroToolkitIcons` into `_forever_\Interface\AddOns`
- Which build is loaded: `/run print(C_AddOns.GetAddOnMetadata("MacroToolkit","X-Build"))`

## Settings

- **Build right now:** [Actions](https://github.com/boktai1000/MacroToolkit-builds/actions/workflows/build.yml) > Run workflow
- **Leave a fix out or add one:** [edit build.yml](https://github.com/boktai1000/MacroToolkit-builds/edit/main/.github/workflows/build.yml)

## Source and license

All credit for the addon goes to its author: [NumyAddon/MacroToolkit](https://github.com/NumyAddon/MacroToolkit). This build has the same license. [changes.patch](changes.patch) is everything that differs from the official version. Apart from that, only an `X-Build` line is added to the .toc file.
