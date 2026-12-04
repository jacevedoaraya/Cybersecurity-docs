# Cybersecurity Docs 🔐

Documentación y notas técnicas de ciberseguridad, disponibles en **español** e **inglés**.

## 👋 Sobre mí 
Aspirante a **SOC Analyst / Analista de Seguridad**, en formación activa en ciberseguridad defensiva y ofensiva. Este repositorio reúne la documentación técnica que voy generando en mis laboratorios:
configuración y uso de SIEM (Wazuh), hardening de sistemas, pruebas de penetración y análisis OSINT.

## 📂 Contenido

| Carpeta | Descripción |
|---|---|
| [osint-user-scanner](./osint-user-scanner) | Escaneo OSINT de huella digital con **user-scanner** en Kali Linux: búsqueda de un nombre de usuario y un correo en más de 2500 plataformas, escaneos filtrados por categoría y módulo, exportación a JSON, CSV y PDF, y validación de resultados con una prueba de control para detectar falsos positivos. Datos personales ofuscados. Guía en español e inglés. |
| [lab-riesgo-pagos](lab-riesgo-pagos) | Registro de riesgos de una procesadora de pagos ficticia: evaluación de 6 riesgos operativos y tecnológicos con matriz de probabilidad e impacto (5 × 5), controles mapeados a PCI DSS e ISO 27001, riesgo residual, mapa de calor y KRIs con umbrales tipo semáforo. Herramienta: LibreOffice Calc / Excel. |
| [hardening-linux-lmde7](./hardening-linux-lmde7) | Hardening completo de un servidor LMDE 7 (Debian 13) en VMware: parámetros del kernel con `sysctl`, política de contraseñas con `pwquality`, SSH con doble factor (Google Authenticator), cabeceras de seguridad en Apache2, Fail2ban con ataque de fuerza bruta simulado y auditoría con `auditd` en modo inmutable (`-e 2`). Incluye los hallazgos y correcciones necesarios para aplicar la guía en Debian 13. Guía en español. |
| [chat-sockets-python](./chat-sockets-python) | Laboratorio de programación de sockets TCP en Python basado en la guía oficial *Socket Programming HOWTO*: servidor y cliente eco, protocolo propio con prefijo de longitud (cabecera de 4 bytes con `struct`) y chat multicliente con hilos y `Lock`. Construido paso a paso en tres etapas. Guía en español. |
| [pki-autofirmado](pki-autofirmado/) | Laboratorio de PKI con OpenSSL en Kali Linux (CompTIA Security+ SY0-701): creación de un par de claves RSA y una CSR, certificado autofirmado y verificación contra las raíces de confianza del sistema (error 18 y prueba con `-CAfile`). Guía en [Español](pki-autofirmado/README.md) e [English](pki-autofirmado/README.en.md). |
| [robin-osint-setup](robin-osint-setup/) | Instalación de Robin (OSINT con IA para la dark web) con Docker y Tor, usando Gemini u Ollama local, más un lanzador de escritorio. Guía en [Español](robin-osint-setup/README.es.md) e [English](robin-osint-setup/README.md). |
| [osint-monitoring-pipeline](osint-monitoring-pipeline/) | Pipeline de monitoreo OSINT con Docker: convierte canales de Telegram en feeds (RSS-Bridge), reúne fuentes de inteligencia en FreshRSS y envía alertas al celular (changedetection.io + ntfy) cuando aparecen nuevas víctimas de ransomware en Costa Rica. |
|[**`android-apk-lab/`**](./android-apk-lab/) |Laboratorio de análisis estático de apps Android con apktool, jadx, dex2jar, JD-GUI y MobSF sobre UnCrackable-Level1 (OWASP). Incluye reto de descifrado en Python y comparación entre revisión manual y automática (MobSF 55/100). Guía para principiantes en español e inglés. |
| [`sonarqube-sast-lab/`](sonarqube-sast-lab/) | Laboratorio SAST: despliegue de SonarQube Community con Docker Compose y análisis estático de OWASP WebGoat (529 issues, 8 vulnerabilidades). Guía bilingüe ES/EN |
| [sql-injection-lab/](sql-injection-lab/) | Reporte de pentest de inyección SQL (SQLi) sobre el laboratorio Web for Pentester (PentesterLab): 9 ejemplos con payloads, bypass de filtros, UNION-based injection y extracción de credenciales |
| [`XSS-Web-for-Pentesters/`](./XSS-Web-for-Pentesters/) | Reporte de pentest de Cross-Site Scripting (XSS) sobre el laboratorio Web for Pentester (PentesterLab): payloads, análisis de filtros y contramedidas por cada ejemplo |
| [`phishing-quishing-scanner/`](./phishing-quishing-scanner/) | Generador de dominios de Typosquatting/Homóglifos y escáner de Quishing (QR Phishing) en Python *(Disponible solo en español)* |
| [`siem-wazuh/`](./siem-wazuh) | Configuración, uso y notas sobre Wazuh (SIEM) |
| [`security-onion/`](./security-onion) | Personalización del entorno gráfico (GNOME) y solución de firewall/pillar para enrolamiento de agentes |
| [`pentest-misp/`](./pentest-misp) | Reporte de pentest CTF: explotación de infraestructura Docker + MISP |
| [`osint-investigacion/`](./osint-investigacion) | Caso de investigación OSINT: identificación de usuario a partir de un username (datos anonimizados) |
| [nessus/](nessus/) | Instalación y troubleshooting de Tenable Nessus (Essentials) en Windows, más análisis de vulnerabilidades (scan a VM Windows 7: BlueKeep, EternalBlue, entre otros) |

## 🌐 Idiomas

Cada tema incluye documentación en ambos idiomas, identificada con el sufijo del archivo:
- `*_ES.md` → Español
- `*_EN.md` → English

## 🚧 En construcción

Este repositorio se actualiza de forma continua a medida que se agrega nueva documentación (hardening, análisis de logs, pentesting, entre otros).
