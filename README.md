# Hanzia stroke data

Chinese character stroke data used by the handwriting section of the Hanzia app, split by HSK band.

| File | HSK band | Characters |
|---|---|---|
| `data/1-2.json` | HSK 1-2 | 100 |
| `data/3.json` | HSK 3 | 150 |
| `data/4.json` | HSK 4 | 150 |
| `data/5.json` | HSK 5 | 150 |
| `data/6.json` | HSK 6 | 150 |
| `data/7-9.json` | HSK 7-9 | 500 |

## Source and modifications

- Source: [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) 2.0.1, which is derived from the graphics data of [Make Me a Hanzi](https://github.com/skishore/makemeahanzi), itself based on the Arphic PL fonts.
- Modified by Hanzia on 2026-12-13. The per-character files were subset to the characters of each HSK band and merged into one JSON object per band, keyed by character. Each file also carries this notice in its `_notice` field.
- Stroke paths (`strokes`), medians (`medians`) and `radStrokes` are unchanged.
- If Hanzia ever changes stroke data (for example a stroke order correction), the changed data will be published here.

## Format

```json
{
  "_notice": "Modified by Hanzia on ...",
  "爱": { "strokes": ["M 517 808 Q ..."], "medians": [[[x, y], ...]], "radStrokes": [...] }
}
```

Every key other than `_notice` is a single character in the [Hanzi Writer](https://github.com/chanind/hanzi-writer) character data format.

## License

This data is licensed under the **Arphic Public License**; see [ARPHICPL.txt](ARPHICPL.txt). You may freely copy, modify and redistribute it under the terms of that license.

---

**Türkçe:** Hanzia uygulamasının yazma bölümünde kullanılan çizgi verisi; HSK bantlarına göre bölünmüştür. Kaynak hanzi-writer-data 2.0.1 (Make Me a Hanzi). Çizgiler değiştirilmedi. Arphic Public License koşullarıyla serbestçe kopyalanabilir, değiştirilebilir ve dağıtılabilir.
