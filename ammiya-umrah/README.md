# Saudi Ammiya for Umrah · AtTartil

279 everyday Saudi (mainly Hijazi) phrases for Makkah and Madinah, every word vowelled with harakat.
Three levels (Beginner, Intermediate, Advanced), each in three steps: Learn (big coloured slides or a list), Repeat (flashcards) and Quiz.

**Link:** https://zulkifleebachik-wq.github.io/kuiz-attartil/ammiya-umrah/

AtTartil Quranic Institute, Singapore · Where Qur'anic Knowledge Transforms Lives

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `ammiya-umrah-offline.html` | One-file offline copy (fonts built in). Save it on a phone or laptop and open it in a browser. |
| `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Let the app install on a phone's Home Screen and work without internet |
| `og.png` | The preview picture WhatsApp shows with the link |
| `fonts/` | Noto Naskh Arabic and Readex Pro (subsets), with their SIL Open Font Licence files |

## Using it offline

- **Android (Chrome):** open the link once with internet, tap ⋮ then **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link once with internet, tap Share then **Add to Home Screen**, then open it once from the new icon **while you still have internet**. After that it works offline.
- **Laptop or Android:** download `ammiya-umrah-offline.html` and open it in a browser. On iPhone, use the Home Screen method instead.

## Notes on accuracy

The phrases were compiled and vowelled with AI assistance for AtTartil and checked through AtTartil's internal ATV and PA reviews, without a native-speaker review. Spoken dialect varies; please have a native Hijazi speaker check the phrases before you teach from them or print them, and follow how locals say it.

## Publishing

Upload the whole `ammiya-umrah` folder (with `fonts/` inside it) into the public repo `kuiz-attartil`, so the files sit at `kuiz-attartil/ammiya-umrah/`. That repo already has GitHub Pages switched on, so the link above goes live a minute or two after you commit.

## Updating

After any change to the phrases, rebuild all files (including `sw.js`) and upload them together, so phones pick up the new version.

## Credits

Fonts: Noto Naskh Arabic (© The Noto Project Authors) and Readex Pro (© The Readex Pro Project Authors), both under the SIL Open Font License 1.1. See `fonts/`.
