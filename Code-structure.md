# Index
 - [Folder structure](#folder-structure)
 - [JS](#js)
 - [Components](#components)
 - [Pages](#pages)
 - [Services](#services)
 - [CSS](#css)
 - [Dist](#dist)

# Folder structure
The code, even being an Angular 1.x app, will be structured from the very beginning in components. These components might be components (directives) or pages. Also, there will be a "services" folder, with factories and services shared with every page and component throught all the aplication.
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

The basic app files. Here will go every custom dependencies who can't be loaded using npm. While this folder's files are short, will be in the root. If it grows, a new folder structure will be decided inside here.

Basic app info (modules, router, language configuration...) will be in app.js, inside this folder.

[^ back to the top](#index)

# Components
> For inner components structure, please, refer to [Component Structure page](https://github.com/Videona/platform-frontend/wiki/Component-structure) in this wiki.

Here will go every component of the app. Each component will have its own folder, with every file it needs. Here you might find atoms and molecule components. 

[^ back to the top](#index)

# Pages
In this folder, there are all app views. Each one is an inner folder, named as the page name. Inside there, is just a very big component, who instead of exposing a directive with all the data, exposes directly the view, to be loaded from the router.

> More info about how components work can be found in [Component Structure page](https://github.com/Videona/platform-frontend/wiki/%5B-%5D-Component-structure), on this wiki.

[^ back to the top](#index)

# Services
This folder contains common (angular services)[https://docs.angularjs.org/guide/services] for all the app. There are not directly related with any component nor page (session, api calls...). Each one will be a `.js` file inside this folder.

[^ back to the top](#index)

# CSS
> This folder and all the content inside will be created with [gulp](https://github.com/Videona/platform-frontend/wiki/gulp).

On this folder, you'll find all the CSS stylesheets generated from SASS ones. It keeps the original pages and components structure. Highly recommended DON'T update directly this files, since will be overwritten from SASS files next time somebody executes `gulp styles` or `gulp build`.

If you need some CSS to be updated, update the styles inside the correct component SAAS, outside this folder.

[^ back to the top](#index)

# Dist
> Almost all the content in this folder will be created with [gulp](https://github.com/Videona/platform-frontend/wiki/gulp).

This folder contains the production version of the app. It includes an `index.html`, a `/js` folder, this both joint and minified versions of all the javascript app, and the joint version of all tests, and a `/css` folder, with a minified version of the app styles.

The only file who does not auto-create with `gulp build` is the `index.html`. It contains the reference to all files gulp will create. Also, there are the references to all dependencies in a CDN (instead of including it locally). **NEVER REMOVE THIS FILE**.

[^ back to the top](#index)
