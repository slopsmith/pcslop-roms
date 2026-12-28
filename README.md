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
| `video/nvidia-geforce3/VisionTek.GeForce3.3.20.00.10.02.rom` | VisionTek GeForce 3 64 MB | 3.20.00.10.02 | `3d87adf924e694769696f874503256845d5ed214f74c920e994dff618b6a630c` |

Apple's SMC key does not belong here.
