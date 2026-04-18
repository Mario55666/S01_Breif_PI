# Infografía Interactiva: IA & LLMs para el Diseño
### Instituto de Educación Superior Público Diseño y Comunicación — IDC
**Unidad de Investigación · Lima, Perú · 2026**

---

## Descripción general

Guía visual e interactiva de acceso libre sobre **Inteligencia Artificial, Machine Learning, Procesamiento del Lenguaje Natural (NLP) y Modelos de Lenguaje Grande (LLMs)**, diseñada específicamente para las cuatro carreras del IDC:

- Diseño Publicitario
- Diseño de Modas
- Diseño de Interiores
- Comunicación Audiovisual

El recurso está fundamentado en el capítulo de referencia de Garcia Quevedo & Kuri (2026) y complementado con fuentes científicas indexadas en Springer, ACM, arXiv, NBER, PNAS, OECD y BID.

---

## Archivo principal

| Archivo | Descripción |
|---|---|
| `IDC_IA_LLM_Infografia_v2.html` | Infografía interactiva completa — autocontenida, sin dependencias externas de archivos |

> **El archivo es completamente autónomo.** El logo institucional IDC, las fuentes tipográficas y todos los recursos gráficos están embebidos como `base64` o cargados desde CDN. Solo requiere conexión a internet para Chart.js (gráficos) y Google Fonts (tipografía).

---

## Estructura de contenidos

El documento se organiza en **9 secciones navegables** con scroll-spy activo:

| # | Sección | Descripción |
|---|---------|-------------|
| 1 | **¿Qué es?** | Ecosistema conceptual: IA → ML → Deep Learning → NLP → LLM. Diagrama jerárquico SVG interactivo. |
| 2 | **Tareas NLP** | 9 tareas del NLP con definición técnica precisa + 4 ejemplos por carrera (36 ejemplos totales). |
| 3 | **Historia** | Línea de tiempo evolutiva 1950–2026 con contadores animados y estadísticas clave. |
| 4 | **Funcionamiento** | Tres fases de generación de texto: tokenización, auto-atención y predicción probabilística. Fases SSL y RLHF. |
| 5 | **Tipos LLM** | Tabla comparativa: Open-Source / Open-Weights / Propietario — con indicadores de acceso. |
| 6 | **Limitaciones** | 6 limitaciones críticas en acordeón interactivo + autoevaluación con feedback inmediato. |
| 7 | **Por Carrera** | Tabs navegables con 6 aplicaciones específicas por programa académico (24 casos totales). |
| 8 | **Gráficos** | 9 visualizaciones comparativas con fuentes científicas indexadas por gráfico. |
| 9 | **Referencias** | 10 fuentes académicas con hiperenlaces DOI/arXiv directos. |

---

## Tareas NLP cubiertas

Cada tarea incluye definición técnica y 4 ejemplos reales por carrera:

1. Etiquetado Gramatical (POS Tagging)
2. Reconocimiento de Entidades (NER)
3. Análisis de Sentimientos
4. Traducción Automática
5. Resumen Automático de Textos
6. Generación de Texto
7. Procesamiento de Voz — STT / TTS
8. Modelado de Temas (Topic Modeling)
9. Moderación de Contenido

---

## Gráficos estadísticos con fuentes científicas

| # | Gráfico | Tipo | Fuentes clave |
|---|---------|------|---------------|
| 1 | Productividad creativa con/sin IA | Barras agrupadas | Noy & Zhang (2023) *Science* · Brynjolfsson et al. (2023) *NBER* |
| 2 | Adopción por carrera — 6 dimensiones | Radar | McKinsey (2024) · Adobe Future of Creativity (2023) |
| 3 | Incidencia de limitaciones LLM | Barras horizontales | Huang et al. (2025) *ACM TOIS* · Gallegos et al. (2024) · Zhao et al. (2024) |
| 4 | Calidad investigativa vs. integración | Líneas dobles | Bail (2023) *PNAS* · Korinek (2023) *NBER* · Garcia Quevedo & Kuri (2026) |
| 5 | Distribución del tiempo en proyectos | Barras apiladas | Brynjolfsson et al. (2023) · Dell'Acqua et al. (2023) *HBS* |
| 6 | Brecha salarial por competencias IA | Barras agrupadas | WEF (2023) · LinkedIn Economic Graph (2024) · OECD (2023) |
| 7 | Percepción de valor IA — Lima 2026 | Dona | Adobe (2023) · McKinsey (2024) · OECD Employment Outlook (2024) |
| 8 | Calidad de entregables por experiencia | Líneas dobles | Dell'Acqua et al. (2023) *HBS* · Noy & Zhang (2023) *Science* |
| 9 | Demanda laboral IA 2022–2026 | Área / región | LinkedIn (2024) · OECD (2023) · BID (2023) |

---

## Características técnicas

### Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 semántico | — | Estructura accesible con roles ARIA |
| CSS3 custom properties | — | Paleta institucional IDC, diseño responsive |
| JavaScript ES6+ | — | Interactividad, animaciones, IntersectionObserver |
| Chart.js | 4.4.3 | 9 gráficos estadísticos interactivos |
| IBM Plex Serif | — | Tipografía de encabezados (Google Fonts) |
| IBM Plex Sans | — | Tipografía de cuerpo (Google Fonts) |

### Paleta de colores institucional IDC

| Variable | Hex | Uso |
|---|---|---|
| `--idc-orange` | `#f3a100` | Acento principal, CTAs, íconos de énfasis |
| `--idc-blue` | `#0072b9` | Color dominante, navbar, headers, cards |
| `--idc-gray1` | `#555553` | Texto secundario, bordes |
| `--idc-gray2` | `#545452` | Fondo de elementos oscuros |

### Accesibilidad (WCAG 2.1 AA)

- **Skip link** al contenido principal
- Roles `aria-*` en todos los elementos interactivos
- Navegación por teclado completa: tabs (← →), acordeón (Enter/Space)
- `aria-live` en el bloque de quiz para lectores de pantalla
- `aria-label` descriptivo en todos los gráficos
- Contraste de color mínimo 4.5:1 en texto sobre fondo
- Diseño responsive funcional en pantalla, tablet y móvil

### Componentes interactivos

| Componente | Patrón UX | Descripción |
|---|---|---|
| Navbar sticky | Scroll spy | El ítem activo se resalta según la sección visible |
| Barra de progreso | Feedback de lectura | Muestra % de avance en tiempo real |
| Contadores animados | Ease-out cubic | Números que animan al entrar en viewport |
| Timeline | Reveal on scroll | IntersectionObserver con umbral 0.01 |
| Acordeón | ARIA expanded | Un panel abierto a la vez; cierre automático |
| Tabs de carreras | ARIA tablist | Navegación por flechas del teclado |
| Quiz | Feedback inmediato | Correcto/incorrecto con explicación y reset |
| Gráficos Chart.js | Lazy init | Se inicializan solo al hacer scroll hacia la sección |
| Logo IDC | Base64 embebido | PNG institucional autocontenido con filtro CSS blanco |

---

## Uso e implementación

### Abrir localmente

```bash
# Sin servidor — doble clic en el archivo
open IDC_IA_LLM_Infografia_v2.html

# Con servidor local (Python)
python3 -m http.server 8080
# Luego abrir http://localhost:8080/IDC_IA_LLM_Infografia_v2.html
```

### Requisitos

- Navegador moderno: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Conexión a internet requerida para: Chart.js (CDN jsDelivr) y Google Fonts
- Sin dependencias de servidor, base de datos ni frameworks externos

### Impresión / PDF

El archivo incluye estilos `@media print` que ocultan el navbar y la barra de progreso, y aplican saltos de página apropiados entre secciones. Para exportar como PDF usar la opción de impresión del navegador con destino "Guardar como PDF".

---

## Referencias bibliográficas

Las fuentes que fundamentan el contenido y los datos de los gráficos son accesibles mediante los hiperenlaces DOI/arXiv embebidos en el documento. A continuación las referencias principales:

- **Garcia Quevedo, D. & Kuri, J.** (2026). *Overview of AI, ML, NLP and LLMs.* En: *AI for Qualitative Research*. Springer. [doi:10.1007/978-3-032-08872-7_2](https://doi.org/10.1007/978-3-032-08872-7_2)
- **Vaswani, A. et al.** (2017). *Attention Is All You Need.* NeurIPS. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
- **Brown, T. et al.** (2020). *Language Models Are Few-Shot Learners.* NeurIPS. [arXiv:2005.14165](https://arxiv.org/abs/2005.14165)
- **Noy, S. & Zhang, W.** (2023). *Experimental Evidence on the Productivity Effects of Generative AI.* *Science*, 381(6654). [doi:10.1126/science.adh2586](https://doi.org/10.1126/science.adh2586)
- **Dell'Acqua, F. et al.** (2023). *Navigating the Jagged Technological Frontier.* HBS Working Paper 24-013. [doi:10.2139/ssrn.4573321](https://doi.org/10.2139/ssrn.4573321)
- **Brynjolfsson, E. et al.** (2023). *Generative AI at Work.* NBER Working Paper 31161. [doi:10.3386/w31161](https://doi.org/10.3386/w31161)
- **Huang, L. et al.** (2025). *A Survey on Hallucination in LLMs.* *ACM TOIS*, 43(2). [doi:10.1145/3703155](https://doi.org/10.1145/3703155)
- **Gallegos, I.O. et al.** (2024). *Bias and Fairness in LLMs: A Survey.* *Computational Linguistics*, 50(3). [doi:10.1162/coli_a_00524](https://doi.org/10.1162/coli_a_00524)
- **Ouyang, L. et al.** (2022). *Training LMs to Follow Instructions with Human Feedback (RLHF).* NeurIPS. [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- **Patil, A. & Jadon, A.** (2025). *Advancing Reasoning in LLMs.* [arXiv:2502.03671](https://doi.org/10.48550/arXiv.2502.03671)
- **Bail, C.A.** (2023). *Can Generative AI Improve Social Science?* *PNAS*, 120(44). [doi:10.1073/pnas.2314021120](https://doi.org/10.1073/pnas.2314021120)
- **McKinsey & Company** (2024). *The State of AI in 2024.* McKinsey Global Institute.
- **World Economic Forum** (2023). *The Future of Jobs Report 2023.* WEF.
- **LinkedIn Economic Graph** (2024). *Future of Work Report: AI.* LinkedIn.
- **OECD** (2023). *Artificial Intelligence and the Labour Market.* OECD iLibrary. [doi:10.1787/g2g9ff1d-en](https://doi.org/10.1787/g2g9ff1d-en)
- **BID** (2023). *El Futuro del Trabajo en ALC e IA.* Banco Interamericano de Desarrollo.

> Los preprints en arXiv son de acceso libre y gratuito. Los artículos con DOI de Springer, ACM y MIT Press requieren suscripción institucional o pueden consultarse mediante el Portal del MINEDU o solicitud de préstamo interbibliotecario.

---

## Créditos y autoría

| Campo | Detalle |
|---|---|
| **Institución** | Instituto de Educación Superior Público Diseño y Comunicación — IDC |
| **Unidad** | Unidad de Investigación |
| **Responsable** | Mg. Mario Rafael Quiroz Martínez |
| **Contacto institucional** | mquiroz@idc.edu.pe |
| **Web institucional** | [www.idc.edu.pe](https://www.idc.edu.pe) |
| **Año** | 2026 |
| **Versión del documento** | v2.0 |
| **Licencia de uso** | Recurso pedagógico de uso libre para fines educativos y de investigación no comercial — IDC 2026 |

---

## Historial de versiones

| Versión | Fecha | Cambios principales |
|---|---|---|
| v1.0 | 2026 | Versión inicial con paleta d3magindesign, tipografía Syne/DM Sans, 4 gráficos, 7 secciones |
| v2.0 | 2026 | Migración a paleta IDC (`#f3a100`, `#0072b9`), tipografía IBM Plex Serif/Sans, logo institucional PNG embebido, 9 tareas NLP con 36 ejemplos, 9 gráficos con fuentes científicas indexadas, 10 referencias con DOI/arXiv, 9 secciones navegables, navbar con 9 ítems, footer institucional con columnas de navegación |

---

*Infografía elaborada con fines pedagógicos sobre la base de: Garcia Quevedo, D. & Kuri, J. (2026). AI for Qualitative Research. Springer. doi:10.1007/978-3-032-08872-7_2*

*© 2026 IDC Unidad de Investigación — Instituto de Educación Superior Público Diseño y Comunicación, Lima, Perú*
