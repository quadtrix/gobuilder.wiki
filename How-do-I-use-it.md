## Help
```
Gobuilder v2.1.0
Usage: ./gobuild -c app_config.cfg [-e GOOS:GOARCH] [-V package@version ] [-lqvw]
       ./gobuild -h
       ./gobuild -s
  -c app_config.cfg   The configuration file to use for this build. Gobuild will look for
                      this file in the following locations, in order:
                        <current_directory>
                        <current_directory>/cfg
                        <home_directory>/.config/gobuilder
                        <gobuilder_directory>/cfg
                        /etc/gobuilder
  -e GOOS:GOARCH      Provide an extra OS/architecture to build for
  -h                  Show this help text
  -l                  Only build for Linux (amd64 architecture)
  -q                  Quick build mode. This skips updating dependencies and will not build them
  -s                  Show supported OS/architecture combinations. Not all combinations
                      will result in a successful build
  -v                  Verbose mode. Shows more output
  -V package@version  Use special version (or branch) for this dependency. Multiple -V parameters are allowed
  -w                  Only build for Windows (amd64 architecture)
```

## Configuration file
The configuration file for Gobuilder contains a number of crucial parameters. In the `cfg` directory your will find an example file.
These are the fields in the configuration file:
```
# The name of your project
PROJECT_NAME="My project"
# The name of the application you're building with this configuration
APPLICATION_NAME="Hello World"
# The directory where the main.go file can be found
MAIN_PACKAGE_DIR="/go/src/github.com/my_account/helloworld"
# The package name that contains main.go
MAIN_PACKAGE="github.com/my_account/helloworld"
# Where you want your binaries to go. Gobuilder will create <os>/<architecture> subdirectories
# under this directory for each build
BIN_DIR="github.com/my_account/helloworld/bin"
```
Gobuilder will look for this configuration file in the following locations, in order:
- The current directory
- The `cfg` directory under the current directory
- The `.config/gobuilder` directory in your home directory
- The `cfg` directory in the Gobuilder directory
- The `/etc/gobuilder` directory

There is also a `defaults.cfg` file in the `cfg` directory. This contains default values for the script. You can alter the defaults, if you so desire, except for the `FAILED_BUILDS` parameter.

## Examples
Show the help
```
gobuild -h
```
Show supported OS/architecture combinations for your version of Go
```
gobuild -s
```
Do a default build of your application for linux:amd64 and windows:amd64
```
gobuild -c application.cfg
```
Use version v1.5.0 of the fsnotify package instead of the default 1.6.0
```
gobuild -c application.cfg -V github.com/fsnotify/fsnotify@v1.5.0
```
Build your application for Android on ARM64 as an addition to the default builds
```
gobuild -c application.cfg -e android:arm64
```
Perform a quick build (without dependencies) for Linux only
```
gobuild -c application -ql
```