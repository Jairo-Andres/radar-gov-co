# Metodología

[← Volver al README](../README.md)

## Nota global: componentes y pesos (metodología versión 2)

| Componente | Peso | Cómo se calcula |
|---|---|---|
| **Accesibilidad** | **35 %** | 50 % axe-core (WCAG 2.1 A y AA) + 50 % Lighthouse accesibilidad (promedio de móvil y escritorio) |
| **Móvil** | 20 % | Rendimiento móvil de Lighthouse (mediana de 3) **menos** 0,5 puntos por cada píxel de desborde horizontal a 390 px (tope de 50) |
| **Rendimiento** | 15 % | Rendimiento de Lighthouse en escritorio (mediana de 3) |
| **Buenas prácticas** | 10 % | Lighthouse, promedio de las medianas de móvil y escritorio |
| **SEO** | 10 % | Lighthouse, promedio de las medianas de móvil y escritorio |
| **Recursos fallidos** | 10 % | 100 menos 10 por cada recurso propio que responde con error HTTP (404, 500…) al cargar las páginas visitadas |

- La accesibilidad pesa más que cualquier otro componente: es el foco del proyecto.
- El rendimiento móvil se usa solo en "Móvil" y el de escritorio solo en "Rendimiento", para no contar dos veces la misma medición.
- Cada componente va de 0 a 100. La nota global es el promedio ponderado de los componentes disponibles; si falta más de la mitad del peso (por ejemplo, el sitio no cargó), no se asigna nota.
- **Semáforo:** verde ≥ 80, amarillo 50–79, rojo < 50.
- **Ranking:** de mayor a menor nota; los empates comparten puesto (1, 2, 2, 4).

Los pesos están en [`radar/scoring.py`](../radar/scoring.py) y se publican en cada `summary.json`.

## Detalle de cada medición

**Accesibilidad (axe-core).** Se revisan las 3 páginas visitadas en escritorio y la página de inicio en móvil, con las reglas WCAG 2.1 A y AA. Cada página parte de 100 y resta una vez por cada regla incumplida según su impacto (crítico 10, grave 6, moderado 3, menor 1): 40 imágenes sin texto alternativo cuentan como una sola regla incumplida. Por sitio se publican dos números distintos:

- `wcag_rules`: reglas WCAG **distintas** incumplidas (una regla que falla en varias páginas cuenta una vez).
- `wcag_cases`: **total de casos** (elementos afectados). Si una página se revisó en escritorio y en móvil, por cada regla se toma la vista con más casos, sin sumar ambas.

Los hallazgos se redactan de forma objetiva: "No cumple el criterio WCAG 1.1.1 (regla image-alt)".

**Móvil.** Vista de 390 × 844 px. El desborde horizontal se mide como `scrollWidth − ancho de pantalla` y penaliza de forma gradual desde el primer píxel, sin tolerancia (6 px restan 3 puntos; una página sin `meta viewport`, que se dibuja a 980 px y el navegador reduce al 40 %, resta el tope de 50). Si Lighthouse móvil no pudo medir, no hay nota móvil.

- **Dos lecturas:** el desborde se lee dos veces con 3 s de diferencia y cuenta la menor, para no penalizar un elemento que se acomoda tarde (un carrusel, un banner).
- **Evidencia:** cuando hay desborde se guarda `screenshots/<id>-mobile-overflow.jpg` con una línea en el borde de los 390 px, y la lista de elementos que ensanchan la página (los recortados por un contenedor no cuentan). Si el navegador reduce toda la página, la evidencia es la vista reducida y su escala.
- **Re-verificación:** `python -m radar recheck --only <ids> --date <fecha>` vuelve a cargar solo el inicio en móvil (una visita por sitio, con pausa) y guarda el resultado en `rechecks` de la ficha. Si la anomalía no se reproduce igual, se usa el valor confirmado **más bajo** (`overflow_px_verified`); una re-verificación nunca sube una penalización.

**Rendimiento y Lighthouse.** Lighthouse varía bastante entre ejecuciones, así que se corre **3 veces por vista** (móvil y escritorio) sobre la página de inicio y se publica la **mediana** de cada categoría y métrica (`performance_runs` guarda las 3 notas de rendimiento). Las auditorías fallidas que se listan vienen de la corrida mediana. Condiciones: en móvil, la limitación simulada por defecto de Lighthouse (red 4G lenta y CPU 4x); en escritorio, el preset `desktop`.

**Desde dónde se mide (series separadas).** El rendimiento depende de la red de origen: medir desde un PC en Colombia y desde un centro de datos de GitHub (normalmente en EE. UU.) da tiempos distintos para el mismo sitio. Por eso cada ubicación es una **serie aparte**:

- `data/local-co/`: mediciones desde el equipo de Jairo en Colombia (`--origin local-co`, el valor por defecto). La primera medición, del 2026-10-04, es de esta serie.
- `data/github-actions/`: la ejecución semanal automática (`RADAR_ORIGIN=github-actions` en el workflow).

Reglas:

1. **Una sola serie oficial**, definida en `sites.yaml` (`official_origin: github-actions`). Es la que publica la web y la que se compara semana a semana, porque corre sola en la nube como pide el plan (nada corriendo en el PC). `latest.json` apunta a su última medición; mientras no exista ninguna, apunta a la serie local y la web lo avisa.
2. **Nunca se mezclan series:** `history.json` guarda cada serie por separado y el cambio semanal solo se calcula dentro de la misma serie.
3. La serie local sirve de **contraste**: si un sitio sale sin respuesta desde GitHub (bloqueo de IP de centros de datos), se mide desde Colombia y se reporta en su propia serie, sin reemplazar la oficial.

Cada `summary.json` guarda `origin` y `measurement.from` (texto libre con `--measured-from` o `RADAR_MEASURED_FROM`).

**Recursos fallidos.** Son los recursos (imágenes, scripts, hojas de estilo, fuentes, páginas) que fallan **mientras se cargan las 3 páginas visitadas**. No se recorren los demás enlaces del sitio, porque eso rompería el límite de 3 páginas: es una muestra, no un inventario de enlaces rotos. Cada fallo se clasifica (`kind`):

| Tipo | Ejemplo | ¿Resta? |
|---|---|---|
| `http` | 404, 410, 500 | Sí: el servidor de la entidad confirma que el recurso no existe o falló |
| `blocked` | 401, 403, 407, 429 | No: suele ser un firewall o un límite de peticiones ante un robot, no un recurso roto |
| `network` | conexión reiniciada, DNS, tiempo agotado, bloqueo del navegador (ORB) | No: no se puede atribuir con certeza al sitio |

Los que no restan se publican en `failed_resources_unverified`.

**Regla de terceros.** Solo restan los recursos del propio dominio de la entidad y sus subdominios. Si el sitio está en la raíz de un sufijo compartido (por ejemplo `www.gov.co`), cuenta como propio solo ese host y sus subdominios, no cualquier dominio `.gov.co` de otra entidad. Los que fallan en dominios de terceros (CDN externos, analítica, widgets) se cuentan en `third_party_failures` pero no bajan la nota, porque la entidad no siempre los controla. Las cancelaciones normales del navegador (`net::ERR_ABORTED`) no cuentan.

## Sitios auditados y excluidos

Los 61 sitios están en [`sites.yaml`](../sites.yaml): Presidencia, GOV.CO y datos.gov.co, 17 ministerios, 17 entidades nacionales (DIAN, Registraduría, DANE, ICBF, ICETEX, Colpensiones, superintendencias, Senado, Cámara, IDEAM y otras), 4 órganos de control (Procuraduría, Contraloría, Defensoría y Fiscalía), 8 gobernaciones y 12 alcaldías de capitales. Los 30 primeros se verificaron el 2026-10-04 con `python -m radar verify`; el 2026-12-13 se agregaron 31 más (de 35 candidatos, 4 no respondieron o su robots.txt no permite la visita; están anotados al final del archivo). Con 61 sitios la medición semanal tarda unas 3 horas, dentro del límite de 330 minutos del workflow.

Excluidos en esa verificación:

| Sitio | Motivo |
|---|---|
| Ministerio TIC (mintic.gov.co) | robots.txt responde 403; si no se puede leer, se asume que no permite la visita |
| Ministerio de Igualdad (minigualdad.gov.co) | Dominio caído: no resuelve en DNS |
| Superintendencia de Industria y Comercio (sic.gov.co) | robots.txt no permite visitar la página de inicio |

Los otros 11 que respondieron quedaron como reserva, comentados en `sites.yaml`.

## Limitaciones

- "Recursos fallidos" solo cubre las 3 páginas visitadas por sitio.
- axe-core detecta automáticamente una parte de los problemas de accesibilidad; no sustituye una revisión manual.
- Aun con la mediana de 3 corridas, el rendimiento depende de la red de origen y de la carga del servidor ese día; la tendencia semanal es más confiable que un dato aislado.
- Los títulos de las auditorías de Lighthouse se guardan en español (`--locale=es`); los textos de ayuda de axe-core quedan en inglés en `help_en`.
