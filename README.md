# ĐENIS · Producer Identity Card

**Maison Denis — fondée en 1862**

An installable web app (PWA) with one identity card per fish raw-material producer. Each card covers approvals and certificates, products of interest, supply units, the logistics tree, contacts and organisation chart, processing capacities with the bottleneck chart, QC documentation and audits. It works on phone and desktop, and offline after the first visit.

## Registers

| Register | Content |
|---|---|
| Producers | The identity cards |
| Supply units | Fishing vessels, catcher-freezers, factory and carrier vessels, set-nets and other fixed gear, artisanal fleet groups and standard non-nominative families |
| Places | Fishing grounds, gear sites, landing ports and beaches, at-sea transshipment points, export ports, hubs and destinations |
| Routes | One shared record per place pair and transport class (km, hours, entered or estimated) |

Producer cards link to these registers. They do not copy the data.

## Data and backups

- Cards are stored **on the device** where the app is used: text in the browser's local storage, photos in IndexedDB.
- Back up regularly: **⋯ → Download JSON** saves all registers. **PDF** exports one card as a formatted report, with the full card attached inside it as `producer-card.json`.
- **⋯ → Import JSON or PDF** loads a backup, a JSON exported from the Claude version, or a card PDF.
- Photos are saved at VGA (640 px) unless you choose HD (1920 px) when adding them.

## Install on a phone

Open the app's GitHub Pages address in Chrome (Android) or Safari (iPhone). Then use **Add to Home screen**.

## Deploy

GitHub → **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**. The app is plain static files with no build step.

## Files

```
index.html              the whole app (HTML, CSS, JS)
manifest.webmanifest    install metadata
sw.js                   offline cache (bump VERSION when releasing)
icons/                  app icons
vendor/                 jsPDF 2.5.1, jspdf-autotable 3.8.2, pdf-lib 1.17.1 (MIT)
```

The same `index.html` also runs as a Claude artifact. There it uses Claude's shared storage instead of the device.
