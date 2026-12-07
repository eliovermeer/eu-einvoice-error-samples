# EU E-Invoice Error Samples (EN 16931 · XRechnung 3.0 · ZUGFeRD 2.5 · Factur-X 1.09)

Minimal, **100% fictitious** Cross Industry Invoice (CII D16B) XML test fixtures reproducing the most common real-world validation rejections across Germany (**KoSIT XRechnung 3.0 / BR-DE**), pan-EU (**EN 16931 / BR-CO**), and France (**FNFE-MPE XP Z12-012 / BR-FR**).

All company names, IBANs, VAT IDs, SIREN/SIRET numbers, and email addresses (`.invalid`) in this repository are strictly synthetic test data.

## Fixtures & Expected Findings

| File | Target Standard | Expected Rule | What It Reproduces |
| :--- | :--- | :--- | :--- |
| `01-valid-xrechnung-3.0-baseline.xml` | XRechnung 3.0 (CII) | **Pass (0 errors)** | Clean EN 16931 + BR-DE baseline with Leitweg-ID (`BT-10`), `BG-16`/`BG-17`, and valid `#SKONTO#` syntax (`BT-20`). |
| `02-err-br-co-15-rounding-drift.xml` | EN 16931 (All EU) | `BR-CO-15` (Fatal) | `BT-112` (`119.01`) ≠ `BT-109` (`100.00`) + `BT-110` (`19.00`) — the classic €0.01 rounding drift. |
| `03-err-br-de-15-missing-leitweg.xml` | XRechnung 3.0 (DE) | `BR-DE-15` (Fatal) | Missing `BuyerReference` (`BT-10` / Leitweg-ID). |
| `04-err-br-de-18-skonto-syntax.xml` | XRechnung 3.0 (DE) | `BR-DE-18` (Fatal) | Free-text Skonto (`2% Skonto innerhalb 10 Tagen`) in `BT-20` instead of strict `#SKONTO#TAGE=10#PROZENT=2.00#`. |
| `05-err-br-de-1-missing-payment-instructions.xml` | XRechnung 3.0 (DE) | `BR-DE-1` (Fatal) | Missing mandatory `BG-16` (`SpecifiedTradeSettlementPaymentMeans`). |
| `06-err-br-fr-09-siret-siren-mismatch.xml` | Factur-X 1.09 / BR-FR | `BR-FR-09` (Fatal) | Seller 14-digit SIRET (`schemeID="0009"`) prefix does not match legal 9-digit SIREN (`schemeID="0002"`). |
| `07-err-br-fr-08-missing-cadre.xml` | Factur-X 1.09 / BR-FR | `BR-FR-08` (Fatal) | Missing French billing framework code (*Cadre de facturation*, `BT-23`, e.g. `S1` / `B1` / `M1`). |

## How to Test These Fixtures

- **Local CLI**: Run with [KoSIT Validator](https://github.com/itplr-kosit/validator) (`xrechnung_3.0`), [Mustangproject CLI](https://github.com/ZUGFeRD/mustangproject), or [FNFE-MPE France_RFE](https://github.com/fnfempe/France_RFE) Schematron rules.
- **Browser (No Account Required)**: Drop any XML file above into the free EU-only three-layer validator at [FacturNorm Validator](https://facturnorm.com/en/validate) (XSD + KoSIT/Schematron + veraPDF, immediate deletion after check).

## License

MIT — see [LICENSE](LICENSE). Maintained by [Elio Vermeer](https://github.com/eliovermeer).
