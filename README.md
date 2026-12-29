# Legacy32 Emulator

Independent, experimental iPhone/iPad ARMv7 compatibility build from the MPL-2.0 iDared32bit v1.6.1 source, itself based on touchHLE. This is not endorsed by those projects.

No games, credentials, or signing certificates are included. Import separately obtained authorized app bundles after signing the generated IPA yourself. Game compatibility is not guaranteed. The release in this repository is unsigned.

## Build
Open Actions → Build unsigned IPA → Run workflow. The standard public macOS runner is used. Download the artifact (ZIP) and extract Legacy32-v1.6.1.ipa. Sign it normally for your own device, retaining supported entitlements if needed. No JIT is required by the upstream ARM interpreter.

## Source and licensing
The exact upstream source is [v1.6.1, commit 5df86d427715fab5b311595bf31ac5023b5c7458](https://github.com/iDared32bit-emu/iDared32bit/tree/5df86d427715fab5b311595bf31ac5023b5c7458). Its [MPL-2.0 license](https://github.com/iDared32bit-emu/iDared32bit/blob/v1.6.1/LICENSE), contributor notices and third-party notices remain intact. This repository's build script documents all modifications and generates independent branding; code changes are licensed MPL-2.0. Upstream guest library corresponding source links are in [dylibs/README.md](https://github.com/iDared32bit-emu/iDared32bit/blob/v1.6.1/dylibs/README.md). No proprietary upstream branding is included in the IPA. Respect the licenses of all bundled components.

This is a compatibility experiment, not a guarantee that a particular game will start. Use only apps you are authorized to use.
