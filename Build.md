##### 1. gulp
* *noflag*
  * builds the project for **development** and starts the server.
* *--production*
  * builds the project for **production** and starts the server
* *--browse*
  * opens the project in your default browser after the build is complete

Includes:
* [clean](#2-gulp-clean)
* [global](#3-gulp-global)
* [client](#4-gulp-client)
* [sass](#5-gulp-sass)
* [jade](#6-gulp-jade)
* [build](#7-gulp-build)
* [sever](#8-gulp-server)
* [open](#9-gulp-open) (if *--browse*)

##### 2. gulp clean

Removes the *built* files (e.g. app.min.js or global.css).


##### 3. gulp global

Runs JSHint for all the project's files.


##### 4. gulp client

* *noflag*
  * concatenates the **client JS** files into **app.js**.
  * reloads the browser window
* *--production*
  * concatenates the **client JS** files into **app.min.js**.
  * removes the *debug specific functions* (e.g. console.log())
  * uglifies the files
  * reloads the browser window


##### 5. gulp sass

* *noflag*
  * compiles and merges the **Sass** files into **global.css**
  * autoprefixes the CSS rules
  * reloads the browser window
* *--production*
  * compiles and merges the **Sass** files into **global.min.css**
  * autoprefixes the CSS rules
  * minfies the CSS
  * reloads the browser window


##### 6. gulp jade

Used to watch **Jade** files in order to reload the browser's window on change.


##### 7. gulp build

Injects the local **CSS**, **JS** and **bower** into the template.


##### 8. gulp server

Runs **nodemon**.


##### 9. gulp open

If the *--browse* flag is sent, opens the project on a new window.
