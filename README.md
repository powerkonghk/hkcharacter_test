# HK Character Test

Mobile HTML smoke test for Hong Kong rare Chinese characters, including non-BMP / Extension B ("32-bit") characters.

## Open the test page

**GitHub Pages (after enabled):** https://powerkonghk.github.io/hkcharacter_test/

Or open raw HTML via:

- https://powerkonghk.github.io/hkcharacter_test/index.html
- https://htmlpreview.github.io/?https://github.com/powerkonghk/hkcharacter_test/blob/main/index.html

## Pass / fail rule

| What you see | Result |
| --- | --- |
| Character is shown | **PASS** |
| Empty space / blank / tofu box | **FAIL** |

## Files

- `index.html` — main test page
- `test_rare_chinese_mobile.html` — same content (alternate name)

## Note

HTML display success means the **phone can render** those glyphs. It does **not** automatically prove portable PDF font embedding is fixed.
