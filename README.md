# ISO Shipping Container Dimensions, Tare Weight, Payload & CBM Dataset

Machine-readable CSV and JSON reference specifications for standard **Dry, Reefer, High-Cube Reefer, Open-Top, and Flat-Rack ISO shipping containers** (external & internal usable dimensions, door/roof openings, tare weight, max payload, and CBM volume).

- **Free CBM & container load calculator (no signup)**: [Livnaro CBM Calculator](https://livnaro.cc/)
- **Detailed container engineering specs guide**: [Reefer, Open-Top & Flat Rack Container Dimensions](https://livnaro.cc/guides/reefer-and-open-top-container-dimensions-weight)
- **Container landed cost reference**: [FOB vs CIF vs DDP: 20ft Container Landed Cost Example](https://quotepad.net/guides/fob-vs-cif-vs-ddp-landed-cost-example)

## Dataset Preview

| Type | External L × W × H (m) | Internal usable L × W × H (m) | Door or roof opening | Tare | Max payload | CBM |
|---|---|---|---|---|---|---|
| 20ft Dry | 6.058 × 2.438 × 2.591 | 5.898 × 2.352 × 2.393 | Door 2.340 m wide | 2,250 kg / 4,960 lb | 28,230 kg / 62,236 lb | 33.2 |
| 20ft Reefer | 6.058 × 2.438 × 2.591 | 5.456 × 2.294 × 2.273 | Door 2.290 m wide | 3,050 kg / 6,724 lb | 27,430 kg / 60,473 lb | 28.4 |
| 40ft HC Reefer | 12.192 × 2.438 × 2.896 | 11.580 × 2.294 × 2.554 | Door 2.290 m wide | 4,600 kg / 10,141 lb | 29,400 kg / 64,816 lb | 67.8 |
| 20ft Open-Top | 6.058 × 2.438 × 2.591 | 5.898 × 2.352 × 2.348 | Door 2.340 m wide; roof approx. 5.44 × 2.22 m | 2,350 kg / 5,181 lb | 28,130 kg / 62,016 lb | 32.5 |
| 40ft Open-Top | 12.192 × 2.438 × 2.591 | 12.032 × 2.352 × 2.348 | Door 2.340 m wide; roof approx. 11.57 × 2.22 m | 3,850 kg / 8,488 lb | 26,630 kg / 58,709 lb | 66.4 |
| 20ft Flat Rack | 6.058 × 2.438 × 2.591 | 5.638 × 2.228 × 2.233 | Open sides and top | 2,800 kg / 6,173 lb | 31,200 kg / 68,784 lb | 28.0 nominal |
| 40ft Flat Rack | 12.192 × 2.438 × 2.591 | 12.080 × 2.420 × 2.103 | Open sides and top | 5,000 kg / 11,023 lb | 40,000 kg / 88,185 lb | 61.5 nominal |

## Files Included

- `data/iso_container_specs.csv`
- `data/iso_container_specs.json`

## License

CC-BY-4.0 (attribution: [livnaro.cc](https://livnaro.cc/)).
