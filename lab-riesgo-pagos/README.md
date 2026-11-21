# Laboratorio de riesgo: registro de riesgos de una procesadora de pagos

> **Nota:** la empresa *PagosFicticia S.A.* y todos los datos de este laboratorio son ficticios. Su único fin es practicar la gestión de riesgos operativos y tecnológicos.
>
> 🇺🇸 [English version](README.en.md)

## Objetivo

Construir un registro de riesgos para una procesadora de pagos con tarjeta: identificar los riesgos principales, medirlos con probabilidad e impacto, definir controles alineados a **PCI DSS** e **ISO 27001**, medir el riesgo residual y proponer indicadores clave de riesgo (KRIs).

## Contenido

| Archivo | Descripción |
|---|---|
| `registro-de-riesgos.xlsx` | El registro completo, con 7 hojas (detalle abajo) |
| `mapa-de-calor.png` | Mapa de calor del riesgo inherente y residual |

**Hojas del registro:**

1. **Contexto:** la empresa, sus sistemas críticos (switch transaccional, HSM y base de datos de liquidación), la norma que debe cumplir y su apetito de riesgo.
2. **Metodología:** las escalas de probabilidad e impacto (1 a 5) y los niveles de riesgo.
3. **Evaluación:** los 6 riesgos calificados sin controles (riesgo inherente), con su justificación.
4. **Controles:** el control de cada riesgo, su tipo, la referencia a PCI DSS o ISO 27001 y el riesgo residual.
5. **KRIs:** un indicador por riesgo, con umbrales verde, amarillo y rojo.
6. **Mapa de calor:** la posición de cada riesgo antes y después de los controles.
7. **Conclusiones:** el resumen de resultados y los próximos pasos.

## Metodología

- **Puntaje = Probabilidad × Impacto**, ambos en una escala de 1 a 5.
- **Niveles:** Bajo (1 a 4), Medio (5 a 9), Alto (10 a 14) y Crítico (15 a 25).
- **Apetito de riesgo:** la empresa no acepta riesgos residuales en nivel Alto o Crítico.

## Riesgos evaluados

| ID | Riesgo | Inherente | Control principal | Residual |
|---|---|---|---|---|
| R1 | Caída del switch transaccional | 15 Crítico | Servidor de respaldo y centro de datos alterno | 8 Medio |
| R2 | Robo de llaves criptográficas | 10 Alto | Control dual y llaves solo dentro del HSM | 5 Medio |
| R3 | Fraude interno | 12 Alto | Segregación de funciones y conciliación diaria | 4 Bajo |
| R4 | Falla del proveedor de internet | 12 Alto | Segundo proveedor de internet | 8 Medio |
| R5 | Phishing a empleados | 15 Crítico | Capacitación, simulaciones y autenticación multifactor | 4 Bajo |
| R6 | Ransomware | 20 Crítico | Parches, antimalware (EDR) y respaldos desconectados | 8 Medio |

## Mapa de calor

![Mapa de calor del riesgo inherente y residual](mapa-de-calor.png)

## Conclusiones

1. Sin controles, 3 de los 6 riesgos eran críticos y 3 altos. Ninguno cumplía el apetito de riesgo.
2. Con los controles propuestos, todos cumplen el apetito: 4 quedan en nivel Medio y 2 en Bajo.
3. La caída del switch, la falla del proveedor de internet y el ransomware siguen en Medio con impacto 4, por lo que se vigilan con KRIs.
4. Los controles preventivos fueron los que más redujeron el riesgo, porque atacan la probabilidad.

## Lo que aprendí

- La diferencia entre **riesgo inherente** (sin controles) y **riesgo residual** (con controles).
- Que los controles **preventivos** bajan sobre todo la probabilidad, y los **correctivos**, el impacto.
- A vincular cada control con un requisito de PCI DSS o ISO 27001.
- A definir **KRIs** con umbrales para detectar a tiempo que un riesgo está creciendo.

---

## English summary

Risk register lab for a **fictitious payment processor**. Six operational and technology risks (switch outage, cryptographic key theft, insider fraud, ISP failure, phishing, ransomware) are rated on a 5×5 likelihood-impact matrix, mapped to **PCI DSS** and **ISO 27001** controls, and re-rated as residual risk. All residual risks fall within the risk appetite (4 Medium, 2 Low). The lab also defines one Key Risk Indicator (KRI) per risk with traffic-light thresholds.
