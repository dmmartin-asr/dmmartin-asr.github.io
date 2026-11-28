# dmmartin // sys

Portfolio de **dmmartin** ([DMM]), estudiante de 2.º de ASIR: sistemas, redes, automatización y seguridad.

🌐 **https://dmmartin-asr.github.io**

## Qué incluye

- Pantalla de carga tipo arranque de sistema, cursor personalizado y navegación con «islas» animadas tipo notch.
- Sección «Sobre mí» con foto de perfil y roadmap de próximos proyectos.
- Interruptor **Modo Explicativo (Para todos)** / **Modo Técnico (IT / Empresas)** que cambia todos los textos.
- Vídeo introductorio animado en SVG (3 escenas, subtítulos según el modo).
- Mapa interactivo de los módulos técnicos de ASIR.
- Demo simulada de [`sentinel-audit`](https://github.com/dmmartin-asr/sentinel-audit) con informe HTML/JSON y sello [DMM].
- Fondo animado en Canvas que respeta `prefers-reduced-motion`.

## Tecnología

HTML5, CSS3 y JavaScript en un único `index.html`, con [GSAP](https://gsap.com) para las animaciones. Sin compilación, sin cookies ni analítica. Alojado gratis en GitHub Pages.

## Editar

| Qué | Dónde (en `index.html`) |
| --- | --- |
| Correo y LinkedIn | `const CONTACT = { … }` al principio del `<script>` |
| Cualquier texto de la web | atributos `data-exp` (explicativo) y `data-tec` (técnico) |
| Subtítulos del vídeo | `const SCENES = [ … ]` |
| Módulos del mapa ASIR | `const MODS = { … }` |
| Resultados de la demo | `const FINDINGS = [ … ]` |

Licencia: MIT.
