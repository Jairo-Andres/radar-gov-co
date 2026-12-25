# Límites éticos y legales

[← Volver al README](../README.md)

Marco: Ley 1273 de 2009 (delitos informáticos en Colombia).

El Radar se comporta como un visitante normal:

- **Máximo 3 páginas distintas por sitio** (inicio + 2 internas), impuesto en el código aunque `sites.yaml` pida más.
- **Pausa de al menos 3 segundos antes de cada carga** (5 s por defecto, o el `Crawl-delay` de robots.txt si es mayor). Todo es secuencial: un sitio a la vez y una carga a la vez.
- **Una vez por semana.**
- **Respeta `robots.txt`.** Si robots.txt no permite la página de inicio, o no se puede leer (403, 5xx), el sitio se omite.
- **User-Agent identificable:** `RadarGovCo/1.0 (proyecto academico; linkedin.com/in/jairo-andres31-analyst)`.
- **Nada de** pruebas de carga, escaneo de vulnerabilidades, inicios de sesión ni envío de formularios. Las páginas internas excluyen accesos, cuentas, búsquedas y URLs con parámetros.
- **Hallazgos de seguridad:** si algo aparece por casualidad (errores de certificado, HTTPS, cabeceras de seguridad de Lighthouse), no se publica: se guarda en `private/` (ignorado por git) para avisar a la entidad o a ColCERT.

Tráfico por sitio y semana: 1 lectura de robots.txt, 8 cargas de la página de inicio (escritorio y móvil con Playwright, y 3 de Lighthouse por cada vista) y 1 carga de cada una de las 2 páginas internas. Son 11 cargas en unos 3 minutos (medido en la prueba del 2026-10-04), siempre con pausa entre una y otra.
