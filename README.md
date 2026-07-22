# HK Character Test — HKSCS + ISO/IEC 10646

Public mobile font smoke test for Hong Kong government-oriented Chinese characters.

## Open the page

**https://powerkonghk.github.io/hkcharacter_test/**

## What is covered

| Standard | Meaning |
| --- | --- |
| **ISO/IEC 10646** | International character encoding (aligned with Unicode). Official HK government encoding base. **Not ISO 646** (7-bit Latin). |
| **HKSCS** | Hong Kong Supplementary Character Set — government supplementary repertoire (names, places, Cantonese, etc.) |

### Sample groups on the page

- ISO 10646 BMP everyday names
- HKSCS Cantonese / local BMP
- Extension A (BMP)
- HKSCS-2016 horizontal / preferred forms
- HKSCS Extension B (non-BMP / 32-bit)
- ISO 10646 Ext B stress (U+20000, U+2A6D6, …)
- Later extensions C/D/E/F/G sampling

### Pass / fail

| See | Result |
| --- | --- |
| Character visible | **PASS** |
| Empty / blank / tofu | **FAIL** |

### Filters

All · HKSCS · ISO 10646 structure · BMP only · non-BMP · Ext B · stress · name-oriented

### Full HKSCS list

Paste full code points from [data.gov.hk HKSCS open data](https://data.gov.hk/en-data/dataset/hk-ogcio-ogcio_hp-hong-kong-supplementary-character-set-related-information) into the custom box (`U+XXXX` format supported).

## Note

- HTML display success ≠ portable PDF success (still need font embed for PDF).
- Ext B stress cases are coverage probes, not the ImmD core name list.
- Align corporate name systems to **HKSCS + ISO 10646**, not full Ext B alone.
