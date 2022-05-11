# Admin

Many admin commands need to happen as the `apps` user. To change to the `apps` user, from within the `Workspace` tool, run the command

```
sudo su - apps
```

All tools are located in the `/apps` directory.

# Code

Each tool follows (generally) the directory structure:

```
src/Makefile
middleware/invoke
bin
data
```

## `Makefile`

The general (empty) `Makefile` is of the form:
```bash
all:

install:

clean:

distclean: clean

.PHONY: all install clean distclean
```

Typically there will be some files in the `src` directory that get moved over to the `bin` directory.  Supposing we have a bash script called `runme` in the `src` directory, our `Makefile` might look like:

```bash
all: runme

install: runme
    install --mode 0755 -D runme ../bin/runme

clean:

distclean: clean

.PHONY: all install clean distclean
```

The `install` command in this example copies the file to the bin directory and sets the file to `rwxr-xr-x`, i.e. executible for all users.  

## `invoke`

The `invoke` script is the most important script in the tool (besides the tool itself, of course!).  This script tells the Hub what environments need to be loaded and any other scripts that need to be run for the tool to work.  It is likely the `invoke` script will run the script/app in the `bin` directory.

The head of the `invoke` script always looks like the following (in this example, the shortname for the app is `steve`):
```bash
#!/bin/sh

/usr/bin/invoke_app "$@" -t steve \
...
```

The bashism `"$@"` is just a way to pass all arguments of `invoke` to `invoke_app`. The argument `-t` specifies the tool name (**Important**: This MUST match the shortname of the tool on the Hub!!).  The `invoke_app` script has the following arguments:
```bash
#
# Options (detailed description follows):
#
#     -A tool arguments
#     -c execute command in background
#     -C command to execute for starting the tool
#     -d working directory
#     -e environment variable (${VERSION} substituted with $TOOL_VERSION)
#     -f No FULLSCREEN
#     -S No submit
#     -n nanowhim version
#     -p add to path          (${VERSION} substituted with $TOOL_VERSION)
#     -r rappture version
#     -t tool name
#     -T tool root directory
#     -u use envionment packages
#     -w specify alternate window manager
#
#
# Deprecated Options:
#
#     -a <aboutFile>
#     -l <runXml> [,<runXml>,...]
#     -q <pbsQueue>
#     -s
#
#
# Detailed description of the options:
#
#  -A  Pass the provided enquoted arguments onto the tool. Example usage:
#      -A "-q blah1 -w blah2"
#      The options -q and -w are not parsed by invoke, but are passed on to
#      the tool.
#
#  -c  Commands to run in the background before the tool launches.
#      Example usage: -c "echo hi" -c "filexfer"
#
#  -C  Command to execute for starting tool. Tool's command line arguments
#      can be included in this option, or can be placed in the -A option.
#      Example usage: -C /apps/rappture/bin/simsim
#      Example usage: -C "/apps/rappture/bin/simsim -tool driver.xml -values random"
#      Example usage: -C /apps/rappture/bin/simsim -A "-tool driver.xml -values random"
#
#  -d  Change to this working directory. By default change to session directory.
#
#  -e  Set an environment variable. Example usage:
#      -e LD_LIBRARY_PATH=@tool/../${VERSION}/lib:${LD_LIBRARY_PATH}
#      Within the value part of this option's argument, the text ${VERSION}
#      is automatically substituted with the value of the variable
#      ${TOOL_VERSION}. Similarly, the text @tool is substituted with
#      the value of ${TOOLDIR}. By setting the environment variable,
#      you are overwritting its previous value.
#
#  -f  No full screen - disable FULLSCREEN environment variable,
#      used by Rappture, to expand the window to the full available size of
#      the screen.
#
#  -n  Sets ${nanowhim_version} which dictates which version of nanowhim is used.
#      If left blank the version will default to current
#
#  -p  Prepend to the PATH environment variable. Example usage:
#      -p @tool/../${VERSION}/bin. Within the value part of this option's
#      argument, the text ${VERSION} is automatically substituted with the
#      value of the variable ${TOOL_VERSION}. Similarly, the text @tool is
#      substituted with the value of ${TOOLDIR}. By setting this option
#      the PATH environment variable is adjusted, but not overwritten.
#
#  -r  Sets ${rappture_version} which dictates which version of rappture is used.
#      If left blank the version will default to the special keyword 'system',
#      which represents whichever version is pointed to by the default rappture
#      environment in 'use'. A 'use -e -r rappture' will be performed to figure
#      out where rappture is installed.
#      If set to the special keyword 'none', searching for rappture executables
#      (rappture, simsim, about) will be skipped and use of these executables
#      will be disabled.
#      This flag works well on hubs where multiple versions of rappture are
#      installed. Users can specify their own version of Rappture to use by
#      updating the PATH environment variable to include the directory where
#      the 'rappture' executable is installed.
#      Example usages:
#      -r dev                              # find rappture in this subdirectory
#      -r tag_1.3.5-4755-1811              # find rappture in this subdirectory
#      -e PATH=${PATH}:/opt/rappture/bin   # adjust path for custom rappture
#      -r none                             # disable searching for rappture
#
#  -S  Disable submit client and run job locally. This flag takes no arguments
#      and is used for debugging. It disables the use of submit client from
#      the -C command that will be executed. The default behavior, when the
#      flag is not given, is to run the command through the submit client
#      unless the command is "rappture", "simsim", "getrappturexml", or
#      "nanowhim", none of which are run through the submit client. Setting
#      the flag on the command line will add your command to the list of
#      commands that do no run with the submit client.
#
#  -t  Sets ${toolname} which is used while setting up tool paths for TOOLDIR
#      and TOOLXML. ${toolname} is the short name (or project name) of the
#      tool. It is the same as the name used in the source code repository.
#      With respect to the tool contribution process, it is the "toolname"
#      in the path /apps/toolname/version/rappture/tool.xml. Setting this
#      option will change the paths searched while trying to locate tool.xml
#      and the bin directory.
#
#  -T  Tool root directory. This is the directory holding a checked out version
#      of the code from the source code repository. It typically has the src,
#      bin, middleware, rappture, docs, data, and examples directories
#      underneath it. With respect to the tool contribution process, it is the
#      "/apps/toolname/version" in the path
#      /apps/toolname/version/rappture/tool.xml. Setting this option will
#      change the paths searched while trying to locate tool.xml and the bin
#      directory. Typically when testing this option is used to specify
#      where the tool directory is. In this case, its the present working
#      directory:  -T $PWD
#
#  -u  Set use scripts to invoke before running the tool. Example usage:
#      -u octave-3.2.4 -u petsc-3.1-real-gnu
#      These would setup octave-3.2.4 and petsc-3.1 in the environment that
#      your tool would launch in.
#
#  -w  Set the window manager. The default value is to use the ratpoison window
#      manager if it exists. If ratpoison is not installed on the system, look
#      for the icewm captive window manager setup. Use this flag to choose an
#      alternative window manager.  If your application does not require a window
#      manager specify headless.  The possible options are headless, ratpoison,
#      captive, and icewm. If multiple options are specified the first one listed
#      is selected.
```

The most used arguments are:
 * `-u`: _run specific environment scripts located in `/apps/share64/debian7/environ.d`_, 
 * `-c`: _run commands in the background before tool launch_, and
 * `-C`: _command to run the tool_.

**Background image**

The background image/logo that gets displayed in the Tools dashboard can be set within the `invoke_app` argument.  By default, if the tool is NOT a weber application, it will display a screenshot of the virtual machine.  If it is a weber application, however, the app will not display in the virtual machine, and so it is best to set a logo for the app.  The following command to `invoke_app` will achieve this:
```bash
/usr/bin/invoke_app "$@" -t steve \
...
-c "xview -fullscreen -onroot @tool/data/steve_logo.png" \
...
```
Basically, use the unix command `xview` to change the desktop background/root window.

### NetLogo tools

(Using `iontw` as the example)

#### Files

```bash
bin
data
|- IONTW.png
examples
|- all.txt
|- degrees.txt
|- distribution.txt
|- parameters.txt
|- sample-network-detailed.txt
|- sample-network.txt
middleware
|- invoke
src
|- Makefile
|- IONTW.nlogo
```

#### `Makefile`

```bash
all: IONTW.nlogo

install: IONTW.nlogo ../data/IONTW.png
    install --mode 0644 -D IONTW.nlogo ../bin
    install --mode 0644 -D IONTW.nlogo /apps/share64/debian7/netlogo/5.1.0/models/QUBESHub
    install --mode 0644 -D ../data/IONTW.png /apps/share64/debian7/netlogo/5.1.0/models/QUBESHub

clean:

distclean: clean
    rm -f ../bin/IONTW.nlogo
    rm -f /apps/share64/debian7/netlogo/5.1.0/models/QUBESHub/IONTW.nlogo
    rm -f /apps/share64/debian7/netlogo/5.1.0/models/QUBESHub/IONTW.png
```

For NetLogo, the additional installation of the app and icon to the models directory is to make it available to users when they launch NetLogo independently from the tool.  If users explore the Models Library in NetLogo, they will see a QUBESHub directory which will contain all NetLogo programs on QUBES.

#### `invoke`

```bash
#!/bin/sh

/usr/bin/invoke_app "$@" -t iontw \
    -w captive \
    -u netlogo-5.1.0 \
    -u iontw-1.1 \
    -C netlogo.sh \
    -c filexfer \
    -A "--open ${HOME}/netlogo/iontw/IONTW.nlogo"
```

It's informative to see the `iontw-1.1` environment script, which we display here:
```bash
conflict IONTW_CHOICE

desc "IONTW 1.1"

help "https://qubeshub.org/iontw"
version=1.1
location=/apps/iontw/current
prepend PATH ${location}
mkdir -p ${HOME}/netlogo/iontw
ln -s -f ${location}/bin/IONTW.nlogo ${HOME}/netlogo/iontw/IONTW.nlogo
mkdir -p ${HOME}/netlogo/iontw/examples
find ${location}/examples -iname '*.txt' -exec ln -s -f '{}' ${HOME}/netlogo/iontw/examples \;
tags DEVEL
```

This environment script makes sure that the correct folders exist in the user's home directory, in particular soft links to both the program as well as some example files.

### Installing R Packages

`./r-install-pkg.sh -a install_cran -R 3.2.5 ...`

### Shiny apps

### Java programs

### Swirl courses
