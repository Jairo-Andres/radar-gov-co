# Operación

[← Volver al README](../README.md)

## Comandos

Con el entorno del [README](../README.md#correrlo-en-local) ya instalado:

```bash
python -m radar verify                                   # comprueba que los sitios respondan y robots.txt
python -m radar run --only dian,dane                     # audita algunos sitios
python -m radar run --origin local-co --measured-from "equipo local, Bogotá"   # audita los 61 (≈ 3 h)
python -m radar recheck --only dnp --date 2026-10-04     # re-verifica una anomalía en móvil (una visita)
python -m radar history                                  # reconstruye data/history.json
python -m radar og                                       # regenera la imagen para compartir (web/og-image.png)
python -m pytest                                         # tests del auditor (sin llamar a sitios reales)
python -m pytest tests_web                               # tests de la web: Playwright + axe-core sobre un servidor local
python -m http.server 8000                               # ver la web en http://localhost:8000/web/
```

## Datos que produce

```
data/
├── latest.json                 # {"origin", "official", "date", "summary": "<origen>/AAAA-MM-DD/summary.json"}
├── history.json                # evolución semana a semana, separada por serie (origins.<origen>.sites)
└── <origen>/                   # local-co, github-actions
    └── AAAA-MM-DD/
        ├── summary.json        # ranking, pesos, condiciones de medición, hallazgos y una fila por sitio
        ├── sites/<id>.json     # detalle: páginas, reglas WCAG, Lighthouse, recursos fallidos, evidencia, rechecks
        └── screenshots/<id>-desktop.jpg, <id>-mobile.jpg, <id>-mobile-overflow.jpg
```

Correr `run` con `--only` el mismo día agrega sitios al resumen de esa fecha sin borrar los anteriores.

## Despliegue

- **Ejecución semanal:** [`.github/workflows/radar.yml`](../.github/workflows/radar.yml) corre los tests, audita los lunes a las 6:00 a. m. (hora de Colombia) y guarda `data/` con un commit. También se puede lanzar a mano desde *Actions → Radar semanal → Run workflow*, opcionalmente con IDs. Tiene un límite de 330 minutos.
- **CI:** [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) corre en cada push los tests del auditor y los de la web, incluido un análisis de axe-core sobre la propia web (debe dar 0 incumplimientos WCAG).

## Web del ranking ("El radar")

Página estática en [`web/`](../web/) (HTML, CSS y JavaScript, sin frameworks) que lee `data/latest.json`, el `summary.json` de esa fecha, `history.json` y la ficha de cada sitio:

- **Radar animado:** cada punto es un portal. La distancia al centro depende de la nota (cada anillo son 10 puntos y el borde es 50 o menos) y el sector, del tipo de entidad. Con `prefers-reduced-motion` se apaga la animación.
- **Hallazgos de la semana** calculados en `summary.json` (`findings`): cuántos portales incumplen al menos una regla WCAG, las reglas más comunes contadas por sitio, desborde en móvil, medianas y nota por tipo de entidad.
- **Por qué importa:** la [Resolución 1519 de 2020 de MinTIC](https://www.cancilleria.gov.co/sites/default/files/Normograma/docs/resolucion_mintic_1519_2020.htm) (art. 3) exige WCAG 2.1 AA a los sujetos obligados desde el 1 de enero de 2022.
- **Radar 3D** (canvas 2D, sin WebGL ni librerías): plano inclinado con una baliza por portal, más alta cuanto más lejos está de 80, barrido con brillo, *ping* cuando el haz pasa y líneas de pantalla de fósforo. Se puede girar arrastrando. El botón **Vista plana** muestra el radar SVG, donde cada marca se enfoca con teclado. La animación se pausa cuando el radar no está en pantalla; con `prefers-reduced-motion` la web arranca en vista plana, sin barrido ni contadores.
- **Contadores** de los hallazgos y los indicadores que suben desde 0 al aparecer. Los lectores de pantalla leen siempre el valor final.
- **Tabla de posiciones** con filtro por tipo de entidad. En móvil muestra solo puesto, portal, nota y reglas WCAG.
- **Español e inglés:** botón ES/EN, enlace directo con `?lang=en`, y por defecto el idioma del navegador. Los textos están en `web/i18n.js`.
- **Tema claro y oscuro:** botón con sol/luna junto a ES/EN; la elección se guarda en el navegador (`localStorage`). La pantalla del radar 3D se mantiene oscura en ambos temas.
- **Gráficas:** medidor de nota promedio, un cuadro por portal, dona de incumplimiento, anillos en los hallazgos, tendencia semanal (de `history.json`), tabla de posiciones como mapa de calor y barra apilada con el peso de cada prueba.
- **Vista previa al compartir:** `og-image.png` (1200×630) se genera con `python -m radar og` a partir de `web/og.html` y el workflow semanal la regenera con los datos nuevos.
- **Ficha por sitio** con capturas, componentes de la nota, reglas WCAG explicadas en lenguaje claro, LCP, desborde móvil y evolución semanal. Se puede enlazar directamente con `#id`, por ejemplo `#dian`.
- **Identidad visual común "Rutas + Cota":** el Radar es la **línea Q** (QA). `web/tokens.css`, `web/components.css`, el monograma JAS (`marca/monograma-jas-oscuro.svg`) y los favicons son copias sin modificar de `identidad-visual/fase-2`. `web/brand.css` solo traduce esos tokens al radar. Los estados siempre llevan forma, texto y color: bueno ≥ 80 (círculo), regular 50–79 (triángulo) y malo < 50 (cuadrado). La página abre en tema oscuro (`data-theme="dark"`), porque el concepto es una pantalla de radar; el tema claro se elige con el botón.
- Si se actualiza la identidad, hay que volver a copiar esos archivos; no se editan aquí.

**Despliegue en Vercel (plan Hobby):**

1. En Vercel: *Add New → Project → Import* el repo `radar-gov-co`.
2. Deja *Root Directory* en la raíz. [`vercel.json`](../vercel.json) ya define el build: copia `web/` y `data/` a `dist/`, sin instalar dependencias.
3. *Deploy*. Desde ahí, cada push a `main` (incluidos los commits semanales del workflow con datos nuevos) publica una versión nueva sola.

Si la web muestra "No se pudieron cargar los resultados", revisa que `data/latest.json` exista en el último deploy y que el build haya copiado `data/` (pestaña *Build Logs* en Vercel).

## Qué revisar si algo se cae

| Síntoma | Qué revisar |
|---|---|
| El workflow no corrió | GitHub desactiva los cron tras 60 días sin actividad en el repo: reactívalo en *Actions*. |
| El workflow se cortó por tiempo | Revisa si algún sitio tiene un `Crawl-delay` alto en robots.txt; divide la corrida con `--only`. |
| Muchos sitios con `sin_respuesta` desde GitHub Actions | Algunos dominios .gov.co bloquean IP de centros de datos. Ejecuta `python -m radar run` en local y sube `data/` con un commit. |
| `Lighthouse (...): N de 3 corridas no pudieron analizar la página` | Que Chrome esté instalado (se puede forzar otro con `RADAR_CHROME_PATH`). Si las 3 fallan, esa vista queda sin dato. |
| Un sitio aparece `omitido_robots` | Su robots.txt cambió o no se puede leer; se respeta, no se fuerza. |
| Un sitio cambió de dominio | Corre `python -m radar verify` y actualiza `sites.yaml`. |
| El repo crece mucho | Las capturas son JPEG (~50–150 KB c/u, 60 por semana). Si molesta, se pueden mover a un almacenamiento aparte. |
