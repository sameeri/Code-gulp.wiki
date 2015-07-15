#### What is gulp?

[gulp](http://gulpjs.com/) is a build tool. Just like [rake](https://github.com/ruby/rake) is for the ruby community, [MSBuild](https://github.com/Microsoft/msbuild) is for .NET world. If you have heard of make, [ant](http://ant.apache.org/), then you can imagine gulp in the same line of [build automation tools](https://en.wikipedia.org/wiki/List_of_build_automation_software).

#### What is a Build process?

If you have ever worked with statically compiled languages, you might have encountered a step after writing your code. That of `compilation`. Code when it is compiled gets to a binary code format, whether it's directly machine code or some intermediate code. And then your program would be available for use. This was originally what would mean to say : to build - to make ready for use! The initial programs would just run on the same machine, either as Console or Graphical interfaces. Over the years with different kinds of process and practice improvements, and different `kinds` of apps, some that run inside a browser(web apps.), apps that run on mobile devices etc, the build process, has become very important in an application's development process. 

> Build process is a series of tasks that might include things like compilation, running tests, deployment etc.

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

#### gulp vs grunt

gulp is from the JavaScript world. The JavaScript community had already seen [grunt](http://gruntjs.com/) as a build tool. There's a philosophical difference between gulp and grunt. grunt like many other build tools uses `configuration` as a means of defining a series of steps. Build tools like ant, MSBuild use XML configuration to define a build process. grunt uses json.

gulp on the other hand uses `code` to define it's build process. You write code telling what gulp should do.

#### Tasks and Task Runners

`Tasks` are a common find in the vocabulary of build tools. A `task` specifies a step or a series of steps. Tasks are defined and a build tools is coded/configured to run tasks in a certain way!
gulp, rake, grunt.. are essentially `task runners`. They let you define `tasks`. And when you invoke build tool specifying what task to run, it runs the task for you. Also, it's not essential that you have a complete build process. It can be simple tasks that would help you in your everyday work to do things more smoothly, to set up a workflow. The essence of task runners is to help you `automate`.

A simple task could be to run your unit tests. You would go and define such a task. You would say in the task, go find my tests here, and run them using my favorite test runner/framework. This task may be then invoked by itself, or may find itself being a `step` in a complete build process.

