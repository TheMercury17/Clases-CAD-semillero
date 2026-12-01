# Clases CAD — Semillero de Robótica

Repositorio oficial del ciclo de formación en **Diseño de Componentes Mecánicos para Robótica y Mecatrónica**, desarrollado en el **Semillero de Robótica de la Universidad Sergio Arboleda**.

- **Autor y facilitador:** Andrés Sebastián Coral Vallejo
- **Dirigido a:** Ricardo Andrés Fonseca Perdomo, Ph.D.

---

## ¿De qué trata el curso?

Este curso aborda el diseño mecánico aplicado a prototipos reales de robótica y mecatrónica mediante **CAD paramétrico** (con **SolidWorks** como herramienta principal y equivalencia completa para plataformas libres y gratuitas). El objetivo es superar el modelado empírico para construir piezas editables, toleradas, resistentes y listas para fabricación digital mediante impresión 3D (FDM) y corte láser.

La ruta formativa completa está concebida en un máximo de **3 sesiones modulares**:
1. **Clase 01 (disponible aquí):** Filosofía de diseño paramétrico, tolerancias, criterios DfM y modelado completo de un soporte funcional para actuador.
2. **Módulos complementarios (plan general):** Ensambles cinemáticos, validación estructural básica y documentación técnica normalizada.

---

## Contenido de la Clase 01 (Sesión Autocontenida)

La **Clase 01** está diseñada como una sesión autocontenida (duración máxima referencial de **2 horas**, sin cronometraje rígido) orientada a entender cómo pensar una pieza mecánica antes de dibujarla y cómo llevarla a manufactura real:

- **Ecosistema de software CAD:** Uso de **SolidWorks** y alternativas gratuitas/libres equivalentes (**Onshape**, **FreeCAD 1.0+** y **Autodesk Fusion**), junto con un diccionario práctico de herramientas entre plataformas.
- **Filosofía de diseño paramétrico:** Intención de diseño (*Design Intent*), anclaje al Origen `(0, 0, 0)` y planos principales, estados de restricción del croquis, higiene del árbol de operaciones y prevención del Problema de Nombrado Topológico.
- **Tolerancias y Diseño para Manufactura (DfM):** Ajustes con holgura, transición y apriete; compensación para boquillas FDM (`0.4 mm`), tornillería métrica normalizada `M3` (`ISO 273`), insertos térmicos, voladizos a `45°`, anisotropía entre capas, control de concentradores de esfuerzo y *kerf* en corte láser.
- **Taller práctico paso a paso (8 pasos):** Modelado completo del **Soporte Paramétrico en L para Servomotor Estándar (`MG996R` / `SG5010`)**, incluyendo prueba paramétrica de robustez, verificación de volumen teórico (`11.84 cm³`) y exportación a `.STEP` / `.STL` / `.3MF`.

---

## Estructura del Repositorio

```text
Clases-CAD-semillero/
├── README.md
├── Clase_01/
│   ├── Clase_01_Diapositivas_CAD.pptx        # Presentación animada (16:9)
│   └── Clase_01_Guia_Diseno_Mecanico_CAD.pdf # Guía teórico-práctica (6 páginas)
└── Fuentes/
    └── Fontsona5Royal.ttf                    # Tipografía principal usada en el material
```

---

## Recomendaciones antes de abrir el material

1. **Tipografías:** Aunque el archivo `.pptx` incluye fuentes incrustadas, si deseas editar libremente las diapositivas en PowerPoint sin sustituciones tipográficas, instala previamente [`Fuentes/Fontsona5Royal.ttf`](Fuentes/Fontsona5Royal.ttf) (clic derecho → *Instalar*). Las ecuaciones, cifras y símbolos utilizan **Cambria Math** (incluida de forma nativa en Windows y Microsoft Office).
2. **Software CAD recomendado:**
   - **SolidWorks (Institucional / Student):** [solidworks.com/solution/students](https://www.solidworks.com/solution/students)
   - **Onshape (Gratis en la nube):** [onshape.com/en/education/sign-up](https://www.onshape.com/en/education/sign-up)
   - **FreeCAD 1.0+ (Código abierto):** [freecad.org/downloads.php](https://freecad.org/downloads.php)
   - **Autodesk Fusion (Personal / Educativo):** [autodesk.com/products/fusion-360/personal](https://www.autodesk.com/products/fusion-360/personal)
