# P-08 — SEO local, contenido y autoridad

## Origen

Harold preguntó qué falta para tener mayor alcance SEO. Las fases 18-22 del
roadmap ya cubrieron la base técnica (Search Console conectado, schema
JSON-LD, sitemap, imágenes optimizadas, micro-animaciones). Lo que queda
pendiente es menos "técnico" y más de contenido, presencia local y
autoridad externa — las palancas que realmente mueven el tráfico orgánico
a mediano plazo.

## Decisiones de diseño

_(pendiente — se completa antes de empezar a construir cada entregable)_

## Entregables propuestos

- [x] **Google Business Profile** — ya existe y está verificado: ficha
      "ProSer", 5.0★ (17 reseñas), dirección y teléfono correctos.
      Decisión 2026-11-28: el sitio web del perfil se queda en
      `prosercps.org` (no se cambia a `haroldperez.com`).
- [x] **Schema `LocalBusiness`** — agregado en `/servicios/consulta/` con
      dirección (Calle 20 # 5-39, Torre de Profesionales, Pereira),
      horario (lun-sáb 8am-6pm) y área de servicio. Validado con
      validator.schema.org (0 errores). Commit `0a55f01`.
- [ ] **Calendario editorial del blog** — definir cadencia (ej. 2-4
      artículos/mes) y lista de términos de búsqueda objetivo en Colombia
      ("psicólogo en Pereira", "qué es la terapia ACT", "cuándo ir al
      psicólogo"), cruzando con lo que ya trae impresiones en Search
      Console.
- [x] **Revisión de Search Console** — ver hallazgos en Bitácora
      (2026-11-28).
- [x] **Enlazado interno** — agregados enlaces contextuales a
      `/servicios/consulta/` en los artículos de ansiedad, pareja, ACT,
      DBT y regulación emocional; y sección "Artículos relacionados" en
      `/servicios/consulta/` enlazando de vuelta al blog. Commit
      `eb46576`.
- [ ] **Core Web Vitals reales** — medir LCP/CLS en PageSpeed Insights /
      Search Console (no solo inferir por "imágenes optimizadas").
- [ ] **Backlinks** — gestionar enlaces desde las instituciones que
      aparecen en `/proyectos-sociales/` y `/proyectos/`, directorios de
      psicólogos colombianos, y notas de prensa/entrevistas.
- [ ] **E-E-A-T del autor** — enlazar perfiles profesionales (LinkedIn,
      colegio de psicología, certificaciones) desde los artículos del
      blog, no solo desde `/sobre/`.

## Bitácora de implementación

**2026-11-28 — Revisión de Search Console (haroldperez.com, últimos 3 meses):**
- 20 clics / 1.06 mil impresiones / CTR 1.9% / posición media 8.7.
- Casi todas las impresiones son de consultas de marca ("harold perez" 407
  impresiones, "kliné" 45) — poquísimo tráfico de búsquedas genéricas tipo
  "psicólogo en Pereira" o "qué es ACT". Esto confirma que el cuello de
  botella es contenido/autoridad, no algo técnico.
- Indexación sana: 23 de 24 páginas indexadas, 1 bloqueada por robots.txt
  (intencional).
- `/servicios/consulta/` tiene 17 impresiones y 0 clics, posición media
  10.1 — candidata a revisar título/meta description para mejorar CTR.
  2026-11-28: título y meta description actualizados anteponiendo
  "Psicólogo en Pereira" (antes "Consulta Psicológica Individual").
- Los artículos más nuevos (burnout docente, cuándo ir al psicólogo, DBT)
  aún no muestran impresiones — normal, son muy recientes.
- El redirect 301 del artículo viejo de ansiedad (`/blog/por-que-la-ansiedad-no-es-el-enemigo/`)
  funciona correctamente.
- Google Business Profile "ProSer" ya existe y está verificado (se
  encontró al buscar "Harold Pérez psicólogo Pereira" en Google) — no
  hacía falta crearlo.

## Checklist de testing manual

_(pendiente)_
