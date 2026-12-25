# Radar .gov.co

[![CI](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/ci.yml/badge.svg)](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/ci.yml)
[![Radar semanal](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/radar.yml/badge.svg)](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/radar.yml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-1A7F37)](LICENSE)

**¿Qué tan accesibles son los portales del Estado colombiano?** Cada lunes, un robot visita 61 sitios como lo haría un ciudadano, mide su accesibilidad, versión móvil y rendimiento, y publica el ranking.

[Ver el radar](https://radar-gov-co.vercel.app) · [Metodología](docs/metodologia.md) · [English](README.en.md)

![Portada del Radar: nota promedio de 72, 11 de 61 sitios con nota buena y un radar 3D con una baliza por portal](docs/img/radar.webp)

## Qué encontró

Medición del 21 de diciembre de 2026. De los 61 portales, 46 se pudieron medir; los demás no respondieron o no permiten la visita.

| Hallazgo | Portales |
|---|---|
| Incumplen al menos una regla WCAG 2.1 A o AA | **42 de 46** |
| Incumplen al menos una regla de impacto crítico | 27 de 46 |
| Tienen textos con contraste insuficiente | 30 de 46 |
| Tienen enlaces sin un nombre que un lector de pantalla pueda leer | 28 de 46 |
| Se desbordan a lo ancho en un celular | 11 de 46 |

La [Resolución 1519 de 2020 de MinTIC](https://www.cancilleria.gov.co/sites/default/files/Normograma/docs/resolucion_mintic_1519_2020.htm) exige cumplir WCAG 2.1 AA desde el 1 de enero de 2022.

## Cómo funciona

```mermaid
flowchart LR
    S["sites.yaml<br/>61 portales"] --> R{"¿robots.txt<br/>lo permite?"}
    R -- No --> O[Se omite]
    R -- Sí --> P["Playwright<br/>hasta 3 páginas"]
    P --> X["axe-core<br/>reglas WCAG"]
    P --> L["Lighthouse<br/>mediana de 3"]
    X --> N["Nota de 0 a 100"]
    L --> N
    N --> D[("data/<br/>JSON y capturas")]
    D --> W["Web del ranking<br/>Vercel"]
```

GitHub Actions corre la auditoría y guarda los resultados con un commit; Vercel publica la versión nueva sola.

### La nota

| Componente | Peso |
|---|---|
| **Accesibilidad** (axe-core y Lighthouse) | **35 %** |
| Móvil | 20 % |
| Rendimiento en escritorio | 15 % |
| Buenas prácticas | 10 % |
| SEO | 10 % |
| Recursos fallidos | 10 % |

Verde desde 80, amarillo de 50 a 79 y rojo por debajo de 50. Cómo se calcula cada parte está en la [metodología](docs/metodologia.md).

## Un visitante respetuoso

- Máximo **3 páginas por sitio**, una vez por semana, de una en una y con pausas.
- Respeta `robots.txt` y se identifica con un User-Agent propio.
- No hace pruebas de carga, escaneos de seguridad, inicios de sesión ni envíos de formularios.
- Si aparece un problema de seguridad por casualidad, no se publica: queda aparte para avisar a la entidad.

El detalle, a la luz de la Ley 1273 de 2009, está en [límites éticos y legales](docs/etica.md).

## Tecnologías

| Parte | Con qué |
|---|---|
| Auditor | Python 3.12 · Playwright · axe-core · Lighthouse |
| Web | HTML, CSS y JavaScript sin frameworks · SVG y canvas 2D |
| Calidad | pytest · Playwright y axe-core sobre la propia web |
| Infraestructura | GitHub Actions · Vercel |

La web es bilingüe (ES/EN), tiene tema claro y oscuro, funciona con teclado y no puede tener incumplimientos WCAG: la CI la revisa en cada cambio.

## Correrlo en local

Requisitos: Python 3.12, Node 20 o superior y Google Chrome.

```bash
python -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\activate
pip install -r requirements.txt
npm ci
python -m playwright install chromium

python -m radar run --only dian,dane   # audita algunos sitios
python -m pytest                       # pruebas del auditor, sin visitar sitios reales
python -m pytest tests_web             # pruebas de la web
python -m http.server 8000             # la web, en http://localhost:8000/web/
```

Los demás comandos están en la [guía de operación](docs/operacion.md).

## Estructura

```
radar/        auditor: visitas, mediciones, nota e historial
web/          página del ranking
data/         resultados por origen y fecha, con capturas
sites.yaml    portales auditados y motivo de los excluidos
tests/        pruebas del auditor
tests_web/    pruebas de la web
```

## Documentación

| Documento | Contenido |
|---|---|
| [Metodología](docs/metodologia.md) | Nota, mediciones, sitios auditados y limitaciones |
| [Límites éticos y legales](docs/etica.md) | Qué hace y qué no hace el robot, y cuánto tráfico genera |
| [Operación](docs/operacion.md) | Comandos, datos que produce, despliegue y fallos frecuentes |
| [Verificación de anomalías](docs/verificacion-2026-10-05.md) | Cómo se revisó la primera medición antes de publicarla |

## Limitaciones

axe-core detecta solo una parte de los problemas de accesibilidad y no sustituye una revisión manual. El rendimiento depende de la red y del servidor ese día, así que la tendencia dice más que un dato aislado.

## Licencia

Código bajo licencia [MIT](LICENSE). Las capturas muestran sitios de terceros y se publican solo como evidencia de la medición. Es un proyecto académico, sin relación con las entidades auditadas.

---

Hecho por [Jairo Sierra](https://www.linkedin.com/in/jairo-andres31-analyst) · parte de su [portafolio](https://portafolio-jairo-sierra.vercel.app)
