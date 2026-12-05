# VEHAN — Semiconductor Distribution, Digitized

The public site and digital sales layer for Changsha VEHAN Electronics, a Toshiba authorized distributor for optocouplers, power MOSFETs and driver ICs, with warehouses in Shenzhen (Huaqiangbei) and Changsha.

**Live:** https://vehan.pages.dev

## Why this exists

Engineers and buyers at inverter, motor-drive and power-electronics manufacturers don't need another PDF catalog. They need to see which brands and device categories are actually stocked, where the stock sits, and how to get samples and a quote fast. This project turns a traditional distributor catalog into a working online storefront and inquiry pipeline.

## What's live today

- **Product matrix** — Toshiba, TI, ROHM, ADI, ST, Infineon, Renesas, filterable by category (power & drive / analog & power / control & automotive), with per-brand inquiry entry points
- **Application areas** — industrial automation, new energy & storage BMS, IoT & smart hardware, automotive & power electronics
- **Dual-warehouse supply chain** — Shenzhen Huaqiangbei + Changsha, sample and volume delivery
- **Sample & BOM inquiry** — structured form (company, contact, brand, part numbers, quantity, lead time) instead of unstructured email
- **2026 corporate catalog** — downloadable PDF

## In progress

- **Component selection tool** — low-voltage MOSFET selection for inverters and drives: filter by voltage class, compare on-resistance, gate charge, voltage margin and package/thermal trade-offs (directional guidance; final parameters per manufacturer datasheet)
- **Selection assistant** — chat over the catalog, grounded in datasheets
- **Outreach automation** — customer research → outreach → follow-up workflows for drive/inverter manufacturers
- **English version** for overseas buyers

## Built how

Built by a non-programmer operator working with AI agents end to end: product content from the company's own catalog, site structure and copy iterated with LLMs, front end generated with coding agents. A working example of an SME shipping real customer-facing software without a dev team.
