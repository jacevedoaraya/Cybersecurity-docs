# Risk Lab: Risk Register for a Payment Processor

> **Note:** *PagosFicticia S.A.* and all data in this lab are fictitious. The sole purpose is to practice operational and technology risk management.
>
> 🇪🇸 [Versión en español](README.md)

## Objective

Build a risk register for a card payment processor: identify the main risks, rate them by likelihood and impact, define controls aligned with **PCI DSS** and **ISO 27001**, measure residual risk, and propose Key Risk Indicators (KRIs).

## Contents

| File | Description |
|---|---|
| `registro-de-riesgos.xlsx` | The full risk register, with 7 sheets (details below; workbook in Spanish) |
| `mapa-de-calor.png` | Heat map of inherent and residual risk |

**Workbook sheets:**

1. **Contexto (Context):** the company, its critical systems (transaction switch, HSM, and settlement database), the standard it must comply with, and its risk appetite.
2. **Metodología (Methodology):** likelihood and impact scales (1 to 5) and risk levels.
3. **Evaluación (Assessment):** the 6 risks rated without controls (inherent risk), with their rationale.
4. **Controles (Controls):** the control for each risk, its type, the PCI DSS or ISO 27001 reference, and the residual risk.
5. **KRIs:** one indicator per risk, with green, yellow, and red thresholds.
6. **Mapa de calor (Heat map):** the position of each risk before and after controls.
7. **Conclusiones (Conclusions):** summary of results and next steps.

## Methodology

- **Score = Likelihood × Impact**, both on a 1 to 5 scale.
- **Levels:** Low (1 to 4), Medium (5 to 9), High (10 to 14), and Critical (15 to 25).
- **Risk appetite:** the company does not accept residual risks rated High or Critical.

## Risks Assessed

| ID | Risk | Inherent | Main control | Residual |
|---|---|---|---|---|
| R1 | Transaction switch outage | 15 Critical | Backup server and alternate data center | 8 Medium |
| R2 | Cryptographic key theft | 10 High | Dual control; keys only inside the HSM | 5 Medium |
| R3 | Insider fraud | 12 High | Segregation of duties and daily reconciliation | 4 Low |
| R4 | Internet service provider failure | 12 High | Second internet provider | 8 Medium |
| R5 | Phishing targeting employees | 15 Critical | Training, phishing simulations, and multi-factor authentication | 4 Low |
| R6 | Ransomware | 20 Critical | Patching, anti-malware (EDR), and offline backups | 8 Medium |

## Heat Map

![Heat map of inherent and residual risk](mapa-de-calor.png)

*Labels in the image are in Spanish: "Inherente" = inherent, "Residual" = residual, "Impacto" = impact, "Probabilidad" = likelihood.*

## Conclusions

1. Without controls, 3 of the 6 risks were Critical and 3 were High. None met the risk appetite.
2. With the proposed controls, all risks meet the appetite: 4 are Medium and 2 are Low.
3. The switch outage, ISP failure, and ransomware remain Medium with impact 4, so they are monitored through KRIs.
4. Preventive controls reduced risk the most, because they lower likelihood.

## What I Learned

- The difference between **inherent risk** (without controls) and **residual risk** (with controls).
- That **preventive** controls mainly reduce likelihood, while **corrective** controls mainly reduce impact.
- How to link each control to a PCI DSS or ISO 27001 requirement.
- How to define **KRIs** with thresholds to detect early when a risk is growing.
