# Deploy- & Go-Live-Hinweise — Dunbar Scaffold Hire

Diese Datei ist nur eine interne Notiz. **Nicht** auf den Webserver hochladen.

## ✅ Diese Dateien gehören auf den Server
```
index.html
about.html
news.html
join-our-team.html
privacy.html
assets/style.css
assets/main.js
assets/fonts/dunbar-fonts.css
assets/fonts/*.woff2
assets/img/*            (sobald Bilder self-gehostet sind, siehe unten)
```

## ⛔ Diese Dateien NICHT hochladen
```
.agents/                (Build-/Agent-Artefakte)
skills-lock.json        (Build-/Agent-Artefakte)
index-standalone.html   (Dubletten-Inhalt, verlinkt #about/#contact die als Seiten nicht existieren)
DEPLOY-NOTES.md         (diese Notiz)
.gitignore              (optional)
```

## 🟢 Bereits erledigt (lokal, nichts veröffentlicht)
- Google Fonts **lokal eingebunden** (`assets/fonts/`) — keine IP-Übermittlung an Google mehr.
- Telefon-Anzeigeformat überall auf **(02) 6331 6970** korrigiert.
- **Datenschutzseite** `privacy.html` erstellt (AU + EU/Schweiz-Hinweis), im Footer verlinkt.
- ISO-Wording auf **„Aligned with AS/NZS ISO 9001/14001"** entschärft (keine Zertifizierungsaussage).

### Cross-Browser-Kompatibilität (Chrome, Firefox, Safari Desktop+iOS, Edge)
- `min-height:100dvh` mit **`100vh`-Fallback** (ältere Browser ohne dvh).
- **`-webkit-clip-path`** zusätzlich zu `clip-path` für die schrägen Sektionen (ältere Safari).
- Formularfelder & Buttons: **`appearance:none`** (entfernt iOS-Safari-Standardlook).
- **Autofill-Styling**: ausgefüllte Felder bleiben dunkel statt weiß/gelb (Chrome/Safari).
- **`color-scheme:dark`** + Firefox-Scrollbar-Styling für einheitliche Steuerelemente.
- **`-moz-osx-font-smoothing`** für gleiche Schriftglättung in Firefox/macOS.
- **`theme-color`** Meta-Tag auf allen Seiten (einheitliche Mobil-Browserleiste).
- Scroll-Fortschrittsleiste: **JS-Fallback**, damit sie in Firefox/Safari genauso erscheint wie in Chrome/Edge.
- JavaScript ist ES5-kompatibel und nutzt durchgehend Feature-Detection (IntersectionObserver etc.).

> Konnte hier nur in der Windows-Engine geprüft werden. Vor Go-Live je einmal real in **Safari (Mac/iPhone)** und **Firefox** gegenprüfen. Rest-Hinweis: Flex-`gap` braucht Safari ≥ 14.1, `backdrop-filter` (Mobilmenü) Firefox ≥ 103 — beides seit 2021/22 verbreitet, in Älteren nur minimal abweichend (kein Funktionsverlust).

## 🔲 Vor dem Go-Live noch offen

### Vom Kunden (Dunbar) schriftlich bestätigen
- [ ] Bild-/Logo-/Textrechte zur Veröffentlichung freigegeben.
- [ ] Lizenz für die Stretch-Tent-Fotos von **@tillyrobertsphoto** liegt vor (sonst Fotos ersetzen).
- [ ] Testimonial (Simon Kay, StructureCorp) und Kundennamen (Newington College, BaptistCare, Wagga Wagga Hospital, Western Sydney University) dürfen genannt/gezeigt werden.
- [ ] **ABN** für Footer und Datenschutzseite.
- [ ] E-Mail `info@dunbarscaffold.com.au` ist aktiv und korrekt.
- [ ] ISO: tatsächlich zertifiziert? Falls ja, Wording kann auf Zertifizierung zurückgestellt + Zertifikatsnummern ergänzt werden.

### Technisch vor Upload erledigen
- [ ] **Bilder self-hosten:** Aktuell laden alle Seiten 61 Bilder + Logo + Favicon + OG-Bilder von `images.squarespace-cdn.com` (Fremd-CDN). Nach Rechte-Freigabe herunterladen, nach `assets/img/` legen und alle `src`/`href`/`og:image`/`favicon`-Verweise umschreiben.
- [ ] **`privacy.html`:** Platzhalter ausfüllen — „Last updated"-Datum, **ABN**, und den `Operator note`-Absatz entfernen.
- [ ] Optional: ABN auch im Footer aller Seiten ergänzen.

### Empfohlene Server-Einstellungen
- [ ] HTTPS erzwingen (Zertifikat).
- [ ] Sicherheits-Header (z. B. `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`).
- [ ] Farbkontrast der Akzentfarbe `#ece634` auf dunklem Grund gegen WCAG AA prüfen.
