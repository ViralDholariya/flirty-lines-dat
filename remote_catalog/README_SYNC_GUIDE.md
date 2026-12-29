# Online JSON Auto-Sync Guide (Play Store Update વગર નવો ડેટા ઉમેરવા માટે)

તમે કોઈપણ **ફ્રી HTTPS હોસ્ટિંગ** (જેમ કે **GitHub Pages** અથવા **Cloudflare Pages**) પર આ `remote_catalog` ફોલ્ડર અપલોડ કરીને એપ અપડેટ કર્યા વગર ગમે ત્યારે નવી લાઇન્સ અને નવી સીઝનલ કેટેગરીઝ (જેમ કે *Valentine Special*, *Navratri*, *Diwali*) મોકલી શકો છો!

## સ્ટેપ-બાય-સ્ટેપ:
1. GitHub પર એક પબ્લિક Repository બનાવો (દા.ત. `flirty-catalog`) અને Settings → Pages ચાલુ કરો.
2. `docs/remote_catalog/` ની અંદર રહેલી `manifest.json` અને `lines_en.json` / `lines_gu.json` / `lines_hi.json` ફાઇલો તેમાં અપલોડ કરો.
3. જ્યારે પણ નવી લાઇન્સ ઉમેરો, ત્યારે `manifest.json` માં `"version"` નંબર `+1` વધારી દો (દા.ત. `1` → `2`).
4. એપમાં **Settings → Online Content Sync** માં તમારી HTTPS URL (દા.ત. `https://yourusername.github.io/flirty-catalog`) નાખીને ટેસ્ટ કરો — અને Play Store રિલીઝ પહેલા તેને `RemoteContentSyncManager.DEFAULT_CATALOG_BASE_URL` માં સેટ કરી દો!
