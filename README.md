# Actividad Gamificada DUA-Experiencial — S13

> **Del Problema a la Oportunidad** · Design Thinking · Protocolo de Oportunidades  
> Instituto de Diseño y Comunicación (IDC)  
> Taller de Emprendimiento e Innovacion Publicitaria

---

## 1. Descripcion del Proyecto

Archivo HTML **autocontenido** (single-file) que implementa una actividad gamificada DUA-Experiencial para la Sesion 13 del curso *Taller de Emprendimiento e Innovacion Publicitaria*. Los estudiantes, organizados en agencias consultoras de 2 a 5 integrantes, transitan 7 estaciones interactivas donde aplican las fases de ideacion del Design Thinking para transformar problemas diagnosticados en propuestas de diseno publicitario de alto valor.

El archivo incluye CSS, JavaScript, logos institucionales (base64) y toda la logica de interaccion en un unico documento. No requiere conexion a internet ni backend externo.

---

## 2. Estructura y Flujo (7 Estaciones)

| Estacion | Nombre | Mecanica | Nivel Cognitivo |
|---|---|---|---|
| **0** | Registro de Agencia | Formulario de equipo (2-5 integrantes + correo institucional) | --- |
| **1** | Activacion: "El salto de la raiz a la idea" | Decision multiple: distinguir sintoma vs. oportunidad vs. solucion impuesta | Reconocer |
| **2** | La pregunta HMW | Decision multiple: identificar una HMW bien formulada (ni amplia ni estrecha) | Discriminar |
| **3** | Simulador de tipos de innovacion | Clasificador tap-tap: incremental / disruptiva / radical | Analizar |
| **4** | Anagrama conceptual | Reconstruccion de terminos clave (INSIGHT, DISRUPTIVA, VIABILIDAD) | Evocar |
| **5** | Lienzo del Protocolo de Oportunidades | Formulario completo: usuario, insight, HMW, idea, tipo de innovacion, alianzas | Crear |
| **6** | Referencia Visual: Estilos Graficos | Timeline interactiva + quiz de discriminacion de estilos artisticos | Transferir |

**Secuencia pedagogica (Kolb):**  
Experiencia Concreta → Observacion Reflexiva → Conceptualizacion Abstracta → Experimentacion Activa → Referencia Visual

---

## 3. Estilo Visual: Expresionismo Aplicado a Web

La interfaz adopta un **lenguaje visual expresionista** que abandona la neutralidad corporativa para convertirse en un lienzo emocional, coherente con la tematica de creatividad e innovacion publicitaria del curso.

### Paleta de color

| Color | Hex | Funcion |
|---|---|---|
| Negro denso | `#08080e` | Fondo base |
| Magenta violento | `#e6005c` | Caos, acentos, errores, topbar |
| Amarillo electrico | `#ffe600` | Energia, progreso, atencion |
| Cian intenso | `#00b8ff` | Estructura, botones, enfasis |
| Verde acido | `#00e65a` | Aciertos, feedback positivo |

### Caracteristicas expresionistas implementadas

- **Fondo con manchas de color** — radiales difusas (magenta, cian, amarillo) sobre negro denso
- **Composicion oblicua** — `clip-path` angular en cards y botones; bloques decorativos inclinados (`skewY`) en la estacion 6
- **Tipografia que "grita"** — titulos y botones en `Impact`, `Arial Black`, `Haettenschweiler`; cuerpo en `Segoe UI` para legibilidad
- **Sombras duras** — sin blur (`box-shadow: 6px 6px 0`), en colores vivos
- **Transiciones brutales** — `cubic-bezier(.7,0,.3,1)` para microinteracciones bruscas y sorprendentes
- **Formas angulosas** — bordes rotos, nada de redondeo suave; los elementos "gritan" en la pantalla

### Legibilidad preservada

El contenido educativo (preguntas, definiciones, formularios, dossier, feedback pedagogico) mantiene **contraste alto** y tipografia legible. La expresion visual se concentra en los contenedores, titulos, bordes y estados interactivos — no en el texto de aprendizaje.

---

## 4. Tecnologias y Restricciones

- **HTML5** semantico, autocontenido, single-file
- **CSS3** con variables CSS, `clip-path`, gradientes radiales, sombras duras
- **JavaScript** vanilla (ES5-compatible), estado en memoria (`var` + objetos), sin frameworks
- **Assets embebidos** en base64: logos IDC color y blanco
- **Sin dependencias externas** (sin CDN, sin localStorage, sin backend)
- **Accesibilidad AA**: `prefers-reduced-motion`, roles ARIA, focus states
- **Fallback tactil**: todas las interacciones drag-and-drop funcionan con tap (tocar origen → tocar destino)

---

## 5. Como Usar

### Para docentes

1. Abrir el archivo `.html` en cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
2. Distribuir el archivo a los estudiantes (via campus virtual, USB, correo, etc.)
3. Los estudiantes se organizan en agencias (2-5 personas), registran su equipo y avanzan por las estaciones
4. El producto entregable es el **Protocolo de Oportunidades** (Estacion 5), generado como dossier imprimible
5. La actividad incluye al final una **nota de justificacion pedagogica** con matriz DUA + ciclo de Kolb para el docente

### Para estudiantes

- Solo necesitan un navegador web. No requiere instalacion ni conexion a internet.
- El progreso se mantiene durante la sesion (en memoria). Al cerrar la pestana se pierde — esto es intencional (diseno de sesion unica).
- Al completar el Protocolo de Oportunidades, usar el boton **"Imprimir protocolo"** para generar el PDF del entregable.

---

## 6. Branding Institucional

- **Colores institucionales IDC**: amarillo `#f3a100`, azul `#0072b9`, gris `#555553`
- **Logos**: IDC color (topbar) e IDC blanco (footer), ambos en base64
- **Footer**:  
  *Mg. Mario Quiroz Martinez — Unidad didactica Investigacion e Innovacion Tecnologica · Instituto de Diseno y Comunicacion*

---

## 7. Contenido Tematico de la Estacion 6 (Referencia Visual)

La estacion 6 presenta una **linea de tiempo visual** de estilos graficos a traves de la historia, con cards interactivas para cada periodo:

| Periodo | Estilo principal | Caracteristica clave |
|---|---|---|
| Prehistoria | Arte rupestre | Funcion ritual / simbolica |
| Edad Media | Romanico / Gotico / Bizantino | Espiritualidad religiosa |
| S. XV-XVI | Renacimiento / Manierismo | Humanismo y perspectiva |
| S. XVII-XVIII | Barroco / Rococo | Drama y ornamento |
| S. XIX | Realismo / Impresionismo | Cotidianidad y luz |
| Cubismo (1907-1917) | Fragmentacion geometrica, multiples planos | Ruptura |
| Expresionismo (1905-1930) | Distorsion emocional, colores agresivos | Subconsciente |

**Huella en diseno grafico** (solo para movimientos modernos):
- **Cubismo**: Collage, diseno editorial, carteles publicitarios
- **Expresionismo**: Tipografias irregulares, afiches de alto impacto emocional

**Quiz de discriminacion**: 3 preguntas interactivas donde el estudiante identifica el estilo predominante en propuestas visuales concretas (carteles de festival, portadas de revista, identidad corporativa).

---

## 8. Diagnostico Pedagogico (8 Variables)

| Variable | Valor |
|---|---|
| Tipo de contenido | Clasificacion / relacion / caso |
| Nivel cognitivo dominante | Analizar → Crear |
| Fase pedagogica | Practicar → Transferir |
| Grado de abstraccion | Medio-Alto |
| Necesidad de repeticion | Variada / contextual |
| Riesgo de aprendizaje superficial | Medio |
| Modo de interaccion | Decision + escritura |
| Tipo de error mas probable | Confusion terminologica (estilos cercanos) |

---

## 9. Archivos del Proyecto

```
Actividad_S13_Design_Thinking_IDC_actualizado.html   # Actividad principal (single-file)
README.md                                            # Este documento
```

---

## 10. Licencia y Autoria

- **Diseno pedagogico y metodologico**: Mg. Mario Quiroz Martinez  
- **Institucion**: Instituto de Diseno y Comunicacion (IDC)  
- **Unidad didactica**: Investigacion e Innovacion Tecnologica  
- **Metodologia**: DUA (Diseno Universal para el Aprendizaje) + Ciclo de Kolb  
- **Actividad S13**: Formulacion de Protocolo de Oportunidades con Design Thinking

---

> *"El error aqui es parte del metodo, no penaliza."* — Feedback pedagogico integrado en cada interaccion.
