> ToDo: Shall explain every single folder and why is this structured on this way.

# Index
 - [Folder structure](#folder-structure)
 - [JS](#js)
 - [Components](#components)
 - [Pages](#pages)
 - [Services](#services)
 - [CSS](#css)
 - [Dist](#dist)

# Folder structure
El codigo, pese a ser Angular 1.x se estructurará desde el minuto uno en componentes. Estos componentes podrán ser directivas (componentes atómicos o moleculares) o páginas. También habrá una carpeta con servicios comunes a toda la aplicación. Esto es:
```
/js
/css
/components
 |  /component-name
 |   |  - view.html
 |   |  - directive.js
 |   |  - controller.js
 |   |  - service.js
 |   |  - styles.scss
 |  /other-component
 |   |  ...
 |  ...
/pages
 |  /page-name
 |   |  - view.html
 |   |  - directive.js
 |   |  - controller.js
 |   |  - service.js
 |   |  - styles.scss
 |  /more-pages
 |   |  ...
 |  ...
/services
    - api.js
    - local-storage.js
    - cache.js
    - ...
/dist
 |  /js
 |   |  - app.min.js
 |   |  - app-debug.js
 |   |  - test.js
 |  /components
 |   |  /component
 |   |   |  - view.html
 |   |  /other-component
 |   |   |  - ...
 |  /pages
 |   |  /page
 |   |   |  - view.html
 |   |  /other-page
 |   |   |  - ...
 |  - index.html
- index.html
- ...
```
[^ back to the top](#index)

# JS
> ToDo
[^ back to the top](#index)

# Components
> ToDo: Link the "components page" here.
[^ back to the top](#index)

# Pages
> ToDo
[^ back to the top](#index)

# Services
> ToDo
[^ back to the top](#index)

# CSS
> ToDo:
> This folder will be created with [gulp](https://github.com/Videona/platform-frontend/wiki/gulp).
[^ back to the top](#index)

# Dist
> ToDo:
> This folder will be created with [gulp](https://github.com/Videona/platform-frontend/wiki/gulp).
[^ back to the top](#index)
