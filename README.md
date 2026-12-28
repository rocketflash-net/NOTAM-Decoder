# NOTAM Decoder

Paste ICAO-format NOTAMs and get each one decoded into plain language, then filter the list like a pre-flight briefing.

**Live:** https://rocketflash-net.github.io/NOTAM-Decoder/ · [example briefing](https://rocketflash-net.github.io/NOTAM-Decoder/#example)

- Splits a whole briefing package into separate NOTAMs (NOTAMN, NOTAMR and NOTAMC, with the referenced NOTAM)
- Decodes the Q line: FIR, NOTAM code, traffic, purpose, scope, vertical limits and the area of influence (coordinates, radius and a map link)
- Translates the Q-code subject and condition (for example QMRLC → Runway, closed) using the ICAO Doc 8126 / FAA Appendix B tables
- Items A–G: locations, validity in UTC and local time with a live countdown, schedule, lower and upper limits, PERM and EST end times
- Explains abbreviations in item E on hover and rewrites the text in plain English
- Briefing filter by aerodrome or FIR, time window, flight level band, scope and status (active, upcoming, expired, cancelled)
- Flags malformed NOTAMs: missing items, bad dates, end before start, incomplete Q line, unknown codes
- English and Bahasa Indonesia

Everything runs in the browser. Nothing is sent anywhere.

This is a learning and cross-checking tool. Always brief from your official AIS source.

## License

© 2026 Daniel Aldo Pratama. All rights reserved. The source is public for review only; copying, re-hosting or redistributing it without written permission is not allowed. See [LICENSE](LICENSE).

---

Built by [Daniel Aldo Pratama](https://rocketflash-net.github.io/pilot/), commercial pilot and backend engineer.
