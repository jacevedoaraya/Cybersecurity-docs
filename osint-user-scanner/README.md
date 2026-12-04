# 🔍 Lab OSINT: User Scanner en Kali Linux

🌐 **[English version](README.en.md)**

Laboratorio práctico de **OSINT (Open Source Intelligence)** usando la herramienta [user-scanner](https://github.com/kaifcodec/user-scanner) para medir la huella digital de un nombre de usuario y un correo electrónico en miles de plataformas.

> ⚠️ **Aviso ético:** este laboratorio se hizo únicamente sobre **mis propias cuentas**, con fines educativos y de seguridad defensiva. Toda la información personal (usuario, correo, nombre, ID y foto de perfil) fue **ofuscada** en capturas y reportes. En el texto se usan los nombres genéricos `usuario_objetivo` y `correo_objetivo@gmail.com`.

---

## 📑 Tabla de contenidos

1. [Objetivo](#-objetivo)
2. [¿Qué es user-scanner?](#-qué-es-user-scanner)
3. [Entorno del laboratorio](#-entorno-del-laboratorio)
4. [Paso 1: Verificar Python y conexión](#paso-1-verificar-python-y-conexión)
5. [Paso 2: Crear el entorno virtual](#paso-2-crear-el-entorno-virtual)
6. [Paso 3: Instalar user-scanner](#paso-3-instalar-user-scanner)
7. [Paso 4: Conocer la herramienta](#paso-4-conocer-la-herramienta)
8. [Paso 5: Escaneo de nombre de usuario](#paso-5-escaneo-de-nombre-de-usuario)
9. [Paso 6: Escaneo de correo electrónico](#paso-6-escaneo-de-correo-electrónico)
10. [Paso 6b: Validación de resultados](#paso-6b-validación-de-resultados-prueba-de-control)
11. [Paso 7: Escaneos filtrados](#paso-7-escaneos-filtrados)
12. [Paso 8: Exportar reportes](#paso-8-exportar-reportes)
13. [Resultados y análisis](#-resultados-y-análisis)
14. [Problemas encontrados](#-problemas-encontrados)
15. [Recomendaciones de seguridad](#️-recomendaciones-de-seguridad)
16. [Conclusiones](#-conclusiones)
17. [Referencias](#-referencias)

---

## 🎯 Objetivo

- Instalar y configurar una herramienta OSINT en un entorno aislado.
- Identificar en qué plataformas existe un nombre de usuario y un correo.
- Validar los resultados y detectar falsos positivos.
- Exportar los hallazgos en distintos formatos.
- Entender qué tan expuesta está una identidad digital y cómo reducir esa exposición.

## 🧰 ¿Qué es user-scanner?

`user-scanner` es una herramienta de código abierto (licencia MIT), escrita en Python, que revisa si un **nombre de usuario** o un **correo electrónico** está registrado en miles de plataformas: redes sociales, sitios de desarrollo, foros, comercio, aprendizaje, etc. Además extrae metadatos públicos de los perfiles (nombre, seguidores, foto) y exporta reportes en PDF, JSON o CSV.

## 💻 Entorno del laboratorio

| Elemento | Valor |
|---|---|
| Sistema anfitrión | Windows |
| Sistema del lab | Kali Linux (máquina virtual) |
| Versión de Python | 3.14.10 |
| Versión de pip | 26.3 |
| Versión de user-scanner | 1.5.2.6 |
| Fecha del lab | 04/12/2026 |

---

## Paso 1: Verificar Python y conexión

Kali ya trae Python instalado. Se verificó la versión y que la máquina virtual tuviera acceso a internet:

```bash
python3 --version
ping -c 3 google.com
```

**Resultado:** Python 3.14.10 y 0% de pérdida de paquetes.

![Versión de Python y ping](screenshots/01-python-version.png)

## Paso 2: Crear el entorno virtual

Kali bloquea la instalación de paquetes de Python con pip directamente en el sistema (error `externally-managed-environment`). Por eso se trabajó dentro de un **entorno virtual**, que aísla las dependencias del lab.

```bash
mkdir user-scanner-lab
cd user-scanner-lab
mkdir screenshots reports
python3 -m venv .venv
source .venv/bin/activate
```

Cuando el entorno está activo, el prompt muestra `(.venv)` al inicio.

![Entorno virtual](screenshots/02-venv.png)

## Paso 3: Instalar user-scanner

```bash
python -m pip install --upgrade pip
pip install user-scanner
pip show user-scanner
```

Se instaló la versión **1.5.2.6** junto con sus dependencias (`httpx`, `curl_cffi`, `rich`, `colorama` y `socksio`).

![Instalación](screenshots/03-instalacion.png)

## Paso 4: Conocer la herramienta

```bash
user-scanner --help
user-scanner -lu | head -30
```

![Ayuda de la herramienta](screenshots/04-help.png)

La herramienta cuenta con **2550 módulos de usuario en 17 categorías** (Community, Creative, Social, Dev, etc.).

![Lista de módulos](screenshots/04b-lista-modulos.png)

Dos opciones importantes de la ayuda:

| Opción | Qué hace | Decisión en el lab |
|---|---|---|
| `--allow-loud` | Incluye sitios que pueden **enviar correos reales** de recuperación de contraseña al dueño de la cuenta | ❌ No se usó: alertaría al objetivo |
| `--no-nsfw` | Excluye sitios para adultos | ✅ Se usó en el escaneo de usuario |

## Paso 5: Escaneo de nombre de usuario

```bash
user-scanner -u usuario_objetivo --no-nsfw
```

![Inicio del escaneo](screenshots/05-scan-usuario-inicio.png)

![Resultado del escaneo de usuario](screenshots/05-scan-usuario.png)

**Resultado:** 1 cuenta encontrada (Instagram) y 84 sitios inaccesibles por bloqueos regionales o límites de peticiones.

**Hallazgo clave:** aunque la cuenta de Instagram es **privada**, la herramienta obtuvo el **nombre completo**, la cantidad de seguidores, seguidos y publicaciones, el **ID interno** y la **URL de la foto de perfil**. Una cuenta privada no oculta todo.

## Paso 6: Escaneo de correo electrónico

```bash
user-scanner -e correo_objetivo@gmail.com
```

![Escaneo de correo](screenshots/06-scan-correo.png)

**Resultado:** 15 coincidencias, 51 sitios omitidos y entre 15 y 16 inaccesibles.

- **51 sitios "Skipped":** la herramienta los saltó a propósito porque podrían enviar un correo de recuperación de contraseña. Es un modo **silencioso** que viene activado por defecto para no alertar al dueño del correo.
- **Rappi:** la herramienta avisa que con `--allow-loud` podría mostrar el **número de teléfono parcialmente oculto** del dueño. No se probó, pero muestra cuánta información puede filtrar un formulario de "olvidé mi contraseña".
- **Dropbox:** indica que la cuenta **no usa passkey** (`has_passkey: False`).
- **Quora:** confirma que el correo está verificado (`email_confirmed: True`).

## Paso 6b: Validación de resultados (prueba de control)

El módulo **Womanlog** (app de salud femenina) apareció como "Registered" tanto en un correo mal escrito como en el correcto, lo cual resultaba sospechoso. Para verificarlo, se escaneó ese módulo con un correo **inventado**:

```bash
user-scanner -e correo.inventado.xyz123456@gmail.com -m womanlog
```

![Prueba de control](screenshots/06b-prueba-control.png)

**Resultado:** el correo inventado también aparece como "Registered".

**Conclusión:** el módulo Womanlog da **falsos positivos**. El resultado se descarta, y el total real es **14 cuentas**.

> **Lección:** los resultados de una herramienta OSINT no son pruebas por sí solos. Cada hallazgo debe verificarse antes de sacar conclusiones.

## Paso 7: Escaneos filtrados

**Por categoría**, con `-v` para mostrar la URL de cada perfil:

```bash
user-scanner -u usuario_objetivo -c social -v
```

![Escaneo por categoría](screenshots/07-scan-filtrado.png)

Fue mucho más rápido, y solo 9 sitios quedaron inaccesibles (contra 84 en el escaneo completo).

**Por módulos específicos:**

```bash
user-scanner -u usuario_objetivo -m github,instagram,tiktok
```

![Escaneo por módulos](screenshots/07b-scan-modulos.png)

Este escaneo muestra los tres estados posibles:

| Símbolo | Estado | Significado | Ejemplo |
|---|---|---|---|
| `[✔]` | Found | La cuenta existe | Instagram |
| `[✘]` | Not Found | La cuenta no existe | GitHub |
| `[!]` | Error | **No concluyente**: no se puede determinar | TikTok |

En TikTok, una cuenta inexistente y una cuenta **privada** se ven igual desde afuera, así que la herramienta no puede decidir.

## Paso 8: Exportar reportes

```bash
user-scanner -u usuario_objetivo -c social -f json -o reports/usuario.json
user-scanner -e correo_objetivo@gmail.com -f csv -o reports/correo.csv
user-scanner -e correo_objetivo@gmail.com -f pdf -o reports/correo.pdf
```

La exportación a PDF falló la primera vez por falta de dependencias (ver [Problemas encontrados](#-problemas-encontrados)). Después de instalarlas se generaron los tres formatos:

![Reportes generados](screenshots/08-reporte.png)

Vista del reporte PDF, con el correo ofuscado:

![Reporte PDF](screenshots/08b-reporte-pdf.png)

📁 En la carpeta [`examples/`](examples/) hay versiones **ofuscadas** de los tres reportes, para ver su estructura:
- [`usuario-ejemplo.json`](examples/usuario-ejemplo.json)
- [`correo-ejemplo.csv`](examples/correo-ejemplo.csv)
- [`correo-ejemplo.pdf`](examples/correo-ejemplo.pdf)

---

## 📊 Resultados y análisis

| Búsqueda | Coincidencias | Falsos positivos | Cuentas reales | Sitios inaccesibles |
|---|---|---|---|---|
| Usuario | 1 | 0 | **1** (Instagram) | 84 |
| Correo | 15 | 1 (Womanlog) | **14** | 15 a 16 |

**Cuentas reales asociadas al correo:**

| Categoría | Plataformas |
|---|---|
| Social / Comunidad | Instagram, Quora, Disqus |
| Aprendizaje / Desarrollo | Coursera, Codecademy, WordPress |
| Entretenimiento | Spotify, ESPN, Flipboard |
| Productividad | Dropbox, Any.do |
| Otros | Skyscanner, MyFitnessPal, Rappi |

**Hallazgos principales:**

1. **El correo expone mucho más que el usuario.** El nombre de usuario aparece en una sola plataforma, pero el correo está registrado en 14.
2. **Las cuentas privadas filtran metadatos.** Instagram expone nombre completo, ID, estadísticas y foto aunque el perfil sea privado.
3. **Los formularios de recuperación filtran datos.** Rappi podría revelar parte del número de teléfono.
4. **La herramienta tiene falsos positivos** (Womanlog) y **resultados no concluyentes** (TikTok).
5. **Los resultados varían entre escaneos.** Rappi apareció en un escaneo y no en el siguiente, por bloqueos y límites de los sitios.

## 🐛 Problemas encontrados

| Problema | Solución |
|---|---|
| Escribí mal el correo objetivo (con una "O" extra al final), y los resultados correspondían a otra dirección | Repetir el escaneo verificando bien el objetivo. **Lección:** validar el dato de entrada antes de sacar conclusiones |
| Muchos sitios inaccesibles (84 en el escaneo completo) por bloqueos regionales o límites de peticiones (403/timeout) | Es una limitación normal. Se puede mitigar filtrando por categoría o usando proxies (`-P`) |
| La exportación a PDF falló: `ReportLab is required for PDF generation` | Instalar las dependencias opcionales con `pip install "user-scanner[pdf]"`. En zsh (la terminal de Kali) hacen falta las comillas por los corchetes |
| El módulo Womanlog marca cualquier correo como registrado | Se confirmó con una prueba de control y el resultado se descartó |

## 🛡️ Recomendaciones de seguridad

Lo que aprendí para proteger mi propia huella digital:

- **Revisar y cerrar cuentas que ya no uso**, ya que cada cuenta es un dato más sobre mí.
- **Usar alias de correo** o correos separados para registrarme en servicios, así es más difícil vincular todas mis cuentas.
- **Revisar qué muestra mi perfil aunque sea privado:** nombre completo y foto son visibles para cualquiera.
- **Activar passkeys o 2FA** en servicios importantes, como Dropbox.
- **Usar nombres de usuario distintos** en plataformas sensibles.

## ✅ Conclusiones

<!--
Escribe aquí con tus palabras, en 4 a 6 líneas. Algunas preguntas que te pueden guiar:
- ¿Qué tan expuesta estaba tu identidad? ¿Te sorprendió algo?
- ¿Por qué el correo reveló más que el nombre de usuario?
- ¿Qué aprendiste sobre la confiabilidad de las herramientas OSINT?
- ¿Para qué sirve esta herramienta en ciberseguridad? (reconocimiento en pentesting, investigación de amenazas, auditoría de la propia exposición)
- ¿Qué vas a cambiar en tus cuentas después de este lab?
-->

## 📚 Referencias

- Repositorio oficial: https://github.com/kaifcodec/user-scanner
- PyPI: https://pypi.org/project/user-scanner/
- Entornos virtuales de Python: https://docs.python.org/3/library/venv.html

---

👤 **Autor:** <!-- Tu nombre --> · [GitHub](https://github.com/<tu_usuario>)
