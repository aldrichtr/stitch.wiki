---
title: Software development phases
---

In a typical project, there are certain automated tasks that are relatively
standard. For example, configuring the environment (checking for required
dependencies, files, folders, etc.), running tests, creating a module file from
individual source files ("building" the module), etc.

In `stitch` these types of tasks are called ***phases***.  A phase can be
thought of as a "milestone process" and is typically made up of one or more
smaller, more atomic tasks.

You might be thinking, *"yeah, InvokeBuild already does that... a task can have a
list of jobs"* ... and you would be correct!  What is different about phases, is
that they are meant to be uniform regardless of project.  Meaning, every project
has a `Build` phase... what tasks and jobs are performed to make up a "build"
can vary, but the concept is the same.

>(Actually, the keyword `phase` is just an alias to `Add-BuildTask` just like
`task` is.)

When using `stitch`, you can have multiple [[Profiles]] in the same project, and
although the profiles each do something different, they still would have the
standard phases.

For example, you may have module source and a *github pages* site for the module
in the same project.  When you run Invoke-Build, you specify the Profile and the
Phase you want to run. So

```powershell
Invoke-Build Build -BuildProfile 'default'
```
Would Build the module file (.psm1) , the manifest (.psd1), etc. to create a
module that is ready for publishing.

however

```powershell
Invoke-Build Build -BuildProfile 'site'
```

Would generate the site pages from the markdown documents (if you were using a
static site generator like hugo, jekyll, etc.)

## Default phases

`stitch` defines the following phases.  You don't have to use all (or any) of
them, and you can add your own if you need to.

- **Clean** :: Reset the environment and remove any generated files, directories, or settings

- **Validate** :: configure the project is correct and all necessary information is available

- **Initialize** :: initialize build state, e.g. set properties or create directories.

- **Compile** :: In projects with compiled language source, run the compiler to produce an executable

- **Build** :: Build the source code (create/assemble a module, manifest and supporting files from source)

- **Test** :: Run unit tests against the source module

- **Verify** :: Run any checks on results of integration tests to ensure quality criteria are met

- **Package** :: Create a distributable package from the project

- **Deploy** :: Copy the final package to the remote repository

- **Install** :: Install the modules from the system local PSRepo

- **Uninstall** :: Remove and uninstall the module from the system


## Adding jobs to phases

There are several places where you can configure phases.  The first (and
preferred) method is in the [[RunBook]].  You can use `jobs`, `after` and
`before` keywords to add tasks and organize your build See [[RunBook/Keywords]]

The second is with phase configuration files.  These are simple YAML files in
the `profile/phases` directory.
