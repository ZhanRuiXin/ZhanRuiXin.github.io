# Self-hosted fonts

Three open-source families are bundled with the site so the page renders the same on every OS (no Google Fonts request, no third-party CDN).

| Family | File | Covers | Weight axis |
|---|---|---|---|
| Inter | `inter-var.woff2` (99 KB) | Latin-1, Latin Extended-A, General Punctuation, arrows, currency | 100–900 |
| JetBrains Mono | `jetbrains-mono-var.woff2` (34 KB) | ASCII + General Punctuation | 100–800 |
| Noto Sans SC | `noto-sans-sc-subset.woff2` (24 KB) | the 86 CJK characters currently used on the page | 100–900 |

Sources: the Google Fonts repository (`google/fonts`, `ofl/inter`, `ofl/notosanssc`, `ofl/jetbrainsmono`), downloaded through jsDelivr. All three are licensed under the SIL Open Font License 1.1; the original license texts are in this folder (`OFL-Inter.txt`, `OFL-Noto.txt`, `OFL-JetBrainsMono.txt`).

The two Latin faces are variable fonts subset to the character ranges above and converted to WOFF2, so their weight axis still works. Noto Sans SC is subset to the CJK glyphs actually present in `index.html` to keep the page small; if the Chinese copy changes, regenerate the subset so the new characters do not fall back to a system font:

```bash
python -c "import pathlib; s=pathlib.Path('index.html').read_text(encoding='utf-8'); pathlib.Path('_cjk.txt').write_text(''.join(sorted({c for c in s if ord(c)>127})), encoding='utf-8')"
python -m fontTools.subset NotoSansSC[wght].ttf --output-file=assets/fonts/noto-sans-sc-subset.woff2 --flavor=woff2 --text-file=_cjk.txt
```

The page declares `@font-face` rules in `index.html` with `font-display: swap`; the three font files and the avatar are preloaded in the document head.
