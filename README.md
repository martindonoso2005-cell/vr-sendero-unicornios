# Se
## Objetivos
- Construir un **entorno inmersivo 360°** en A-Frame que funcione en el navegador, en el celular y en visores VR.
- Diseñar una navegación entre mundos que no dependa de controles: **teletransporte por mirada** con retícula.
- Generar los panoramas por código para controlar su estilo y su resolución.

## Descripción
Un sendero de fantasía con unicornios que se recorre mirando alrededor. Frente al usuario flotan cuatro esferas-portal, cada una con un mundo distinto (día, atardecer, noche y bosque). Al mirar una esfera o hacer clic en ella, el usuario viaja a ese mundo con un fundido.

## Público y contexto de uso
Niños y familias, o cualquier persona que prueba la realidad virtual por primera vez. Se puede usar en un computador, en un celular con Cardboard o en un visor como Meta Quest. La interacción por mirada permite usarlo sin mandos.

---
ndero de Unicornios VR
**Asignatura:** Taller de Diseño de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Ejercicio:** Unidad 3 · Módulo 03: Realidad Virtual y Entornos Inmersivos 360° (A-Frame)  
**Estudiante:** Martín Donoso  
**Experiencia publicada:** https://martindonoso2005-cell.github.io/vr-sendero-unicornios/

Entorno virtual 360° interactivo hecho con [A-Frame](https://aframe.io) 1.7. Cuatro panoramas equirectangulares (4096×2048) de un sendero con unicornios se proyectan sobre esferas:

- **Esfera envolvente** (radio 120, cara interior): el mundo en el que estás.
- **Cuatro esferas-portal** flotando frente a ti, cada una texturizada con un panorama. Al seleccionarlas viajas a ese mundo con un fundido.

| Mundo | Archivo |
|---|---|
| Día arcoíris | `assets/panoramas/dia_arcoiris.jpg` |
| Atardecer mágico | `assets/panoramas/atardecer_magico.jpg` |
| Noche estrellada | `assets/panoramas/noche_estrellada.jpg` |
| Bosque pastel | `assets/panoramas/bosque_algodon_pastel.jpg` |

## Proceso e iteraciones
1. **Panoramas generados por código:** un script en Python (numpy + Pillow) genera las 4 imágenes equirectangulares de 4096×2048, con el mismo estilo pastel.
2. **Escena base:** esfera envolvente con el mundo actual y cuatro esferas-portal texturizadas con cada panorama.
3. **Teletransporte por mirada:** segunda iteración, con una retícula que llena un aro en 1,8 s y portales con efecto de vórtice. El portal del mundo actual se marca con un anillo dorado y no se puede elegir.
4. **Límites de movimiento:** WASD queda limitado al centro para que el usuario no salga de la esfera.

![Escena con los cuatro portales](docs/escena.jpg)

## Tecnologías
- **A-Frame 1.7** (sobre Three.js) con **WebXR** para el modo VR.
- Componentes propios en `js/componentes.js`.
- **Python** con numpy y Pillow para generar los panoramas.
- Publicado con **GitHub Pages**.

---

## Controles

- **Escritorio:** arrastra para mirar, WASD para caminar (limitado al centro), clic en una esfera o teclas 1–4.
- **Visor VR (Quest, etc.):** botón VR, apunta con el láser de cualquier mando y pulsa el gatillo.
- **Mirada (gaze) — cualquier dispositivo, incluido Cardboard:** apunta la retícula del centro a un portal; el aro se llena en 1,8 s y te teletransporta a ese mundo. El portal del mundo actual queda marcado con un anillo dorado y no se puede seleccionar.

## Ejecutar en local

Necesita un servidor HTTP (las texturas no cargan con `file://`):

```bash
python -m http.server 8000
```

y abre http://localhost:8000.

## Estructura

```
index.html              escena A-Frame
js/componentes.js       gestor-mundos, esfera-mundo, destellos, movement-bounds
assets/panoramas/       las 4 imágenes equirectangulares
herramientas/generar_panoramas.py   script (numpy + Pillow) que genera los panoramas
```

Para regenerar los panoramas: `pip install numpy pillow` y `python herramientas/generar_panoramas.py 4096`.
