# Giallo Heladería Gourmet

Sitio web profesional para **Giallo Heladería Gourmet**, una heladería ubicada en San Bernardo, Costa Atlántica.

## Descripción

El proyecto presenta la identidad y propuesta de Giallo Heladería Gourmet mediante un sitio web moderno, responsive y orientado a la experiencia del usuario.

El sitio permite conocer la heladería, consultar los diferentes sabores disponibles, visualizar promociones y acceder a la información de contacto.

## Tecnologías utilizadas

- HTML5
- CSS3
- SCSS / Sass
- Bootstrap 5.3.8
- AOS (Animate On Scroll)
- Google Fonts
- Git
- GitHub

## Estructura del proyecto

```text
giallo-web/
│
├── assets/
│   ├── sabores/
│   └── imágenes principales
│
├── pages/
│   ├── contacto.html
│   ├── nosotros.html
│   ├── promociones.html
│   └── sabores.html
│
├── scss/
│   ├── base/
│   ├── components/
│   ├── layout/
│   ├── utilities/
│   └── main.scss
│
├── styles/
│   ├── style.css
│   └── style.css.map
│
├── index.html
├── package.json
├── package-lock.json
└── .gitignore

Caracteristicas

* Diseño responsive para dispositivos móviles, tablets y escritorio.
* Navbar responsive desarrollado con Bootstrap.
* Arquitectura SCSS organizada mediante partials.
* Uso de variables, mixins, nesting y @extend.
* CSS compilado mediante Sass.
* Animaciones nativas mediante @keyframes.
* Animaciones mediante la biblioteca AOS.
* Optimización SEO básica en todas las páginas.
* Meta descriptions y keywords específicas.
* Imágenes con atributos alt.
* Navegación interna entre las diferentes páginas.
* Catálogo de sabores de Giallo.
* Sección de promociones.
* Información de contacto y ubicación.

 Páginas

Inicio

Presentación de Giallo Heladería Gourmet y acceso a las principales secciones del sitio.

Sabores

Catálogo de sabores disponibles, organizado por diferentes categorías.

Promociones

Presentación de promociones y beneficios disponibles.

Nosotros

Información sobre la propuesta y la identidad de Giallo.

Contacto

Información para comunicarse con la heladería y conocer su ubicación.

 Responsive Design

El sitio fue desarrollado utilizando un enfoque responsive, incorporando breakpoints para:

* Mobile
* Tablet: 768px
* Desktop: 1024px
* Large: 1200px

Compilación de Sass

Para instalar las dependencias:

Bash
npm install

Para compilar el SCSS:

Bash
npm run sass

el archivo compilado se genera en:

styles/style.css

Despliegue

El sitio está desplegado mediante Vercel.

URL del sitio:
https://giallo-web.vercel.app

Autor

Sebastián Espinoza

Proyecto académico

Proyecto desarrollado como parte del aprendizaje de desarrollo web, aplicando HTML, CSS, responsive design, Bootstrap, SCSS, animaciones, Git y GitHub.