#### What is gulp?

[gulp](http://gulpjs.com/) is a build tool. Just like [rake](https://github.com/ruby/rake) is for the ruby community, [MSBuild](https://github.com/Microsoft/msbuild) is for .NET world. If you have heard of make, [ant](http://ant.apache.org/), then you can imagine gulp in the same line of [build automation tools](https://en.wikipedia.org/wiki/List_of_build_automation_software).

#### What is a Build process?

If you have ever worked with statically compiled languages, you might have encountered a step after writing your code. That of `compilation`. Code when it is compiled gets to a binary code format, whether it's directly machine code or some intermediate code. And then your program would be available for use. 

This was originally what would mean to say : to build - compile the source code of the project and get it to make ready for use! Is it building was synonymous to 'is it compiling?'. Programs in the olden days, would just run on the same machine, either as Console or Graphical interfaces. Over the years different `kinds` of apps, some that run inside a browser(web apps.), others that run on mobile devices etc, programs that run inside appliances, have surfaced. Also, with different kinds of process and practice improvements, the notion of a build process, has become very important in an application's development process and to organizations in general. This includes open source projects. The `state` of the project's build is a crucial aspect.

> Loosely defined, a `build process` is a series of tasks that run to do different things like compilation, running tests, deployment etc.

The process can usually be [automated](https://en.wikipedia.org/wiki/Build_automation). Build tools let you define these steps of a build process, and help you execute them.

Two software principles come into play when you talk about build processes and build automation.

> A project build should require one step.

> Fail quickly

These are best practices that a software team would follow. 

* A build process would be defined and setup using a build tool. This depends on the application in development. For example, for a web app, one might want to do a JSHint, minify JS, optimize resources etc.
* Build types such as `development`, `staging`, `production` might be setup differently and maybe different for the same kind of step. For instance, the deployment step in a build process would probably deploy to different servers.
* A [Continuous Integration](https://en.wikipedia.org/wiki/Continuous_integration) environment is setup so that anyone in the team or organization knows the status of a build.

Things that tend to get automated in the JS world:

* JS hint
* Unit tests
* Integration tests
* Behavior tests
* Performance tests
* Coverage analysis
* Code complexity
* Deployment

In the case of web apps, 

* Code minification
* Image optimizations
* Running your styles through a preprocessor
etc..

#### gulp vs grunt

gulp is from the JavaScript world. The JavaScript community had already seen [grunt](http://gruntjs.com/) as a build tool. And it is used by many. However, even with grunt around, gulp was created. This stems from a philosophical difference of opinions. 

grunt like many other build tools uses `configuration` as a means of defining a series of steps. Build tools like ant, MSBuild use XML configuration to define a build process. grunt uses json.

gulp on the other hand uses `code` to define it's build process. You write code telling what gulp should do.

Some people prefer code. Some people prefer configuration.

At the end of the day, it's important to have a build process, have it automated using a tool of the team's choice.

#### Tasks and Task Runners

`Tasks` are a common find in the vocabulary of build tools. A `task` specifies a step or a series of steps. Tasks are defined and a build tool is coded/configured to run tasks in a certain way!

gulp, rake, grunt.. are essentially `task runners`. They let you define `tasks`. And when you invoke build tool specifying what task to run, it runs the task for you. Also, it's not essential that you have a complete build process. It can be simple tasks that would help you in your everyday work to do things more smoothly, to set up a workflow. The essence of task runners is to help you `automate`.

A simple task could be to run your unit tests. You would go and define such a task. You would say in the task, go find my tests here, and run them using my favorite test runner/framework. This task may be then invoked by itself, or may find itself being a `step` in a complete build process.

#### Getting started with gulp

To get started let's first read [docs](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) from gulp. 

We shall also read some [gulp code] as we try to understand gulp.

gulp like many other build tools is provided as a CLI. 

To run gulp, first we need to install gulp. It's available as a node module, and so we can use npm.

```sh
$ npm install -g gulp
C:\Users\sameeri\AppData\Roaming\npm\gulp -> C:\Users\sameeri\AppData\Roaming\npm\node_modules\gulp\bin\gulp.js
gulp@3.9.0 C:\Users\sameeri\AppData\Roaming\npm\node_modules\gulp
├── pretty-hrtime@1.0.0
├── interpret@0.6.4
├── deprecated@0.0.1
├── archy@1.0.0
├── minimist@1.1.1
├── tildify@1.1.0 (os-homedir@1.0.0)
├── v8flags@2.0.9 (user-home@1.1.1)
├── chalk@1.1.0 (escape-string-regexp@1.0.3, supports-color@2.0.0, ansi-styles@2.1.0, strip-ansi@3.0.0, has-ansi@2.0.0)
├── semver@4.3.6
├── orchestrator@0.3.7 (stream-consume@0.1.0, sequencify@0.0.7, end-of-stream@0.1.5)
├── liftoff@2.1.0 (rechoir@0.6.1, extend@2.0.1, flagged-respawn@0.3.1, resolve@1.1.6, findup-sync@0.2.1)
├── gulp-util@3.0.6 (array-differ@1.0.0, array-uniq@1.0.2, lodash._reevaluate@3.0.0, lodash._reinterpolate@3.0.0, lodash._reescape@3.0.0, beeper@1.1.0, object-assign@3.0.0, replace-ext@0.0.1, vinyl@0.5.0, lodash.template@3.6.2, through2@2.0.0, multipipe@0.1.2, dateformat@1.0.11)
└── vinyl-fs@0.3.13 (graceful-fs@3.0.8, strip-bom@1.0.0, defaults@1.0.2, vinyl@0.4.6, mkdirp@0.5.1, through2@0.6.5, glob-stream@3.1.18, glob-watcher@0.0.6)
```
Awesome! Now, try to run gulp. It's as easy as saying `gulp`.

```sh
$ gulp
[18:32:05] No gulpfile found
```

gulp spits an error. It tries to find a special file called `gulpfile` in your working directory. 
If you have ever worked with `rake` then rake expects to find a `rakefile.rb`. Same with gulp.
Sadly, i do not have such a file in my current directory. 
Let's go ahead and create a gulpfile and run gulp again.

```sh
$ gulp
[18:38:01] Using gulpfile c:\sameeri\Code-gulp\gulpfile.js
[18:38:01] Task 'default' is not in your gulpfile
[18:38:01] Please check the documentation for proper gulpfile formatting
``` 

This time we have another issue. gulp could find gulpfile but couldnot find a task called `default` in the gulpfile. We will fix this in just a second.

#### gulp task creation

To understand how to create a task, we will first try to understand gulp's API.

gulp has two parts. A module that you can require in your code and work with gulp tasks, and a CLI that knows how to execute your gulp based tasks.

* https://github.com/gulpjs/gulp/blob/master/index.js - Node module that you can require and work off. `gulp API`.
* https://github.com/gulpjs/gulp/blob/master/bin/gulp.js - CLI that helps run gulp tasks.

So, we need to require gulp in our gulpfile. 

```js
var gulp = require('gulp');
console.log('gulp:', gulp);
```

If we log the gulp we find it to be a simple object and there are no functions that we can see.

```sh
$ gulp
gulp: { domain: null,
  _events: {},
  _maxListeners: undefined,
  doneCallback: undefined,
  seq: [],
  tasks: {},
  isRunning: false }
```

Looking at gulp's code, we find that gulp is an instance object returned from the Constructor function `Gulp`.

```js
function Gulp() {
  Orchestrator.call(this);
}
util.inherits(Gulp, Orchestrator);

\\somewhere at the bottom of the file
var inst = new Gulp();
module.exports = inst;
```

Okay! Let's try to see the `prototype` of this constructor function and what methods it has to offer.

```js
console.log('gulp - constructor', gulp.constructor);
console.log('gulp - constructor prototype', gulp.constructor.prototype);
```

```sh
gulp - constructor function Gulp() {
  Orchestrator.call(this);
}
gulp - constructor prototype { task: [Function],
  run: [Function],
  src: [Function: src],
  dest: [Function: dest],
  watch: [Function],
  Gulp: { [Function: Gulp] super_: { [Function] super_: [Object] } },
  env: [Getter/Setter] }
```

#### gulp API

As we have seen, gulp has a pretty simple API.

|API Method|
|----------|
|task|
|run|
|src|
|dest|
|watch|

That is all. 

#### gulp as a wrapper over Orchestrator

From the constructor function, we have observed that gulp is inheriting from [Orchestrator](https://www.npmjs.com/package/orchestrator).
Infact, gulp is a wrapper over Orchestrator. It exposes Orchestrator's methods `add` and `start`.
add helps in task creation, and start runs the tasks. We can create a map of Orchestrator & gulp.

|Orchestrator|gulp|use|
|------------|----|---|
|add|task|task creation|
|start|run|task execution|

Awesome! Let's go write our first task.

#### gulp task creation

To define/create a task in gulp is very easy. Use the `task` api.

```js
gulp.task('default', function doSomething(){
  console.log("This is default. I am important for gulp tried to find me if you don't specify a task!");
});
```

Task api let's you define a task by giving it a name and specifying a callback function.
The function tells gulp what to do when it executes that task.

Now when we run gulp it finds a "default task" and it executes it.

```sh
$ gulp
[19:13:05] Using gulpfile c:\sameeri\Code-gulp\gulpfile.js
[19:13:05] Starting 'default'...
This is default. I am important for gulp tried to find me if you don't specify a task!
[19:13:05] Finished 'default' after 185 μs
```

#### Running tasks

Add another task.

```js
gulp.task('Awesome', function (){
  console.log('Taking gulp awesomeness in steps!');
});
```
How can we run this? 

It's very easy. We can specify one or more tasks as arguments for gulp.

`gulp <task1> [...]`.

```sh
$ gulp Awesome
[19:14:23] Using gulpfile c:\sameeri\Code-gulp\gulpfile.js
[19:14:23] Starting 'Awesome'...
Taking gulp awesomeness in steps!
[19:14:23] Finished 'Awesome' after 195 μs

sameeri@SMARRYBOYINA /c/sameeri/Code-gulp (start)
$ gulp Awesome default
[19:14:35] Using gulpfile c:\sameeri\Code-gulp\gulpfile.js
[19:14:35] Starting 'Awesome'...
Taking gulp awesomeness in steps!
[19:14:35] Finished 'Awesome' after 177 μs
[19:14:35] Starting 'default'...
This is default. I am important for gulp tried to find me if you don't specify a task!
[19:14:35] Finished 'default' after 102 μs
```
#### gulp CLI switches

|switch|behavior|
|------|--------|
|--version, -v| Display version info|
|--tasks, -T|Displays available tasks|

```sh
$ gulp --version
[19:16:32] CLI version 3.9.0
[19:16:32] Local version 3.9.0

sameeri@SMARRYBOYINA /c/sameeri/Code-gulp (start)
$ gulp -T
[19:16:38] Using gulpfile c:\sameeri\Code-gulp\gulpfile.js
[19:16:38] Tasks for c:\sameeri\Code-gulp\gulpfile.js
[19:16:38] ├── default
[19:16:38] └── Awesome
```

#### src and dest


#### Streams, Vinylfs 