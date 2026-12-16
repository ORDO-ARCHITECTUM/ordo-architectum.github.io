# Ordo Architectum

**PER SCIENTIAM AD LUCEM** — *Por el conocimiento, hacia la luz.*

Ordo Architectum es una fraternidad tecnológica independiente dedicada al estudio, la construcción de sistemas y la formación de sus miembros. Sus valores son la fraternidad, el conocimiento, la disciplina, la ética y el progreso, y su camino se ordena en tres grados: I Aprendiz, II Compañero y III Maestro.

> **Nota de no afiliación:** Ordo Architectum no es una logia masónica oficial. No está afiliada a ninguna Gran Logia, no cuenta con su reconocimiento y no actúa en su nombre. Es una fraternidad independiente, con identidad, símbolos y textos originales.

La membresía es voluntaria y la salida es libre en cualquier momento, sin coerción ni represalias. La privacidad interna protege a las personas y el trabajo en curso; nunca encubre abusos ni ilegalidades.

**Contacto de admisión (Matrix):** [@voidbash:matrix.org](https://matrix.to/#/@voidbash:matrix.org)

## Contenido del repositorio

Este repositorio contiene el sitio web institucional de Ordo Architectum, una página única sin dependencias externas (sin fuentes web, sin frameworks, sin imágenes externas; solo HTML y CSS en un archivo, con los símbolos SVG locales):

- `index.html` — la página completa: manifiesto, principios, anonimato y soberanía de datos («Your Data, Your Own.», el principio más importante de la Orden, en la sección `#anonimato`), grados I–III, rangos y requisitos para subir de grado, El Signo del Arco (el signo de mano propio de la Orden, con sus pasos y significado), gobierno y cargos, departamentos, admisión, resumen constitucional y preguntas frecuentes. Sitio bilingüe: inglés por defecto, con botón EN | ES en la barra superior para activar el español; la elección se recuerda en el navegador (`localStorage`, clave `oa-lang`).
- `assets/logo.svg` — símbolo principal (arco con columnas, clave de bóveda y plomada); en la página va incrustado en línea.
- `assets/favicon.svg` — favicon del sitio.
- `assets/grado-1.svg`, `assets/grado-2.svg`, `assets/grado-3.svg` — insignias de los grados I, II y III.
- `assets/sello.svg` — sello institucional completo (nombre, lema, arco, columnas, estrella, plomada, gradas y laurel), dibujado por código vectorial.
- `assets/logo-mono.svg` — variante monocroma del símbolo.
- `assets/signo-del-arco.svg` — El Signo del Arco: dos manos con guantes blancos formando el arco, pulgares unidos abajo, clave con la A en la cúspide y plomada dorada en el hueco; dibujado por código vectorial. Se muestra en la sección `#signo` de la página.
- `.nojekyll` — indica a GitHub Pages que sirva los archivos tal cual, sin procesarlos con Jekyll.
- `README.md` — este archivo.

## Cómo publicar en GitHub Pages

1. Sube el contenido de esta carpeta (`index.html`, `assets/`, `.nojekyll` y este `README.md`) a la raíz de la rama `main` del repositorio.
2. En GitHub, abre el repositorio y ve a **Settings → Pages**.
3. En **Build and deployment → Source**, elige **Deploy from a branch**.
4. En **Branch**, selecciona la rama `main` y la carpeta raíz (`/ (root)`), y pulsa **Save**.
5. Espera a que GitHub termine de desplegar (suele tardar uno o dos minutos) y comprueba la URL que muestra la propia página de Settings → Pages.

## Sobre el dominio

La organización oficial es **[ORDO-ARCHITECTUM](https://github.com/ORDO-ARCHITECTUM)** en GitHub. Su sitio se publica desde el repositorio `ordo-architectum.github.io` de la organización, y GitHub Pages lo sirve en:

```
https://ordo-architectum.github.io/
```

El nombre de la organización lleva guion, así que el dominio también: `ordo-architectum.github.io`, no `ordoarchitectum.github.io`.
