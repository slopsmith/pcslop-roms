# pcslop-roms

Firmware images for the boards that [pcslop](https://github.com/slopsmith/pcslop) emulates.

Clone this repository into pcslop's ROM folder:

```sh
git clone https://github.com/slopsmith/pcslop-roms ~/Library/Application\ Support/pcslop/roms
```

`--roms DIR` or `PCSLOP_ROMS` point pcslop at a clone somewhere else. pcslop finds an image by its size and SHA-256, so file names and folders are only for people.

The images belong to their vendors. They are not covered by pcslop's license.

| File | Board | Version | SHA-256 |
| --- | --- | --- | --- |
| `boards/asus-p4b/1012.bin` | ASUS P4B (i845, Socket 478) | Award 6.00PG, 1012 | `a48f15af3be1753b8fdd7942172f602d45ddca43ec2bd5a6625567b8adae776d` |

Apple's SMC key does not belong here.
