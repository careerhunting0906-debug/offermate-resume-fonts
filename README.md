# OfferMate resume fonts

Web font files used by the OfferMate resume editor and its PDF export. The screen and the PDF load the same files, so line breaks and page counts match.

- Every font here is licensed under the **SIL Open Font License 1.1**. Each font's license is in `LICENSES/<id>.txt`.
- These are **modified versions** (subset to Latin / Korean / Japanese characters, fixed to weights 400 and 700, split by character range). Following the OFL, the internal family names are neutral serial names (`OMF 01`, `OMF 02`, …) and do not use any Reserved Font Name. `fonts.json` maps each serial name to the original font.
- `css/<id>.css` holds the `@font-face` rules for one font; `faces.css` holds all of them.

Built by `scripts/fonts/build-resume-fonts.py` in the OfferMate app repository. Served through jsDelivr from a version tag, for example:

```
https://cdn.jsdelivr.net/gh/careerhunting0906-debug/offermate-resume-fonts@v1/css/pretendard.css
```

Do not move or rewrite a published tag; publish a new tag instead.
