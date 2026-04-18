# Brief Grupal · Proyecto Ilustrador · Hora 4

**Instituto de Educación Superior Público IDC — Diseño & Comunicación**  
Ciclo 2026-I · Área: Proyecto Ilustrador  
Autor: Mario Rafael Quiroz Martínez Mg. · d3magindesign

---

## Descripción

Herramienta interactiva de construcción de brief para la **Hora 4** de la asignatura Proyecto Ilustrador. Guía a equipos de 3 a 4 estudiantes a través de la definición de un proyecto editorial ilustrado dirigido a la infancia, articulando decisiones de audiencia, formato, paleta cromática, iconicidad, personaje y estructura modular dentro del marco normativo de publicidad infantil (ECA, CONAR, Conanda Res. 163).

El archivo es un **único HTML autocontenido** — sin dependencias externas de assets, sin backend, sin instalación. Se abre directamente en el navegador.

---

## Contexto pedagógico

| Momento | Actividad | Duración |
|---------|-----------|----------|
| Apertura | Análisis del caso Galletas Festival × Kidscorp (Roblox) | 5 min |
| Construcción | Completar el brief por secciones (Paneles 1–7) | 30 min |
| Presentación | Exposición grupal con cronómetro de 2 min | 10 min |

La herramienta integra el **caso Galletas Festival × Kidscorp** (Meteorito Ácido, Roblox 2025, Colombia) como disparador analítico previo a la construcción del brief. El caso permite contrastar decisiones de audiencia (13–17 años), nivel de iconicidad Moles (nivel 3–4 del motor 3D de Roblox), paleta cromática, estructura de módulos y límites normativos frente a las decisiones que tomará cada equipo para su audiencia y tema asignados.

---

## Temas asignados

Cada equipo recibe uno de los siguientes temas para su proyecto editorial infantil:

- 🐾 Animales
- 🔢 Números
- 🔤 Letras
- 🔷 Formas geométricas
- 😊 Emociones

---

## Estructura del brief (paneles)

### ★ Caso de Referencia — Galletas Festival × Kidscorp
Panel introductorio con video embebido (YouTube), métricas de campaña, análisis semiótico en 6 dimensiones (audiencia, iconicidad Moles, arquetipo de personaje, módulos, paleta cromática, marco normativo) y 5 preguntas detonantes que conectan el caso con cada decisión del brief.

### Panel 1 · Datos del Equipo
Nombre del equipo, número de grupo, docente, sección/turno, integrantes (uno por línea con código) y concepto creativo inicial en una oración.

### Panel 2 · Audiencia Objetivo
Selección del rango etario según la segmentación Kidscorp / ECA:

| Rango | Etapa | Iconicidad recomendada |
|-------|-------|----------------------|
| 0–3 años | Primera etapa | 7–9 |
| 4–6 años | Preescolares | 5–8 |
| 7–9 años | Escolares | 3–6 |
| 11–13 años | Preadolescentes | 1–4 |

Incluye campos de contexto de uso (aula / hogar / ambos) y mediación esperada (autónomo / con adulto / con docente), más justificación articulada al marco normativo.

### Panel 3 · Formato y Orientación
Orientación (apaisado / vertical / cuadrado), formato base (A4, A5, 20×20, 25×25 o personalizado), tipo de producto (libro ilustrado, abecedario, libro de actividades, digital) y número estimado de páginas.

### Panel 4 · Paleta Cromática
Hasta 4 color pickers con nombre editable, selección de estrategia cromática (análogos, complementarios, triádica, monocromática, mixta) y justificación desde la psicología del color infantil y restricciones CONAR.

### Panel 5 · Nivel de Iconicidad (Moles)
Grid interactivo de los 10 niveles de la escala de Abraham Moles, con descripción, audiencia sugerida por nivel y campo de justificación obligatorio. Incluye referencia al caso Festival (nivel 3–4 en Roblox 3D) como ancla comparativa.

| Nivel | Denominación | Audiencia típica |
|-------|-------------|-----------------|
| 1 | Fotografía real | 12+ |
| 2 | Foto retocada | 10+ |
| 3 | Hiperrealismo | 8+ |
| 4 | Realismo pintado | 7+ |
| 5 | Semi-realista | 7–9 |
| 6 | Estilizado | 5–6 |
| 7 | Cartoon puro | 4–6 |
| 8 | Abstracto simbólico | 3–5 |
| 9 | Icono minimal | 0–4 |
| 10 | Abstracción total | Arte |

### Panel 6 · Personaje Guía
Tipo (animal / humano / objeto animado / ser fantástico / sin personaje), función narrativa (guía / protagonista / compañero / narrador), nombre, rasgo principal y descripción visual. Incluye callout de restricciones CONAR Art. 37 y Conanda Res. 163.

### Panel 7 · Estructura de Módulos
Lista editable de módulos (unidades visual-narrativas del libro) con numeración automática, criterio de ordenamiento (temático, complejidad creciente, narrativo, alfabético/numérico) y campo de texto libre con tecla Enter para añadir rápidamente.

### Panel 8 · Presentación
Vista previa del brief completo, 5 preguntas de validación docente, botón de modo presentación y botón de impresión PDF.

---

## Funcionalidades

### Temporizador dual
- **30 minutos** — trabajo grupal de construcción del brief
- **2 minutos** — exposición oral por equipo
- **5 minutos** — modo adicional

Controles de inicio/pausa/reinicio. Alerta visual en rojo al minuto final.

### Modo Presentación (pantalla completa)
Muestra el brief resumido en 6 celdas (audiencia, formato, iconicidad, paleta, personaje, módulos) con el ícono y nombre del tema en pantalla completa sobre fondo oscuro. Incluye cronómetro de 2 minutos independiente para la exposición oral.

### Imprimir Brief PDF
El botón **Imprimir Brief PDF** genera un documento imprimible limpio en formato A4 que incluye:
- Logo IDC embebido
- Datos institucionales (equipo, grupo, sección, docente, fecha automática, integrantes, concepto)
- Las 6 secciones del brief con swatches de color reales
- Badge de iconicidad con número en naranja
- Fila de firmas (docente / representante del equipo / evaluación)
- Pie de página con datos de la asignatura

El resto de la interfaz queda oculto durante la impresión mediante `@media print`.

### Persistencia localStorage
Todos los campos del formulario (texto, selecciones, colores, módulos) se guardan automáticamente en `localStorage`. Al recargar la página, el equipo retoma exactamente donde dejó.

### Barra de progreso
Los pasos completados se marcan con ✓ verde. El paso activo se resalta en naranja. Permite navegar libremente entre paneles haciendo clic en cualquier paso.

### Callouts de referencia al caso Festival
Los paneles de Audiencia (2) e Iconicidad (5) incluyen callouts que anclan el análisis al caso Galletas Festival, facilitando la transferencia entre el análisis del caso y las decisiones propias del equipo.

---

## Preguntas de validación docente

Las siguientes preguntas aparecen en el Panel 8 para orientar la retroalimentación del docente durante las exposiciones:

1. ¿Por qué ese nivel de iconicidad para un niño de esa edad?
2. ¿Cómo justifican la paleta desde la psicología del color y las normas CONAR?
3. ¿El personaje podría generar presión psicológica según la Resolución 163 de Conanda?
4. ¿La estructura de módulos responde al nivel de desarrollo cognitivo de la audiencia?
5. ¿Cómo se diferencia su propuesta de la publicidad infantil convencional?

---

## Marco normativo integrado

| Instrumento | Contenido relevante |
|-------------|-------------------|
| ECA (1990) — Estatuto del Niño y del Adolescente | Define niño hasta 12 años y adolescente hasta 18 |
| Código de Defensa del Consumidor (1990) | Prohíbe publicidad que explote la inexperiencia infantil |
| CONAR Art. 37 | Ninguna pieza puede apelar imperativamente al consumo dirigido a niños |
| Conanda Res. 163 | Tipifica como abusiva la comunicación de marketing que persuada a menores a consumir |
| Segmentación Kidscorp | Cuatro etapas de relación con marcas (0–3, 4–6, 7–9, 11–13) |

---

## Caso de referencia: Galletas Festival × Kidscorp

**Meteorito Ácido** · Roblox · Colombia · 2025

| Indicador | Valor |
|-----------|-------|
| Jugadores únicos | 23.977 |
| Sesiones totales | 33.326 |
| Horas de exposición de marca | 3.194+ |
| Tiempo promedio en concurso | 7 min (+133% vs. fuera de concurso) |
| Audiencia principal | 56,5% adolescentes 13–17 años |
| Tráfico por teleports internos | 69,5% |

Zonas del mundo: Snack Zone · Fashion Zone · Game Zone (Caverna Obby + Tiles Game).

Análisis semiótico incluido en la herramienta: audiencia / iconicidad Moles nivel 3–4 / arquetipo de personaje (objeto animado + astronauta guía) / estructura de módulos / paleta triádica ácida / zona gris normativa CONAR–Conanda para 13–17 años.

---

## Especificaciones técnicas

| Característica | Detalle |
|----------------|---------|
| Tipo de archivo | HTML5 único autocontenido |
| Dependencias externas | Google Fonts (Syne, DM Sans, DM Mono) · YouTube embed (Panel ★) |
| Assets embebidos | Logo IDC en base64 (PNG) |
| Almacenamiento | `localStorage` — sin cookies, sin servidor |
| Impresión | `@media print` — documento A4 limpio |
| Compatibilidad | Chrome 90+ / Firefox 88+ / Edge 90+ / Safari 14+ |
| Paleta de color | IDC: `#f3a100` · `#0072b9` · `#555553` · `#ffffff` / Navy: `#1B2A4A` |
| Tipografía | Syne (títulos) · DM Sans (cuerpo) · DM Mono (etiquetas/código) |
| Responsive | Sí — adaptado a pantallas de 1024 px en adelante |

---

## Uso en aula

1. **Abrir** `brief-grupal-hora4.html` en el navegador del equipo (o compartir desde el proyector del docente).
2. **Panel ★ — Caso** → ver video, leer métricas, discutir las 5 preguntas detonantes (5 min).
3. **Seleccionar tema** en la barra lateral (animales / números / letras / formas / emociones).
4. **Completar paneles 1–7** con el temporizador de 30 min activo.
5. **Panel 8** → activar Modo Presentación para la exposición de 2 min por equipo.
6. **Imprimir Brief PDF** para entregar al docente o archivar en el portafolio.

> **Nota:** El brief se guarda automáticamente. Si la sesión se interrumpe, al reabrir el archivo en el mismo navegador los datos estarán disponibles.

---

## Archivos del proyecto

```
brief-grupal-hora4.html   — herramienta principal (archivo único)
README.md                 — este documento
```

---

## Créditos y referencias

- **Kidscorp** — *Cómo entender, clasificar y diferenciar: niños y adolescentes en subsegmentos* (2024)
- **CONAR** — *Código Brasileño de Autorregulación Publicitaria*, Art. 37
- **Conanda** — *Resolución 163/2014* — tipificación de comunicación abusiva hacia niños
- **ECA** — *Estatuto del Niño y del Adolescente*, Brasil, 1990
- **Moles, A.** — *Théorie de l'information et perception esthétique* (1958) — Escala de iconicidad
- **Kidscorp × Galletas Festival** — Caso *Meteorito Ácido*, Roblox, Colombia, 2025

---

*IDC · Proyecto Ilustrador · Ciclo 2026-I · d3magindesign · Mario Rafael Quiroz Martínez Mg.*
