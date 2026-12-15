# Oberdöbling Departure Board

Wall-mounted landscape departure board for an iPad 8 (10.2-inch), showing:
- S45 — Handelskai
- S45 — Hütteldorf
- Tram 38 — Schottentor
- Tram 38 — Grinzing

## Current status
The responsive display prototype includes a live clock/date and four direction cards. It deliberately does not invent departure times. Live transport feeds are not connected yet.

## Next steps
1. Verify official stop/platform identifiers for Oberdöbling.
2. Connect Wiener Linien realtime departures for tram 38, respecting provider rate limits and attribution.
3. Verify a stable S45 realtime feed; if unavailable, label scheduled times clearly as timetable data.
4. Add a small backend/proxy if needed. Never put provider credentials in client-side code.
5. Enable GitHub Pages and add the HTTPS page to the iPad Home Screen.

## iPad setup
Open the hosted page in Safari, use Share → Add to Home Screen, then enable Guided Access in Settings → Accessibility. Keep the device ventilated. Do not leave it charging unattended if the battery is swollen, unusually hot, or the case/display is lifting.
