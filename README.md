# tLogger

`tLogger` is a lightweight object-oriented logging package for **Tcl 9+**, built on TclOO.

It provides:

- Named logger instances
- Log level filtering
- Console logging
- File logging
- Multiple appenders per logger
- Extensible custom appenders
- Logger instance registry

## Requirements

- Tcl 9.0 or newer

`tLogger` is designed for Tcl 9+ and is not compatible with Tcl 8.6.

## Package structure

```text
tLogger/
├── pkgIndex.tcl
├── tAppenderBase.tcl
├── tStandardAppenders.tcl
└── tLoggerClass.tcl
```

## Installation

Place the `tLogger` directory somewhere included in Tcl's `auto_path`.

For example:

```tcl
lappend auto_path /path/to/packages
```

Then load the package:

```tcl
package require tLogger
```

tLogger can be obtained from the Public Tcl Package Repository: https://tclrepo.daidze.org/

If installed through a Tcl package manager or into system package directory, no manual modification of `auto_path` should be necessary.

## Basic usage

Create or retrieve a named logger:

```tcl
package require tLogger

set log [tLogger getLogger "MyApp"]
```

Write messages:

```tcl
$log log debug "Debug message"
$log log info "Application started"
$log log warn "Something may be wrong"
$log log error "An operation failed"
$log log critical "Critical failure"
```

Example output:

```text
[2026-10-01T10:30:15] [MyApp] [global] [INFO] Application started
[2026-10-01T10:30:16] [MyApp] [global] [WARN] Something may be wrong
[2026-10-01T10:30:17] [MyApp] [global] [ERROR] An operation failed
```

## Log levels

`tLogger` supports the following levels:

| Level | Priority |
|---|---:|
| `debug` | 0 |
| `info` | 1 |
| `warn` | 2 |
| `error` | 3 |
| `critical` | 4 |

The default log level is:

```text
info
```

This means `debug` messages are ignored by default.

To enable debug logging:

```tcl
$log setLogLevel debug
```

To only display warnings and more severe messages:

```tcl
$log setLogLevel warn
```

For example:

```tcl
$log setLogLevel error

$log log debug "Not displayed"
$log log info "Not displayed"
$log log warn "Not displayed"
$log log error "Displayed"
$log log critical "Displayed"
```

Log level names are case-insensitive.

## Named loggers

`tLogger` maintains a registry of logger instances.

Calling:

```tcl
set log1 [tLogger getLogger "MyApp"]
set log2 [tLogger getLogger "MyApp"]
```

returns the same logger object for both calls.

Different names create different logger instances:

```tcl
set netLog [tLogger getLogger "network"]
set dbLog  [tLogger getLogger "database"]

$netLog log info "Connecting to server"
$dbLog log info "Executing query"
```

Example:

```text
[2026-10-01T10:35:01] [network] [global] [INFO] Connecting to server
[2026-10-01T10:35:02] [database] [global] [INFO] Executing query
```

If no logger name is supplied:

```tcl
set log [tLogger getLogger]
```

the logger name defaults to:

```text
Global
```

## Console logging

Every logger automatically receives a `ConsoleAppender`.

Therefore this is sufficient:

```tcl
set log [tLogger getLogger "MyApp"]

$log log info "Hello"
```

The message is written to `stdout`.

Example:

```text
[2026-10-01T10:40:00] [MyApp] [global] [INFO] Hello
```

## File logging

A `FileAppender` can be attached to any logger:

```tcl
set log [tLogger getLogger "MyApp"]

set fileAppender [FileAppender new "application.log"]

$log addAppender $fileAppender
```

Messages will now be written to both the console and the file:

```tcl
$log log info "Application started"
$log log error "Something failed"
```

The file is opened in append mode and configured for UTF-8 output.

Example using an absolute path:

```tcl
set fileAppender [FileAppender new "/var/log/myapp.log"]
$log addAppender $fileAppender
```

On Windows:

```tcl
set fileAppender [FileAppender new "D:/logs/myapp.log"]
$log addAppender $fileAppender
```

## Multiple appenders

A logger can have more than one appender:

```tcl
set log [tLogger getLogger "MyApp"]

set appFile [FileAppender new "application.log"]
set errorFile [FileAppender new "all-events.log"]

$log addAppender $appFile
$log addAppender $errorFile

$log log info "Written to every configured appender"
```

Each log event is broadcast to all registered appenders.

## Custom appenders

Custom appenders can be created by inheriting from `tAppender`.

Example:

```tcl
oo::class create MyAppender {
    superclass tAppender

    method append {timestamp loggerName context level message} {
        puts "CUSTOM: $loggerName - $level - $message"
    }
}
```

Attach it to a logger:

```tcl
set log [tLogger getLogger "MyApp"]

set customAppender [MyAppender new]

$log addAppender $customAppender

$log log info "Using a custom appender"
```

The appender must inherit from:

```tcl
tAppender
```

Otherwise `addAppender` raises an error.

## Appender interface

Every appender must implement:

```tcl
method append {timestamp loggerName context level message}
```

Arguments:

| Argument | Description |
|---|---|
| `timestamp` | Timestamp generated by the logger |
| `loggerName` | Name of the logger |
| `context` | Calling method or command when detectable |
| `level` | Log level |
| `message` | Log message |

## Caller context

`tLogger` attempts to identify the TclOO method or Tcl command that generated the log message.

For example:

```tcl
oo::class create TestClass {
    method execute {} {
        set log [tLogger getLogger "Test"]
        $log log info "Executing operation"
    }
}
```

The output may include the calling method as the context:

```text
[2026-10-01T10:45:00] [Test] [execute] [INFO] Executing operation
```

When no caller context can be determined, the value defaults to:

```text
global
```

## Example application

```tcl
package require tLogger 1.0.0

set log [tLogger getLogger "Example"]

$log setLogLevel debug

set fileAppender [FileAppender new "example.log"]
$log addAppender $fileAppender

$log log debug "Initializing application"
$log log info "Application started"

if {[catch {
    error "Example failure"
} err]} {
    $log log error $err
}

$log log info "Application finished"
```

## Package loading

The package index loads the required source files:

```tcl
package ifneeded tLogger 1.0.0 [subst {
    source [file join $dir tAppenderBase.tcl]
    source [file join $dir tStandardAppenders.tcl]
    source [file join $dir tLoggerClass.tcl]
}]
```

Applications only need:

```tcl
package require tLogger
```

They should not source the individual package files directly.

## License

MIT License

## Version

Current version:

```text
1.0.0
```