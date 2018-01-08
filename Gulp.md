[ToDo]

Gulp is just a task manager. It makes automatic work, such as bundle all the js files, minify the code, prepare the tests or watch changes, easy. That's why it has its own post on this wiki. 

# Tasks
A task is, basically, a simple action who you'll perform several times in the same way during all your code lifetime. Just give it a name, and tell gulp to do it, or automatize it to happen when you need it.

## Existing tasks
There are some tasks created to make your dev work easy.
 - **js**: Join and minify all app js, and put it into `/dist/js` (both joint and minified versions). [More info](#js).
 - **html**: Move all HTML files (views) to /dist, keeping folder structures. [More info](#html).
 - **tests**: Join all tests, and put it into `/dist/js/test.js`. [More info](#tests).
 - **serve**: Create a server to test in your machine and serve your files. [More info](#serve).
 - **build**: Execute (in parallel) `js`, `html` and `tests`. [More info](#build).
 - **watch**: Start a watcher that update `/dist` files every time a source file change (launch it specific task). [More info](#watch).

> Important note:
> ./*/whatever --> one folder level: ./match/whatever
> ./**/whatever --> any folder level: ./this/wil/also/match/whatever

### js
Join and minify all app's js, and put it into `/dist/js` (both joint and minified versions). It read the following routes and files:
```javascript
[
	'./js/**/**.js', 
	'./languages/**/**.js', 
	'./services/**/**.js', 
	'./components/**/**.js', 
	'./pages/**/**.js', 
	'!./gulpfile.js', 
	'!./**/**.spec.js',
	'!./node_modules/**',
	'!./dist/**'
]
```

Basically, every javascript file in `/js`, `/languages`, `/services`, `/components` and `/pages`. Also, it ignores every file containing `.spec.js` on its name.

On debug, you'll see a task called 'Join JS'. This is.

It will bundle everything into a file and will create a version "as is", called `app-debug.js` and a minified one called `app.min.js`. Both of them will be in `/dist/js` folder.

### html
Move all HTML files (views) to `/dist`, keeping folder structures.

It matches the following files:
```javascript
[
	'./**/**.html',
	'!./index.html',
	'!./_**/**',
	'!./node_modules/**',
	'!./dist/**'
]
```
Actually, every HTML file, excepting the ones located in `/node_modules`, `/dist`, any folder starting with `_` _(an underscore)_ and `index.html`.

On debug, you'll see a task called 'Move HTML'. This is.

### tests
Join all tests, and put it into `/dist/js/test.js`. It matches the following files:
```javascript
[
	'./test-globals.js', 
	'./**/**.spec.js',
	'!./node_modules/**',
	'!./dist/**'
]
```
On debug, you'll see a task called 'Join tests'. This is.

### serve
It creates a server in port 8080 to serve the files. If you have another server installed, and you want to run the code there, you won't need this task. It self-refreshes the page when related file changes are detected. This will take you off the busy thing of refresh the page every new change.

### build
_[Bulk task]_

It just execute [js](#js), [html](#html) and [tests](#tests) in parallel. Is also the main task to execute (if you call `gulp` with no arguments).

### watch
_[Bulk task]_

Watch every task related files for changes, and execute the file related tasks on change ([js](#js), [html](#html) or [tests](#tests)).