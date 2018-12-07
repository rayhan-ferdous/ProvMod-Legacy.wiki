# Installation
* download [BC++ 6.x](https://winworldpc.com/product/borland-c-builder/6x) and install with default settings
* download [Boost Library](https://drive.google.com/file/d/1KD558qbgxmwSZp4HbCui4d5vOs2hsnkP/view) and extract to `C:\<boost parent folder>`
* download [Bitset Files](https://drive.google.com/file/d/1_oGSoNAhpZsTeJrlJyXhSLAFLkXwEBcC/view)
* copy `_bitset.h` and `_bitset.c` to `C:\Program Files (x86)\Borland\CBuilder6\Include\stl` by replacing the existing files
* Download [CRHM](https://drive.google.com/open?id=1wvSTzxc7NKoKrdbQn5Xm5WnQqiWC7dLa) and extract to `C:\<CRHM parent folder>`
* download [TeeChart ActiveX Control](https://drive.google.com/file/d/1OckVV9LKMTMH9qz_An_laAm1KWcEBfUd/view) and install the **Evaluation Trial version** with default settings

# Configuring Environment
* run `regedit.exe` and locate `HKEY_CURRENT_USER/Software/Borland/C++Builder/6.0`
* **delete** binary value `LM` (if any)
* run BC++ 6.x (as admin)
* select `Tools > Environment Options > Environment Variables` and create new variables

```
variable name: TEEINCPATH
variable value: C:\Program Files (x86)\Steema Software\TeeChart 706 for Builder 6\Builder6\Include

variable name: TEELIBPATH
variable value: C:\Program Files (x86)\Steema Software\TeeChart 706 for Builder 6\Builder6\Lib

variable name: Boost
variable value: C:\boost_1_34_1
```

* select `Component > Install packages` 




