# dinit(8) - supervise processes and manage services

Version 0.16.0pre, June 2022

# Synopsis
`dinit [OPTION]... [service-name]...`


<a name="description"></a>

# Description


**Dinit** is a process supervisor and service manager which can also
function as a system **init** process.
It has a small but functional feature set, offering service dependency handling, parallel startup,
automatic rate-limited restart of failing processes, and service control functions.

Dinit can be run as a system instance (when run as the root user or when
specified via command line parameter) or as a user instance.
This affects the default paths used to locate certain files.

When run as PID 1, the first process, Dinit by default acts as a system manager and
shuts down or reboots the system on request (including on receipt of certain signals).
This is currently fully supported only on Linux.
See **RUNNING AS SYSTEM MANAGER / PRIMARY INIT**.

Dinit reads service descriptions from files located in a service
description directory, normally one of _/etc/dinit.d_,
_/usr/local/lib/dinit.d_ or _/lib/dinit.d_ for the system instance
or just _$HOME/.config/dinit.d_ when run as a user process.
See **SERVICE DESCRIPTION FILES** for details of the service description format.


<a name="options"></a>

# Options


* **-d** _dir_, **--services-dir** _dir_  
  Specifies _dir_ as the directory containing service definition files.
  This can be specified multiple times for multiple service directories.
  The default directories are not searched for services when this option is provided.

If not specified, the default is _$HOME/.config/dinit.d_ or, for the
system service manager, each of _/etc/dinit.d_, _/usr/local/lib/dinit.d_,
and _/lib/dinit.d_ (searched in that order).

* **-e** _file_, **--env-file** _file_  
  Read initial environment from _file_.
  For the system init process, the default is _/etc/dinit/environment_; see **FILES**.
* **-p** _path_, **--socket-path** _path_  
  Specifies _path_ as the path to the control socket used to listen for
  commands from the **dinitctl** program.
  The default for the system service manager is usually _/dev/dinitctl_ (but can be configured at build time).
  For a user service manager the default is either _$XDG\_RUNTIME\_DIR/dinitctl_
  or _$HOME/.dinitctl_, depending on whether _$XDG\_RUNTIME\_DIR_ is set.
* **-F** _fd_, **--ready-fd** _fd_  
  Specifies _fd_ as the file descriptor number to report readiness to.
  Readiness means that the control socket is open and the service manager is
  ready to accept commands (e.g. via **dinitctl**). It does not mean that
  services are finished starting yet. The path to the currently open control
  socket is written on the file descriptor.
* **-l** _path_, **--log-file** _path_  
  Species _path_ as the path to the log file, to which Dinit will log status
  and error messages.
  Note that when running as the system service manager, Dinit
  does not begin logging until the log service has started.
  Using this option inhibits logging via the syslog facility, however, all logging messages are
  duplicated as usual to the console (so long as no service owns the console).
* **-s**, **--system**  
  Run as the system service manager.
  This is the default if invoked as the root user.
  This option affects the default service definition directory and control socket path.
* **-m**, **--system-mgr**  
  Run as the system manager (perform operations directly related to machine startup
  and shutdown).
  This is the default when running as process ID 1.
  The main user-visible effect of this option is to invoke the **shutdown** program when a shutdown is
  requested (and after all services have stopped), and to provide some basic support
  for system recovery in case the **boot** service (or other specified service)
  cannot be started.
* **-u**, **--user**  
  Run as a user service manager.
  This is the opposite of **--system**, and is the default if not invoked as the root user.
* **-o**, **--container**  
  Run in "container mode", i.e. do not perform system management functions (such
  as shutdown/reboot).
  The **dinit** daemon will simply exit rather than executing the **shutdown** program.
* **-q**, **--quiet**  
  Run with no output to the terminal/console.
  This disables service status messages and sets the log level for the console log to **NONE**.
* **-b** _path_, **--cgroup-path** _path_  
  Specify the path to resolve relative cgroup paths against.
  If service description settings contain relative cgroup paths, they will be resolved relative to
  this path.
  This option is only available if **dinit** is built with cgroups support.
* **--help**  
  Display brief help text and then exit.
* **--version**  
  Display version number and then exit.
* [**-t**] _service-name_, [**--service**] _service-name_  
  Specifies the name of a service that should be started (along with its
  dependencies).
  If none are specified, defaults to _boot_ (which requires that a suitable service description
  for the _boot_ service exists). Multiple services can be specified in which case they will each
  be started.

**Note:** on Linux, if **dinit** is running as PID 1 and with UID 0, it may ignore "naked"
service names (without preceding **--service**/**-t**) provided on the command line.
See the **COMMAND LINE FROM KERNEL** section.


<a name="service-description-files"></a>

# Service Description Files


Service description files specify the parameters of each service.
They are named for the service they describe, and are found in _/etc/dinit.d_
for a system instance or _$HOME/.config/dinit.d_ for a user instance.

Service description files are read by Dinit on an "as needed" basis.
Once a service description has been read the configuration can be altered or reloaded via the
**dinitctl**(8) program (with some limitations).

See **dinit-service**(5) for details of the format and available parameters.


<a name="special-service-names"></a>

# Special Service Names


There are two service names that are "special" to Dinit.

The _boot_ service is the service that Dinit starts by default, if no
other service names are provided when it is started.

The _recovery_ service is a service that Dinit will offer to start if
boot appears to fail (that is, if all services stop without a shutdown command
having been issued), when Dinit is running as system manager.


<a name="operation"></a>

# Operation


On starting, Dinit starts the initial service(s) as specified on the command line.
Starting a service also causes the dependencies of that service to start, and any service
processes will not be launched until the dependencies are satisfied.
Similarly, stopping a service first stops any dependent services.

During execution, Dinit accepts commands via a control socket which is created
by Dinit when it starts.
This can be used to order that a service be started or stopped, to determine service status, or to
make certain configuration changes.
See **dinitctl**(8) for details.
Dinit attempts to check for the existence of an already-active socket first, and will refuse to
start if one exists.
Unfortunately, this check cannot be done atomically, and should not be relied upon generally as a
means to avoid starting two instances of dinit.

Process-based services are monitored and, if the process terminates, the service may be stopped or
the process may be re-started, according to the configuration in the service description.

Once all services stop, the **dinit** daemon will itself terminate (or, if
running as system manager, will perform the appropriate type of system shutdown).


<a name="character-set-handling"></a>

### CHARACTER SET HANDLING


Dinit does no character set translation.
Dinit's own output is in the execution character set as determined at compilation, as is the interpretation of input.
Service names (and other user-defined inputs) are interpreted as byte sequences and are output as they were read.
In general, modern systems use the UTF-8 character set universally and no problems will arise;
however, systems configured to use other character sets may see odd behaviour if the input
character set does not match the output character set, or if either input or output character sets
are not a superset of the execution character set.


<a name="running-as-system-manager-primary-init"></a>

### RUNNING AS SYSTEM MANAGER / PRIMARY INIT


Running as the system manager (primary **init**) is currently supported only on
Linux.
When run as process ID 1, the **dinit** daemon by default assumes responsibility for
system shutdown and restart (partially relying on external utilities which are
part of the Dinit distribution).

When not running as a system manager, **dinit** assumes responsibility only for
service management.
System shutdown or restart need to be handled by the primary **init**, which should start
**dinit** on normal startup, and terminate **dinit** before shutdown, by signalling it and
waiting for it to terminate after stopping services (possibly by invoking **dinitctl shutdown**).


<a name="command-line-from-kernel"></a>

# Command Line from Kernel


When running as PID 1, **dinit** may process the command line differently, to compensate for kernel behaviour.

On Linux, kernel command line options that are not recognised by the kernel will be passed on to **dinit**.
However, bugs in some kernel versions may cause some options that are recognised to also be passed to **dinit**.
Also, boot managers may insert command-line options such as "**auto**" (which indicates an "unattended" boot).
Therefore, **dinit** ignores all "word like" options other than "**single**", which it treats as
the name of the service to start (thus allowing "single user mode", assuming that a suitable service description exists).
Options beginning with "**--**" will not be recognised by the kernel and will be passed to (and processed by) **dinit**;
for example **--quiet** can be used to suppress console output. Options containing "=" that are unrecognised by the
kernel (or some that are, due to bugs) are passed to init via the environment rather than via the command line.

There are several ways to work around this.
Service names following the **--container** (**-o**) or **--system-mgr** (**-m**) options are not ignored.
Also, the **--service** (**-t**) option can be used to force a service name to be recognised regardless of operating mode.


<a name="files"></a>

# Files



* _/etc/dinit/environment_  
  Default location of the environment file for Dinit when run as a system
  instance (for user instances there is no default).
  Values are specified as _NAME_=_VALUE_, one per line, and add to and replace variables present
  in the environment when Dinit started (the "original environment").
  Lines beginning with a hash character (#) are ignored.
* The following special commands can be used (each on a single line):
    * **!clear**  
      Clears the environment completely (prevents inheritance of any variables from the original environment).
    * **!unset** _var-name_...  
      Unsets the specified variables.
      Any previously specified value for these variables is forgotten, and they will not inherit any
      value from the original environment. 
    * **!import** _var-name_...  
      Imports the value of the named variables from the original environment, overriding the effect of any
      value set previously as well as the effect of previous **!unset** and **!clear** commands.
  

<a name="signals"></a>

# Signals


When run as a system manager, SIGINT stops all services and performs a reboot (on Linux, this signal can be
generated using the control-alt-delete key combination); SIGTERM stops services and halts the system; and
SIGQUIT performs an immediate shutdown with no service rollback.

When run as a user process or system service manager only, SIGINT and SIGTERM both stop services
and exit Dinit; SIGQUIT exits Dinit immediately.


<a name="see-also"></a>

# See Also


[**dinitctl**(8)](https://github.com/davmac314/dinit/wiki/DINITCTL(8)-man-page), [**dinit-service**(5)](https://github.com/davmac314/dinit/wiki/DINIT-SERVICE(5)-man-page), **dinitcheck**(8).


<a name="author"></a>

# Author

Dinit, and this manual, were written by Davin McCall.