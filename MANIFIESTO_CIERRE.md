# Manifiesto de cierre de la memoria

- Fecha de trabajo: 2026-12-23
- PDF histórico preservado: `versiones memoria/memoria_v5.pdf`
- Versión candidata: `versiones memoria/memoria.v2026.12.23-rc1.pdf`

## Evidencia inicial

- Commit de partida: `15dd423b0b2c62d49c1b58470afcb070e83261f2`.
- No se encontró un fichero `LICENSE`, `COPYING` ni `NOTICE` en el repositorio. La visibilidad pública del repositorio no establece por sí sola una licencia de código. La decisión de licencia sigue pendiente; no se atribuirá MIT, Apache u otra licencia al código.
- No hay un GeoTIFF local en este checkout. `matlab/data/DESCARGAR_SRTM.md` menciona USGS EarthExplorer y una alternativa de OpenTopography, pero no identifica cuál produjo el fichero histórico, ni su fecha de descarga, checksum, tratamiento real de NoData o licencia.
- En las comprobaciones web del 2026-12-23, USGS describe SRTM 1 Arc-Second Global como datos de distribución abierta, datum horizontal WGS84, datum vertical EGM96 y resolución de 1 segundo de arco; indica que algunos tiles pueden conservar vacíos. La ficha de SRTM GL1 de OpenTopography indica licencia no proporcionada y coordenadas WGS84/EPSG:4326 y EPSG:5773 verticales. Se añadieron estas fuentes a la bibliografía y se documentaron como candidatas, no como evidencia de procedencia del GeoTIFF ausente.
- Se añadió `TFG GD5G/figs/captura_demo_sintetica.png`, captura directa de Chrome 159 en 1600×1000 durante una ejecución local del frontend y backend con datos sintéticos aislados. Se insertó como Figura 4.1 con atribución a OpenStreetMap y una advertencia explícita de que no son mediciones ni validación de cobertura.
- Backend, ejecutado con `mvn -B -f backend\\pom.xml test`: 82 casos, 79 ejecutados sin fallos y 3 omitidos (GeoTIFF local, recomendación con raster local y comparación histórica).
- Node.js 24.13.0 y npm 11.13.0 están disponibles. Las pruebas Node del frontend finalizaron 9/9. `npm run build` finalizó correctamente; mantiene avisos por presupuesto del bundle inicial (753,96 kB frente a 600 kB) y dependencias CommonJS (`leaflet`, `leaflet.heat`, `rbush`).
- MATLAB R2025b Update 4 y Communications, Mapping y Antenna Toolboxes están disponibles. El control MATLAB sintético y `SyntheticMatlabComparisonTest` Java finalizaron correctamente: perfil plano y cresta con diferencia inferior a $10^{-8}$ dB.
- MiKTeX pdfTeX/BibTeX 25.12 y `IEEEtran.bst` están disponibles. `latexmk` no puede ejecutarse porque falta Perl; la compilación manual limpia con `pdflatex`, `bibtex` y dos pasadas finales de `pdflatex` produjo un PDF A4 de 108 páginas, sin avisos de referencias/citas ni cajas desbordadas. El PDF se copió a `versiones memoria/memoria.v2026.12.23-rc1.pdf` y se verificó su SHA-256 contra el resultado compilado.
- SHA-256 de la RC1: `CFFFF44C8EFF8AF41E3E0E7742E13EC5214DCD67830F931CC37DF4E4C7789D12`. `versiones memoria/memoria_v5.pdf` continúa presente; no se modificó.
- Docker y Docker Compose no están disponibles en el equipo actual; no se validó sintaxis, construcción ni ejecución del compose.

## Registro de cambios

| Fase | Estado | Archivos / resultado |
|---|---|---|
| 1. Limpieza y coherencia | Hecha | Capítulos 1--6 y anexos contrastados con la implementación; corregidos alcance, UUID, rutas API, componentes, umbrales, límites de validación y afirmaciones de licencia. |
| 2. Evidencia visual | Hecha | Captura real de la app con datos sintéticos, incorporada como Figura 4.1; no se usaron maquetas. |
| 3. Bibliografía IEEE | Hecha | Estilo IEEE numerado; compilación sin referencias ni citas sin resolver. |
| 4. Uso de LLM | Hecha | Declaración incluida en el capítulo 1. |
| 5. Docker/demo | Bloqueada | No hay CLI Docker ni Compose en el equipo; no se declara validación del compose. La app sí se ejecutó directamente con backend/frontend locales y datos sintéticos. |
| 6. Validación y resultados | Hecha | Maven 82 (79 superados, 3 omitidos), frontend 9/9, build Angular correcto y control Java--MATLAB sintético satisfactorio. No se afirma validación de campo. |
| 7. Resumen/abstract | Hecha con límite | Resumen español actualizado al final; el abstract inglés permanece borrador pendiente de visto bueno del tutor. |
| 8. Compilación/PDF | Hecha | RC1 compilada en copia limpia, 108 páginas, sin referencias/citas sin resolver ni cajas desbordadas. `memoria_v5.pdf` se conserva sin modificar. |

## Decisiones aún necesarias del autor

- Elegir y aprobar una licencia concreta de código antes de crear `LICENSE` o declarar una licencia efectiva en la memoria.
- Confirmar la procedencia exacta y los términos aplicables al GeoTIFF histórico, o sustituirlo por un dataset con procedencia documentada antes de reproducir escenarios que dependan de él. Las fichas USGS/OpenTopography consultadas no identifican el fichero histórico; OpenTopography no proporciona licencia de uso.
- Revisar y completar personalmente agradecimientos y dedicatoria.
- Obtener visto bueno del tutor al resumen en español antes de traducirlo al inglés.
