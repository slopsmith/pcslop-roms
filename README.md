# pcslop-roms

Firmware images for the boards and cards that [pcslop](https://github.com/slopsmith/pcslop) emulates.

Clone this repository into pcslop's ROM folder:

```sh
git clone https://github.com/slopsmith/pcslop-roms ~/Library/Application\ Support/pcslop/roms
```

`--roms DIR` or `PCSLOP_ROMS` point pcslop at a clone somewhere else. pcslop finds an image by its size and SHA-256, so file names and folders are only for people.

The images belong to their vendors. They are not covered by pcslop's license.

| File | Hardware | Version | SHA-256 |
| --- | --- | --- | --- |
| `boards/abit-bp6/RU.bin` | ABIT BP6 (i440BX, dual Socket 370) | Award 4.51PG, RU | `6aa88d185cfee0d7ca4f45404464feaef5ef2165f3cd65adc34ed7d43d94f640` |
| `boards/aopen-i945gtm-vhl/1.05.bin` | AOpen i945GTm-VHL (i945GT, Socket M) | Award 6.00PG, 1.05 | `5a3b333463c28865dcb74f9dd40a45f5e138c090ebd410bfc88f071cd441fe18` |
| `boards/apple-imac41/IM41.0055.B08.fd` | Apple iMac4,1 (i945PM, Core Duo) | EFI, IM41.0055.B08 | `d6846a84bc5f8dc31afc381d8a14000c928b5af92613e933fbe74e469c516d1c` |
| `boards/asus-a7v133/1009.bin` | ASUS A7V133 (VIA KT133A, Socket A) | Award Medallion 6.0, 1009 | `8848137ecfb02ac8ce40952ed7baf573b05715523ea639bf7c7a9c42f73da8f2` |
| `boards/asus-p3b-f/1008.004.bin` | ASUS P3B-F (i440BX, Slot 1) | Award Medallion 6.0, 1008 beta 004 | `423abf7157c8a04f0922c0a1b44fee87575e21bfa201111aeb5ace94db1e923c` |
| `boards/asus-p4b/1012.bin` | ASUS P4B (i845, Socket 478) | Award 6.00PG, 1012 | `a48f15af3be1753b8fdd7942172f602d45ddca43ec2bd5a6625567b8adae776d` |
| `boards/asus-p4p800/1019.rom` | ASUS P4P800 (i865PE, Socket 478) | AMIBIOS 8, 1019 | `c49dbdefe4eb0756dc8d1d009362659e379af50432cc4a5551fbc0717d8ac552` |
| `boards/gigabyte-ga-k8n51gmf/F9.bin` | Gigabyte GA-K8N51GMF (nForce 410, Socket 754) | Award 6.00PG, F9 | `d7997eab70cc61e6dc266bdb5c9511d8a8b4848815eff3f79a8e853454b06ea2` |
| `boards/sony-pcv-rx360ds/1004.bin` | Sony VAIO PCV-RX360DS (ASUS CUSL-LV, i815E, Socket 370) | Award Medallion 6.0, 1004 | `11d251282194fab15fb133e4c538bc620a6090137c95cbf2201a553d72c7b0c3` |
| `video/ati-radeon-9700-pro/ATI.9700NP.128.Infineon.021216.rom` | ATI Radeon 9700 Pro 128 MB | 2002-12-16 | `b5f2cc06a65df77736deabc7a4266c40aaf45b8cf5eb9730945ed347f2c6d514` |
| `video/ati-radeon-x1600/Sapphire.X1600Pro.256.Hynix25_060112.rom` | Sapphire Radeon X1600 Pro 256 MB | 2006-01-12 | `50cf8f81052d289476d24c5d744b84ff5f3f4a615d265ce81fe7cd52b7b7b54a` |
| `video/ati-radeon-x300/ATI.X300.128.050808.rom` | ATI Radeon X300 128 MB | 2005-08-08 | `37570861fa2a334839a7e8cc7dedf972f910a11452ee5dd802abb27d9b46992b` |
| `video/nvidia-geforce3/VisionTek.GeForce3.3.20.00.10.02.rom` | VisionTek GeForce 3 64 MB | 3.20.00.10.02 | `3d87adf924e694769696f874503256845d5ed214f74c920e994dff618b6a630c` |

## Files that you add yourself

The Xbox's boot ROM and BIOS contain Microsoft's keys, so this repository does not have them. Put your own copies in `local/`, which Git ignores. The hashes are those of [Redump's](http://redump.org) images.

| File | Contents | SHA-256 |
| --- | --- | --- |
| `local/xbox/mcpx/1.0.bin` | MCPX boot ROM 1.0, 512 bytes | `e99e3a772bf5f5d262786aee895664eb96136196e37732fe66e14ae062f20335` |
| `local/xbox/mcpx/1.1.bin` | MCPX boot ROM 1.1, 512 bytes | `c5824ad228be6513b252fb25822cbacb45faad97fef628febfa1f81fb003c4f6` |
| `local/xbox/bios/3944.bin` | BIOS with kernel 3944, 1 MB | `2bda1753b6e535af95fa9d7f7c6b1ce746f4de3f470856814e63a72d94bcb3b8` |
| `local/xbox/bios/4034.bin` | BIOS with kernel 4034, 1 MB | `6053cec50eea1f246ae830c31a4d0ddc75a0fcc1530c168e125a8995433b65fa` |
| `local/xbox/bios/4817.bin` | BIOS with kernel 4817, 1 MB | `db0587bce6f4708fdc2a07757470495652f85da7e12cc772db1bf45627cf5099` |
| `local/xbox/bios/5101.bin` | BIOS with kernel 5101, 256 KB | `f8b77144401dd403d79a2cb370c141a69db47c5eddf28ab63414e538f03310b6` |
| `local/xbox/bios/5530.bin` | BIOS with kernel 5530, 256 KB | `d4873903998fa997307bba3183a2f408558ec11c1f9da9a78bee021082d5c9b5` |
| `local/xbox/bios/5713.bin` | BIOS with kernel 5713, 256 KB | `fcde15fdefeb8b585758e8068626ef7fcb4fff3d44b5bcc9c7e7c6bae2df800a` |
| `local/xbox/bios/5838.bin` | BIOS with kernel 5838, 256 KB | `148d279bdaa85f54f823722d55ea50eece78fc8a537e7d1efeea653b5201481f` |

Boot ROM 1.0 starts the BIOSes before 4817, and 1.1 those from 4817 on.

Apple's SMC key does not belong here.
