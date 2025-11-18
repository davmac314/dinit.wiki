<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
</head>
<body>
<table class="head">
  <tr>
    <td class="head-ltitle">DINIT-SERVICE(5)</td>
    <td class="head-vol">Dinit - service management system</td>
    <td class="head-rtitle">DINIT-SERVICE(5)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp">Dinit service description files</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<p class="Pp"><span class="Li">/etc/dinit.d/</span><i>service-name</i>,
    $XDG_CONFIG_HOME/dinit.d/<i>service-name</i></p>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">The service description files for <b>Dinit</b> each describe a
    service. The name of the file corresponds to the name of the service it
    describes (minus its argument; see <b>SERVICE ARGUMENTS</b>).</p>
<p class="Pp">Service description files specify the various attributes of a
    service. A service description file is a plain-text file with simple
    key-value format. The description files are located in a service description
    directory; See <b>dinit</b>(8) for more details of the default service
    description directories, and how and when service descriptions are
  loaded.</p>
<p class="Pp">All services have a <i>type</i> and a set of <i>dependencies</i>.
    These are discussed in the following subsections. The type, dependencies,
    and other attributes are specified via property settings, the format of
    which are documented in the <b>SERVICE PROPERTIES</b> subsection, which also
    lists the available properties.</p>
<p class="Pp">In addition to service properties, some meta-commands can be used
    within service description files. See the <b>META-COMMANDS</b> subsection
    for more information.</p>
<section class="Ss">
<h2 class="Ss" id="SERVICE_ARGUMENTS"><a class="permalink" href="#SERVICE_ARGUMENTS">SERVICE
  ARGUMENTS</a></h2>
<p class="Pp">A service description may act as a template for multiple related
    services. The full name of a service can include an argument, following the
    base name of the service suffixed by an 'at' symbol (<b>@</b>), in the form
    <i>base-name@argument</i>. The argument value may be substituted into
    various service setting values by using a '<b>$1</b>' marker in the value
    specified in the service description (see <b>VARIABLE SUBSTITUTION</b>). The
    full name (base name together with argument) uniquely identifies a service
    instance, and each instance is loaded separately, remaining independent of
    other instances.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="SERVICE_TYPES"><a class="permalink" href="#SERVICE_TYPES">SERVICE
  TYPES</a></h2>
<p class="Pp">There are five basic types of service:</p>
<ul class="Bl-bullet">
  <li><b>Process</b> services. This kind of service runs a single supervised
      process; the process is started when the service is started and stopped
      when the service is stopped. If the process stops this also affects the
      service state, i.e. the service's started/stopped state is linked to the
      state of its associated process.</li>
  <li><b>Bgprocess</b> services (&quot;background process&quot; services). This
      kind of service is similar to a regular process service, but is for a
      process which &quot;daemonizes&quot; or otherwise forks from the original
      process which starts it, and writes its new process ID to a file. Dinit
      will read the process ID from the file and, if running as the system init
      process or if the system provides the necessary facilities, can supervise
      the process just as for a <b>process</b> service. When starting a
      <b>bgprocess</b> service, Dinit will not consider the service to be fully
      started until the original process forks and terminates.</li>
  <li><b>Scripted</b> services are services which are started and stopped by
      executing commands (which need not actually be scripts, despite the name).
      Once a command completes successfully the service is considered started
      (or stopped, as appropriate) by Dinit.</li>
  <li><b>Internal</b> services do not run as an external process at all. They
      can be started and stopped without any external action. They are useful
      for grouping other services (via service dependencies).</li>
  <li><b>Triggered</b> services are similar to internal processes, but an
      external trigger is required before they will start (i.e. Dinit will not
      consider them as started until the trigger is issued). The <b>dinitctl
      trigger</b> command can be used to trigger such a service; see
      <b>dinitctl</b>(8).</li>
</ul>
<p class="Pp">Independent of their type, the state of services can be linked to
    other services via dependency relationships, which are discussed in the next
    section.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="SERVICE_DEPENDENCIES"><a class="permalink" href="#SERVICE_DEPENDENCIES">SERVICE
  DEPENDENCIES</a></h2>
<p class="Pp">A service dependency relationship, broadly speaking, specifies
    that for one service to run, another must also be running; when starting a
    service Dinit will wait until dependencies are satisfied before starting any
    processes associated with the service. The first service is the
    <i>dependent</i> service and the latter is the <i>dependency</i> service (we
    will henceforth generally refer to the the dependency relationship as the
    <i>relationship</i> and use <i>dependency</i> to refer to the service). A
    dependency relationship is specified via the properties of the dependent.
    There are different relationship types, as follows:</p>
<ul class="Bl-bullet">
  <li>A <b>need</b> (or &quot;hard&quot;) relationship specifies that the
      dependent must wait for the dependency to be started before it starts, and
      that the dependency must remain started while the dependent is started.
      Starting the dependent will start the dependency, and stopping the
      dependency will stop the dependent. This type of relationship is specified
      using a <b>depends-on</b> property.</li>
  <li>A <b>milestone</b> relationship specifies that the dependency must start
      successfully before the dependent starts. Starting the dependent will
      therefore start the dependency. Once started, the relationship is
      satisfied; if the dependency then stops, it has no effect on the
      dependent. However, if the dependency fails to start or has its startup
      cancelled, the dependent will not start (and will return to the stopped
      state). This type of relationship is specified using a <b>depends-ms</b>
      property.</li>
  <li>A <b>waits-for</b> relationship specifies that the dependency must start
      successfully, or fail to start, before the dependent starts. Starting the
      dependent will attempt to first start the dependency, but failure will not
      prevent the dependent from starting. If the dependency starts, stopping it
      will have no effect on the dependent. This type of relationship is
      specified using a <b>waits-for</b> property.</li>
</ul>
<p class="Pp">See the <b>SERVICE ACTIVATION MODEL</b> section in <b>dinit</b>(8)
    for more details of how service dependencies affect starting and stopping of
    services.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="SERVICE_PROPERTIES"><a class="permalink" href="#SERVICE_PROPERTIES">SERVICE
  PROPERTIES</a></h2>
<p class="Pp">This section described the various service properties that can be
    specified in a service description file. The properties specify the type of
    the service, dependencies of the service, and other service
  configuration.</p>
<p class="Pp">Each line of the file can specify a single property value,
    expressed as `<i>property-name</i> = <i>value</i>', or
    `<i>property-name</i>: <i>value</i>'. There is currently no functional
    difference between either form of assignment, but note that some settings
    will override any previous setting of the same property whereas some
    effectively add a new distinct property, and it is recommended to use `=' or
    `:' (respectively) to distinguish them.</p>
<p class="Pp">A small selection of properties can have their value appended to,
    once set on a previous line, by specifying the property name again and using
    the `+=' operator in place of `=' (or `:').</p>
<p class="Pp">Comments begin with a hash mark (#) and extend to the end of the
    line (they must be separated from setting values by at least one whitespace
    character). Values are interpreted literally, except that:</p>
<ul class="Bl-bullet">
  <li>White space (comprised of spaces, tabs, etc) is collapsed to a single
      space, except leading or trailing white space around the property value,
      which is stripped.</li>
  <li>For settings which specify a command with arguments, the value is
      interpreted as a series of tokens separated by white space, rather than a
      single string of characters.</li>
  <li>Double quotes (&quot;) can be used around all or part of a property value,
      to prevent whitespace collapse and prevent interpretation of other special
      characters (such as &quot;#&quot;) inside the quotes. The quote characters
      are not considered part of the property value. White space appearing
      inside quotes does not act as a delimiter for tokens.</li>
  <li>A backslash (\) can be used (even inside double quotes) to escape the next
      character, causing it to lose any special meaning and become part of the
      property value (escaped newlines are an exception&#x2014;they mark the end
      of a comment, and otherwise are treated as an unescaped space, allowing a
      property value to extend to the next line; in this case, the following
      line must begin with leading whitespace). A double backslash (\\) is
      collapsed to a single backslash within the parameter value. White space
      preceded by a backslash can be used to include whitespace within a
    token.</li>
</ul>
<p class="Pp">Setting a property generally overrides any previous setting (from
    prior lines). However some properties are set additively; these include
    dependency relationships and <b>options</b> properties.</p>
<p class="Pp">Some properties that specify file paths are currently resolved (if
    the specified path is relative) starting from the directory containing the
    top-level service description file, whereas others are resolved from the
    directory containing the service description fragment in which the setting
    value is defined (a &quot;fragment&quot; may be the service description file
    itself, or it may be a file included via <b>@include</b> or similar; see
    <b>META-COMMANDS</b>). In particular, the `---.d' settings (such as
    <b>waits-for.d</b>) are resolved from the containing fragment. For all other
    settings, it is recommended to provide absolute paths to be robust against
    future changes in Dinit.</p>
<p class="Pp">The following properties can be specified:</p>
<dl class="Bl-tag">
  <dt id="type"><a class="permalink" href="#type"><b>type</b> = {process |
    bgprocess | scripted | internal | triggered}</a></dt>
  <dd>Specifies the service type; see the <b>SERVICE TYPES</b> section.</dd>
  <dt id="command"><a class="permalink" href="#command"><b>command</b> =
    <i>command-string</i></a></dt>
  <dd></dd>
  <dt id="command~2"><a class="permalink" href="#command~2"><b>command</b> +=
    <i>command-string-addendum</i></a></dt>
  <dd>Specifies the command, including command-line arguments, for starting the
      process. Applies only to <b>process</b>, <b>bgprocess</b> and
      <b>scripted</b> services. The value is subject to variable substitution
      (see <b>VARIABLE SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The `+=' operator can be used with this setting to append to a command set
      previously.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="stop"><a class="permalink" href="#stop"><b>stop-command</b> =
    <i>command-string</i></a></dt>
  <dd></dd>
  <dt id="stop~2"><a class="permalink" href="#stop~2"><b>stop-command</b> +=
    <i>command-string-addendum</i></a></dt>
  <dd>Specifies the command to stop the service (optional). Applicable to
      <b>process</b>, <b>bgprocess</b> and <b>scripted</b> services. If
      specified for <b>process</b> or <b>bgprocess</b> services, the &quot;stop
      command&quot; will be executed in order to stop the service, instead of
      signalling the service process. The value is subject to variable
      substitution (see <b>VARIABLE SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The `+=' operator can be used with this setting to append to a command set
      previously.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="working"><a class="permalink" href="#working"><b>working-dir</b> =
    <i>directory</i></a></dt>
  <dd>Specifies the working directory for this service. For a scripted service,
      this affects both the start command and the stop command. The default is
      the directory containing the service description. The value is subject to
      variable substitution (see <b>VARIABLE SUBSTITUTION</b>).</dd>
  <dt id="run"><a class="permalink" href="#run"><b>run-as</b> =
    <i>user-id</i></a></dt>
  <dd>Specifies which user to run the process(es) for this service as. Specify
      as a username or numeric ID. If specified by name, the group for the
      process will also be set to the primary group of the specified user, and
      supplementary groups will be initialised (unless support for them is
      disabled) according to the system's group database. If specified by
      number, the group for the process will remain the same as that of the
      running <b>dinit</b> process, and all supplementary groups will be dropped
      (unless support has been disabled).</dd>
  <dt id="env"><a class="permalink" href="#env"><b>env-file</b> =
    <i>file</i></a></dt>
  <dd>Specifies a file containing value assignments for environment variables,
      in the same format recognised by the <b>dinit</b> command's
      <b>--env-file</b> option (see <b>dinit</b>(8)). The file is read when the
      service is loaded, therefore values from it can be used in variable
      substitutions (see <b>VARIABLE SUBSTITUTION</b>). Pre-load variable
      substitution is performed on the <b>env-file</b> property value itself. If
      the path is not absolute, it is resolved relative to the directory
      containing the service description.</dd>
  <dt id="restart"><a class="permalink" href="#restart"><b>restart</b> = {yes |
    true | on-failure | no | false}</a></dt>
  <dd>Indicates whether the service should automatically restart if it stops,
      including due to unexpected process termination or a dependency stopping.
      Specifying <b>on-failure</b> for a <b>process</b> or <b>bgprocess</b>
      service causes the service to be restarted only when the exit status of
      the service process is non-zero, or if the process was terminated via a
      signal (other than SIGHUP, SIGINT, SIGUSR1, SIGUSR2 or SIGTERM, which
      indicate deliberate termination). Specifying <b>on-failure</b> for any
      other type of service is the same as specifying <b>false</b> (the service
      will not restart automatically). Note that if a service stops due to user
      request, automatic restart is inhibited. The default is to automatically
      restart.</dd>
  <dt id="smooth"><a class="permalink" href="#smooth"><b>smooth-recovery</b> =
    {yes | true | no | false}</a></dt>
  <dd>Applies only to <b>process</b> and <b>bgprocess</b> services. When set to
      true/yes, if the process terminates unexpectedly (i.e. without a stop
      order having been issued), an automatic process restart is performed,
      without first stopping any dependent services and without the service
      changing state. The normal restart restrictions (such as
      <b>restart-limit-count</b>) apply.</dd>
  <dt id="restart~2"><a class="permalink" href="#restart~2"><b>restart-delay</b>
    = <i>XXX.YYYY</i></a></dt>
  <dd>Specifies the minimum time (in seconds) between automatic restarts. The
      default is 0.2 (200 milliseconds).</dd>
  <dt id="restart~3"><a class="permalink" href="#restart~3"><b>restart-limit-interval</b>
    = <i>XXX.YYYY</i></a></dt>
  <dd>Sets the interval (in seconds) over which restarts are limited. If a
      process automatically restarts more than a certain number of times
      (specified by the <b>restart-limit-count</b> setting) in this time
      interval, it will not be restarted again. The default value is 10
    seconds.</dd>
  <dt id="restart~4"><a class="permalink" href="#restart~4"><b>restart-limit-count</b>
    = <i>NNN</i></a></dt>
  <dd>Specifies the maximum number of times that a service can automatically
      restart over the interval specified by <b>restart-limit-interval</b>.
      Specify a value of 0 to disable the restart limit. The default value is
    3.</dd>
  <dt id="start"><a class="permalink" href="#start"><b>start-timeout</b> =
    <i>XXX.YYY</i></a></dt>
  <dd>Specifies the time in seconds allowed for the service to start. If the
      service takes longer than this, its process group is sent a SIGINT signal
      and enters the &quot;stopping&quot; state (this may be subject to a stop
      timeout, as specified via <b>stop-timeout</b>, after which the process
      group will be terminated via SIGKILL). The timeout period begins only when
      all dependencies have been satisfied. The default value is 60. A value of
      0 allows unlimited start time.</dd>
  <dt id="stop~3"><a class="permalink" href="#stop~3"><b>stop-timeout</b> =
    <i>XXX.YYY</i></a></dt>
  <dd>Specifies the time in seconds allowed for the service to stop. If the
      service takes longer than this, its process group is sent a SIGKILL signal
      which should cause it to terminate immediately. The timeout period begins
      only when all dependent services have already stopped. The default value
      is 10. A value of 0 allows unlimited stop time.</dd>
  <dt id="pid"><a class="permalink" href="#pid"><b>pid-file</b> =
    <i>path-to-file</i></a></dt>
  <dd>For <b>bgprocess</b> type services only; specifies the path of the file
      where daemon will write its process ID before detaching. Dinit will read
      the contents of this file when starting the service, once the initial
      process exits, and will supervise the process with the discovered process
      ID. Dinit may also send signals to the process ID to stop the service; if
      <b>dinit</b> runs as a privileged user the path should have appropriate
      permissions to permit abuse by untrusted unprivileged processes.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The value is subject to variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="depends"><a class="permalink" href="#depends"><b>depends-on</b>:
    <i>service-name</i></a></dt>
  <dd>This service depends on the named service. Starting this service will
      start the named service; the command to start this service will not be
      executed until the named service has started. If the named service stops
      then this service will also be stopped. The <i>service-name</i> is subject
      to pre-load variable substitution (see <b>VARIABLE SUBSTITUTION</b>).</dd>
  <dt id="depends~2"><a class="permalink" href="#depends~2"><b>depends-ms</b>:
    <i>service-name</i></a></dt>
  <dd>This service has a &quot;milestone&quot; dependency on the named service.
      Starting this service will start the named service; this service will not
      start until the named service has started, and will fail to start if the
      named service does not start. Once the named (dependent) service reaches
      the started state, however, the dependency may stop without affecting the
      dependent service. The name is likewise subject to pre-load variable
      substitution.</dd>
  <dt id="waits"><a class="permalink" href="#waits"><b>waits-for</b>:
    <i>service-name</i></a></dt>
  <dd>When this service is started, wait for the named service to finish
      starting (or to fail starting) before commencing the start procedure for
      this service. Starting this service will automatically start the named
      service. If the named service fails to start, this service will start as
      usual (subject to other dependencies being met). The name is likewise
      subject to pre-load variable substitution.</dd>
  <dt id="depends~3"><a class="permalink" href="#depends~3"><b>depends-on.d</b>:
    <i>directory-path</i></a></dt>
  <dd>For each file name in <i>directory-path</i> which does not begin with a
      dot, add a <b>depends-on</b> dependency to the service with the same name.
      Note that contents of files in the specified directory are not
      significant; expected usage is to have symbolic links to the associated
      service description files, but this is not required. Failure to read the
      directory contents, or to find any of the services named within, is not
      considered fatal.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The directory path, if not absolute, is relative to the directory
      containing the service description file. The <i>directory-path</i> is
      subject to pre-load variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).
    <p class="Pp"></p>
  </dd>
</dl>
<dl class="Bl-tag">
  <dt id="depends~4"><a class="permalink" href="#depends~4"><b>depends-ms.d</b>:
    <i>directory-path</i></a></dt>
  <dd>As for <b>depends-on.d</b>, but with dependency type
    <b>depends-ms</b>.</dd>
  <dt id="waits~2"><a class="permalink" href="#waits~2"><b>waits-for.d</b>:
    <i>directory-path</i></a></dt>
  <dd>As for <b>depends-on.d</b>, but with dependency type
    <b>waits-for</b>.</dd>
  <dt id="after"><a class="permalink" href="#after"><b>after</b>:
    <i>service-name</i></a></dt>
  <dd>When starting this service, if the named service is also starting, wait
      for the named service to finish starting before bringing this service up.
      This is similar to a <b>waits-for</b> dependency except no dependency
      relationship is implied; if the named service is not starting, starting
      this service will not cause it to start (nor wait for it in that case). It
      does not by itself cause the named service to be loaded (if loaded later,
      the &quot;after&quot; relationship will be enforced from that point).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The name is subject to pre-load variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="before"><a class="permalink" href="#before"><b>before</b>:
    <i>service-name</i></a></dt>
  <dd>When starting the named service, if this service is also starting, wait
      for this service to finish starting before bringing the named service up.
      This is largely equivalent to specifying an <b>after</b> relationship to
      this service from the named service. However, it does not by itself cause
      the named service to be loaded (if loaded later, the &quot;before&quot;
      relationship will be enforced from that point).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The name is subject to pre-load variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="chain"><a class="permalink" href="#chain"><b>chain-to</b> =
    <i>service-name</i></a></dt>
  <dd>When this service terminates (i.e. starts successfully, and then stops of
      its own accord), the named service should be started. Note that the named
      service is not loaded until that time; naming an invalid service will not
      cause this service to fail to load.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This can be used for a service that supplies an interactive &quot;recovery
      mode&quot; for another service; once the user exits the recovery shell,
      the primary service (as named via this setting) will then start. It also
      supports multi-stage system startup where later service description files
      reside on a separate filesystem that is mounted during the first stage;
      such service descriptions will not be found at initial start, and so
      cannot be started directly, but can be chained via this directive.</dd>
  <dt></dt>
  <dd>The chain is not executed if the initial service was explicitly stopped,
      stopped due to a dependency stopping (for any reason), if it will restart
      (including due to a dependent restarting), or if its process terminates
      abnormally or with an exit status indicating an error. However, if the
      <b>always-chain</b> option is set the chain is started regardless of the
      reason and the status of this service termination.</dd>
  <dt></dt>
  <dd>The name is subject to pre-load variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="socket"><a class="permalink" href="#socket"><b>socket-listen</b> =
    <i>socket-path</i></a></dt>
  <dd>Pre-open a socket for the service and pass it to the service using the
      <b>systemd</b> activation protocol. This by itself does not give so called
      &quot;socket activation&quot;, but does allow any process trying to
      connect to the specified socket to do so immediately after the service is
      started (even before the service process is properly prepared to accept
      connections).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The path value is subject to variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="socket~2"><a class="permalink" href="#socket~2"><b>socket-permissions</b>
    = <i>octal-permissions-mask</i></a></dt>
  <dd>Gives the permissions for the socket specified using <b>socket-listen</b>.
      Normally this will be 600 (user access only), 660 (user and group access),
      or 666 (all users). The default is 666.</dd>
  <dt id="socket~3"><a class="permalink" href="#socket~3"><b>socket-uid</b> =
    {<i>numeric-user-id</i> | <i>username</i>}</a></dt>
  <dd>Specifies the user (name or numeric ID) that should own the activation
      socket. If <b>socket-uid</b> is specified as a name without also
      specifying <b>socket-gid</b>, then the socket group is the primary group
      of the specified user (as found in the system user database, normally
      <i>/etc/passwd</i>). If the <b>socket-uid</b> setting is not provided, the
      socket will be owned by the user id of the <b>dinit</b> process.</dd>
  <dt id="socket~4"><a class="permalink" href="#socket~4"><b>socket-gid</b> =
    {<i>numeric-group-id</i> | <i>group-name</i>}</a></dt>
  <dd>Specifies the group of the activation socket. See discussion of
      <b>socket-uid</b>.</dd>
  <dt id="term"><a class="permalink" href="#term"><b>term-signal</b> =
    {<b>none</b> | <i>signal-name</i>}</a></dt>
  <dd>Specifies the signal to send to the process when requesting it to
      terminate (applies to `process' and `bgprocess' services only). Signal
      names are specified as the POSIX signal name without the <b>SIG</b>-
      prefix. At least <b>HUP</b>, <b>TERM</b>, and <b>KILL</b> are supported
      (use <b>dinitctl signal --list</b> for the full list of supported
      signals). The default is TERM (the SIGTERM signal). See also the
      discussion of <b>stop-timeout</b>.</dd>
  <dt id="ready"><a class="permalink" href="#ready"><b>ready-notification</b> =
    {<b>pipefd:</b><i>fd-number</i> |
    <b>pipevar:</b><i>env-var-name</i>}</a></dt>
  <dd>Specifies the mechanism, if any, by which a process service will notify
      that it is ready (successfully started). If not specified, a process
      service is considered started as soon as it has begun execution. The two
      options are:</dd>
</dl>
<div class="Bd-indent">
<ul class="Bl-bullet">
  <li><b>pipefd:</b><i>fd-number</i> &#x2014; the service will write a message
      to the specified file descriptor, which <b>dinit</b> sets up as the write
      end of a pipe before execution. This mechanism is compatible with the S6
      supervision suite.</li>
  <li><b>pipevar:</b><i>env-var-name</i> &#x2014; the service will write a
      message to file descriptor identified using the contents of the specified
      environment variable, which will be set by <b>dinit</b> before execution
      to a file descriptor (chosen arbitrarily) attached to the write end of a
      pipe.</li>
</ul>
</div>
<dl class="Bl-tag">
  <dt id="log"><a class="permalink" href="#log"><b>log-type</b> = {<b>file</b> |
    <b>buffer</b> | <b>pipe</b> | <b>none</b>}</a></dt>
  <dd>Specifies how the output of this service is logged. This setting is valid
      only for process-based services (including <b>scripted</b> services).</dd>
</dl>
<div class="Bd-indent">
<ul class="Bl-bullet">
  <li><b>file</b>: output will be written to a file; see the <b>logfile</b>
      setting.</li>
  <li><b>buffer</b>: output will be buffered in memory, up to a limit specified
      via the <b>log-buffer-size</b> setting. The buffer contents can be
      examined via the <b>dinitctl</b>(8) <b>catlog</b> subcommand.</li>
  <li><b>pipe</b>: output will be written to a pipe, and may be consumed by
      another service (see the <b>consumer-of</b> setting); note that, if output
      is not consumed promptly, the pipe buffer may become full which may cause
      the service process to stall.</li>
  <li><b>none</b>: output is discarded.</li>
</ul>
</div>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The default log type is <b>none</b>, but note that specifying a
      <b>logfile</b> setting can change the log type to <b>file</b>. For
      <b>pipe</b> (and <b>buffer</b>, which uses a pipe internally), note that
      the pipe created may outlive the service process and be re-used if the
      service is stopped and restarted.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="logfile"><a class="permalink" href="#logfile"><b>logfile</b> =
    <i>log-file-path</i></a></dt>
  <dd>Specifies the log file for the service. Output from the service process
      (standard output and standard error streams) will be appended to this
      file, which will be created if it does not already exist. The file
      ownership and permissions are adjusted according to the
      <b>logfile-uid</b>, <b>logfile-gid</b> and <b>logfile-permissions</b>
      settings. This setting has no effect if the service is set to run on the
      console (via the <b>runs-on-console</b>, <b>starts-on-console</b>, or
      <b>shares-console</b> options).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The log file path is subject to variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>).</dd>
  <dt></dt>
  <dd>Note that if the directory in which the logfile resides does not exist (or
      is not otherwise accessible to <b>dinit</b>) when the service is started,
      the service will not start successfully.</dd>
  <dt></dt>
  <dd>If this settings is specified and <b>log-type</b> is not specified or is
      currently <b>none</b>, then the log type will be changed to
    <b>file</b>.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="logfile~2"><a class="permalink" href="#logfile~2"><b>logfile-permissions</b>
    = <i>octal-permissions-mask</i></a></dt>
  <dd>Gives the permissions for the log file specified using <b>logfile</b>.
      Normally this will be 600 (user access only), 640 (also readable by the
      group), or 644 (readable by all users). If the log file already exists
      when the service starts, its permissions will be changed in accordance
      with the value of this setting. The default is value 600 (accessible to
      only the owning user).</dd>
  <dt id="logfile~3"><a class="permalink" href="#logfile~3"><b>logfile-uid</b> =
    {<i>numeric-user-id</i> | <i>username</i>}</a></dt>
  <dd>Specifies the user (name or numeric ID) that should own the log file. If
      <b>logfile-uid</b> is specified as a name without also specifying
      <b>logfile-gid</b>, then the log file group is the primary group of the
      specified user (as found in the system user database, normally
      <i>/etc/passwd</i>). If the log file already exists when the service
      starts, its ownership will be changed in accordance with the value of this
      setting. The default value is the user id of the <b>dinit</b>
    process.</dd>
  <dt id="logfile~4"><a class="permalink" href="#logfile~4"><b>logfile-gid</b> =
    {<i>numeric-group-id</i> | <i>group-name</i>}</a></dt>
  <dd>Specifies the group of the log file. See discussion of
    <b>logfile-uid</b>.</dd>
  <dt id="log~2"><a class="permalink" href="#log~2"><b>log-buffer-size</b> =
    <i>size-in-bytes</i></a></dt>
  <dd>If the log type (see <b>log-type</b>) is set to <b>buffer</b>, this
      setting controls the maximum size of the buffer used to store process
      output. If the buffer becomes full, further output from the service
      process will be discarded.</dd>
  <dt id="consumer"><a class="permalink" href="#consumer"><b>consumer-of</b> =
    <i>service-name</i></a></dt>
  <dd>Specifies that this service consumes (as its standard input) the output of
      another service. For example, this allows this service to act as a logging
      agent for another service. The named service must be a process-based
      service with <b>log-type</b> set to <b>pipe</b>. This setting is only
      valid for <b>process</b> and <b>bgprocess</b> services. The
      <i>service-name</i> is subject to pre-load variable substitution (see
      <b>VARIABLE SUBSTITUTION</b>).</dd>
  <dt id="options"><a class="permalink" href="#options"><b>options</b>:
    <i>option</i>...</a></dt>
  <dd>Specifies various options for this service. See the <b>OPTIONS</b>
      section.</dd>
  <dt id="load"><a class="permalink" href="#load"><b>load-options</b>:
    <i>load_option</i>...</a></dt>
  <dd>Specifies options for interpreting other settings when loading this
      service description. Currently there are two available options. One is
      <b>export-passwd-vars</b>, which specifies that the environment variables
      `<b>USER</b>', `<b>LOGNAME</b>' (same as `<b>USER</b>'), `<b>HOME</b>',
      `<b>SHELL</b>', `<b>UID</b>', and `<b>GID</b>' should be exported into the
      service's load environment (that is, overriding any global environment
      including the global environment file, but being overridable by the
      service's environment file). The other is <b>export-service-name</b>,
      which will set the environment variable `<b>DINIT_SERVICE</b>' containing
      the name of the current service.</dd>
  <dt id="inittab"><a class="permalink" href="#inittab"><b>inittab-id</b> =
    <i>id-string</i></a></dt>
  <dd>When this service is started, if this setting (or the <b>inittab-line</b>
      setting) has a specified value, an entry will be created in the system
      &quot;utmp&quot; database which tracks processes and logged-in users.
      Typically this database is used by the &quot;who&quot; command to list
      logged-in users. The entry will be cleared when the service
    terminates.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The <b>inittab-id</b> setting specifies the &quot;inittab id&quot; to be
      written in the entry for the process. The value is normally quite
      meaningless. However, it should be distinct (or unset) for separate
      processes. It is typically limited to a very short length.</dd>
  <dt></dt>
  <dd>The &quot;utmp&quot; database is mostly a historical artifact. Access to
      it on some systems is prone to denial-of-service by unprivileged users. It
      is therefore recommended that this setting not be used. However,
      &quot;who&quot; and similar utilities may not work correctly without this
      setting (or <b>inittab-line</b>) enabled appropriately.</dd>
  <dt></dt>
  <dd>This setting has no effect if Dinit was not built with support for writing
      to the &quot;utmp&quot; database. It applies only to <b>process</b>
      services.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="inittab~2"><a class="permalink" href="#inittab~2"><b>inittab-line</b>
    = <i>tty-name-string</i></a></dt>
  <dd>This specifies the tty line that will be written to the &quot;utmp&quot;
      database when this service is started. Normally, for a terminal login
      service, it would match the terminal device name on which the login
      process runs, without the &quot;/dev/&quot; prefix.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>See the description of the <b>inittab-id</b> setting for details.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="rlimit"><a class="permalink" href="#rlimit"><b>rlimit-nofile</b> =
    <i>resource-limits</i></a></dt>
  <dd>Specifies the number of file descriptors that a process may have open
      simultaneously. See the <b>RESOURCE LIMITS</b> section.</dd>
  <dt id="rlimit~2"><a class="permalink" href="#rlimit~2"><b>rlimit-core</b> =
    <i>resource-limits</i></a></dt>
  <dd>Specifies the maximum size of the core dump file that will be generated
      for the process if it crashes (in a way that would result in a core dump).
      See the <b>RESOURCE LIMITS</b> section.</dd>
  <dt id="rlimit~3"><a class="permalink" href="#rlimit~3"><b>rlimit-data</b> =
    <i>resource-limits</i></a></dt>
  <dd>Specifies the maximum size of the data segment for the process, including
      statically allocated data and heap allocations. Precise meaning may vary
      between operating systems. See the <b>RESOURCE LIMITS</b> section.</dd>
  <dt id="rlimit~4"><a class="permalink" href="#rlimit~4"><b>rlimit-addrspace</b>
    = <i>resource-limits</i></a></dt>
  <dd>Specifies the maximum size of the address space of the process. See the
      <b>RESOURCE LIMITS</b> section. Note that some operating systems (notably,
      OpenBSD) do not support this limit; the setting will be ignored on such
      systems.</dd>
  <dt id="nice"><a class="permalink" href="#nice"><b>nice</b> =
    <i>nice-value</i></a></dt>
  <dd>Specifies the CPU priority of the process. When the given value is out of
      range for the operating system, it will be clamped to supported range, but
      no error will be issued. On Linux, this also sets the autogroup priority,
      assuming procfs is mounted.</dd>
  <dt id="run~2"><a class="permalink" href="#run~2"><b>run-in-cgroup</b> =
    <i>cgroup-path</i></a></dt>
  <dd>Run the service process(es) in the specified cgroup (see
      <b>cgroups</b>(7)). The cgroup is specified as a path; if it has a leading
      slash, the remainder of the path is interpreted as relative to
      <i>/sys/fs/cgroup</i>, and otherwise the entire path is interpreted
      relative to the cgroup in which <b>dinit</b> is running (as determined at
      startup or specified by options). The latter can only be used if there is
      only a single cgroup hierarchy (either the cgroups v2 hierarchy with no
      cgroups v1 hierarchies, or a single cgroups v1 hierarchy).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>Note that due to the &quot;no internal processes&quot; rule in cgroups v2,
      a relative path must typically begin with &quot;..&quot; if cgroups v2 are
      used.</dd>
  <dt></dt>
  <dd>The named cgroup must already exist prior to the service starting; it will
      not be created by <b>dinit</b>.</dd>
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with cgroups
      support.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="capabilities"><a class="permalink" href="#capabilities"><b>capabilities</b>
    = <i>iab</i></a></dt>
  <dd></dd>
  <dt id="capabilities~2"><a class="permalink" href="#capabilities~2"><b>capabilities</b>
    += <i>iab-addendum</i></a></dt>
  <dd>Set the &quot;IAB&quot; capability vectors, which will determine the
      capabilities that the service process(es) are run with. The syntax of
      <i>iab</i> follows the regular capabilities &quot;IAB&quot; format, with
      comma-separated capabilities (see <b>capabilities</b>(7),
      <b>cap_iab</b>(3)) for three vectors: inheritable (I), &quot;ambient&quot;
      i.e. effective by default (A), and blocked (B). If this property is not
      specified, the IAB vectors for service processes will not be modified by
      <b>dinit</b>. The append form of this setting will add to the previous IAB
      string, automatically inserting a comma as separator.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>To provide a capability to an otherwise unprivileged process, add the
      capability to the &quot;Ambient&quot; (and &quot;Inherited&quot;)
      capability sets using <b>^CAP_NAME</b>, where CAP_NAME is the name of the
      capability. For example, to allow a process to bind to privileged TCP/IP
      ports, use <b>^CAP_NET_BIND_SERVICE</b>.</dd>
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with capabilities
      support.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="securebits"><a class="permalink" href="#securebits"><b>securebits</b>
    = <i>securebits-flags</i></a></dt>
  <dd></dd>
  <dt id="secure"><a class="permalink" href="#secure"><b>secure-bits</b> +=
    <i>securebits-flags-addendum</i></a></dt>
  <dd>This is a companion option to <b>capabilities</b>, specifying the
      `securebits' flags (see <b>capabilities</b>(7)) for the service
      process(es). It is specified as a list of flag names separated by white
      space. The allowed flags are <b>keep-caps</b>, <b>no-setuid-fixup</b>,
      <b>noroot</b>, and each of these with <b>-locked</b> appended. The `+='
      operator used with this setting can be used to add additional securebits
      flags on top of those specified previously.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with capabilities
      support.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="ioprio"><a class="permalink" href="#ioprio"><b>ioprio</b> =
    <i>ioprio-value</i></a></dt>
  <dd>Specifies the I/O priority class and value for the service's process(es).
      The permitted values are <b>none</b>, <b>idle</b>,
      <b>realtime:</b><i>PRIO</i>, and <b>best-effort:</b><i>PRIO</i>, where
      <i>PRIO</i> is an integer value no less than 0 and no more than 7.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with ioprio
      support.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="oom"><a class="permalink" href="#oom"><b>oom-score-adj</b> =
    <i>adj-value</i></a></dt>
  <dd>Specifies the OOM killer score adjustment for the service's process(es).
      The value is an integer no less than -1000 and no more than 1000.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with OOM score
      adjustment support.</dd>
  <dt></dt>
  <dd>This setting requires the `proc' filesystem to be mounted (at
      <b>/proc</b>) before the service process begins execution, and will result
      in a service startup failure if that is not the case.</dd>
</dl>
</section>
<section class="Ss">
<h2 class="Ss" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h2>
<p class="Pp">These options are specified via the <b>options</b> parameter.</p>
<dl class="Bl-tag">
  <dt id="runs"><a class="permalink" href="#runs"><b>runs-on-console</b></a></dt>
  <dd>Specifies that this service uses the console; its input and output should
      be directed to the console (or precisely, to the device to which
      <b>dinit</b>'s standard output stream is connected). A service running on
      the console prevents other services from running on the console (they will
      queue for access to the console), and inhibits <b>dinit</b>'s own output
      to it (some output will be buffered and displayed later, but some may be
      dropped completely).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>Proper operation of this option (and related options) assumes that
      <b>dinit</b> is itself attached correctly to the console device (or a
      terminal, in which case that terminal will be used as the
      &quot;console&quot;).</dd>
  <dt></dt>
  <dd>The <i>interrupt</i> key (normally control-C) may be active for process /
      scripted services that run on the console, depending on terminal
      configuration and operating-system specifics. The interrupt signal
      (SIGINT), however, is masked by default (but see <b>unmask-intr</b>).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="starts"><a class="permalink" href="#starts"><b>starts-on-console</b></a></dt>
  <dd>Specifies that this service uses the console during service startup. This
      is identical to <b>runs-on-console</b> except that the console will be
      released (available for running other services) once the service has
      started. It is applicable only for <b>bgprocess</b> and <b>scripted</b>
      services.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>As for the <b>runs-on-console</b> option, the <i>interrupt</i> key will be
      enabled while the service has the console.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="shares"><a class="permalink" href="#shares"><b>shares-console</b></a></dt>
  <dd>Specifies that this service should be given access to the console (input
      and output will be connected to the console), but that it should not
      exclusively hold the console. A service given access to the console in
      this way will not delay the startup of services which require exclusive
      access to the console (see <b>starts-on-console</b>,
      <b>runs-on-console</b>) nor will it be itself delayed if such services are
      already running.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This is mutually exclusive with both <b>starts-on-console</b> and
      <b>runs-on-console</b>; setting this option unsets both those options, and
      setting either of those options unsets this option.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="unmask"><a class="permalink" href="#unmask"><b>unmask-intr</b></a></dt>
  <dd>For services that run or start on the console, specifies that the terminal
      interrupt signal (SIGINT, normally invoked by control-C) should be
      unmasked. Handling of an interrupt is determined by the service process,
      but typically will cause it to terminate. This option may therefore be
      used to allow a service to be terminated by the user via a keypress
      combination. In combination with <b>skippable</b>, it may allow service
      startup to be skipped.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>A service with this option will typically also have the
      <b>start-interruptible</b> option set.</dd>
  <dt></dt>
  <dd>Note that whether an interrupt can be generated, and the key combination
      required to do so, depends on the operating system's handling of the
      console device and, if it is a terminal, how the terminal is configured;
      see <b>stty</b>(1).</dd>
  <dt></dt>
  <dd>Note also that a process may choose to mask or unmask the interrupt signal
      of its own accord, once it has started. Shells, in particular, may unmask
      the signal; it might not be possible to reliably run a shell script on the
      console without allowing a user to interrupt it.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="starts~2"><a class="permalink" href="#starts~2"><b>starts-rwfs</b></a></dt>
  <dd>This service mounts the root filesystem read/write (or at least mounts the
      normal writable filesystems for the system). This prompts Dinit to attempt
      to create its control socket, if it has not already managed to do so, and
      similarly log boot time to the system <b>wtmp</b>(5) database (if
      supported) if not yet done. This option may be specified on multiple
      services, which may be useful if the <b>wtmp</b> database becomes writable
      at a different stage than the control socket location becomes writable,
      for example. If the control socket has already been created, this option
      currently causes Dinit to check that the socket &quot;file&quot; still
      exists and re-create it if not. It is not recommended to rely on this
      behaviour.</dd>
  <dt id="starts~3"><a class="permalink" href="#starts~3"><b>starts-log</b></a></dt>
  <dd>This service starts the system log daemon. Dinit will begin logging via
      the <i>/dev/log</i> socket.</dd>
  <dt id="pass"><a class="permalink" href="#pass"><b>pass-cs-fd</b></a></dt>
  <dd>Pass an open Dinit control socket to the process when launching it (the
      <i>DINIT_CS_FD</i> environment variable will be set to the file descriptor
      of the socket). This allows the service to issue commands to Dinit even if
      the regular control socket is not available yet.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>Using this option has security implications! The service which receives
      the control socket must close it before launching any untrusted processes.
      You should not use this option unless the service is designed to receive a
      Dinit control socket.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="start~2"><a class="permalink" href="#start~2"><b>start-interruptible</b></a></dt>
  <dd>Indicates that this service can have its startup interrupted (cancelled),
      by sending it the SIGINT signal. If service state changes such that this
      service will stop, but it is currently starting, and this option is set,
      then Dinit will attempt to interrupt it rather than waiting for its
      startup to complete. This is meaningful only for <b>bgprocess</b> and
      <b>scripted</b> services.</dd>
  <dt id="skippable"><a class="permalink" href="#skippable"><b>skippable</b></a></dt>
  <dd>For scripted services, indicates that if the service startup process
      terminates via an interrupt signal (SIGINT), then the service should be
      considered started. Note that if the interrupt was issued by Dinit to
      cancel startup, the service will instead be considered stopped.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This can be combined with options such as <b>starts-on-console</b> to
      allow skipping certain non-essential services (such as filesystem checks)
      using the <i>interrupt</i> key (typically control-C).</dd>
</dl>
<dl class="Bl-tag">
  <dt id="signal"><a class="permalink" href="#signal"><b>signal-process-only</b></a></dt>
  <dd>Signal the service process only, rather than its entire process group,
      whenever sending it a signal for any reason.</dd>
  <dt id="always"><a class="permalink" href="#always"><b>always-chain</b></a></dt>
  <dd>Alters behaviour of the <b>chain-to</b> property, forcing the chained
      service to always start on termination of this service (instead of only
      when this service terminates with an exit status indicating success).</dd>
  <dt id="kill"><a class="permalink" href="#kill"><b>kill-all-on-stop</b></a></dt>
  <dd>Before stopping this service, send a TERM signal and then (after a short
      pause) a KILL signal to all other processes in the system, forcibly
      terminating them. This option is intended to allow system shutdown scripts
      to run without any possible interference from &quot;leftover&quot; or
      orphaned processes (for example, unmounting file systems usually requires
      that the file systems are no longer in use).</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This option must be used with care since the signal broadcast does not
      discriminate and potentially kills other services (or their shutdown
      scripts); a strict dependency ordering is suggested, i.e. every other
      service should either be a (possibly transitive) dependency or dependent
      of the service with this option set.</dd>
  <dt></dt>
  <dd>This option can be used for scripted and internal services only.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="no"><a class="permalink" href="#no"><b>no-new-privs</b></a></dt>
  <dd>Normally, child processes can gain privileges that their parent did not
      have, such as setuid or setgid and file capabilities. This option can be
      specified to prevent the service from gaining such privileges.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>This setting is only available if <b>dinit</b> was built with capabilities
      support.</dd>
</dl>
</section>
<section class="Ss">
<h2 class="Ss" id="RESOURCE_LIMITS"><a class="permalink" href="#RESOURCE_LIMITS">RESOURCE
  LIMITS</a></h2>
<p class="Pp">There are several settings for specifying process resource limits:
    <b>rlimit-nofile</b>, <b>rlimit-core</b>, <b>rlimit-data</b> and
    <b>rlimit-addrspace</b>. See the descriptions of each above. These settings
    place a limit on resource usage directly by the process. Note that resource
    limits are inherited by subprocesses, but that usage of a resource and
    subprocess are counted separately (in other words, a process can effectively
    bypass its resource limits by spawning a subprocess and allocating further
    resources within it).</p>
<p class="Pp">Resources have both a <i>hard</i> and <i>soft</i> limit. The soft
    limit is the effective limit, but note that a process can raise its soft
    limit up to the hard limit for any given resource. Therefore the soft limit
    acts more as a sanity-check; a process can exceed the soft limit only by
    deliberately raising it first.</p>
<p class="Pp">Resource limits are specified in the following format:</p>
<p class="Pp"></p>
<div class="Bd-indent"><i>soft-limit</i>:<i>hard-limit</i></div>
<p class="Pp">Either the soft limit or the hard limit can be omitted (in which
    case it will be unchanged). A limit can be specified as a dash, `<b>-</b>',
    in which case the limit will be removed. If only one value is specified with
    no colon separator, it affects both the soft and hard limit.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="VARIABLE_SUBSTITUTION"><a class="permalink" href="#VARIABLE_SUBSTITUTION">VARIABLE
  SUBSTITUTION</a></h2>
<p class="Pp">Some service properties specify a path to a file or directory, or
    a command line. For these properties, the specified value may contain one or
    more environment variable names, each preceded by a single `<b>$</b>'
    character, as in `<b>$NAME</b>'. In each case the value of the named
    environment variable will be substituted. The name must begin with a
    non-punctuation, non-space, non-digit character, and ends before the first
    control character, space, or punctuation character other than `<b>_</b>'. To
    avoid substitution, a single `<b>$</b>' can be escaped with a second, as in
    `<b>$$</b>'.</p>
<p class="Pp">Variable substitution also supports a limited subset of shell
    syntax. You can use curly braces to enclose the variable, as in
    `<b>${NAME}</b>'. Limited parameter expansion is also supported,
    specifically the forms `<b>${NAME:-word}</b>' (substitute `<b>word</b>' if
    variable is unset or empty), `<b>${NAME-word}</b>' (substitute `<b>word</b>'
    if variable is unset), `<b>${NAME:+word}</b>' (substitute `<b>word</b>' if
    variable is set and non-empty), and `<b>${NAME+word}</b>' (substitute
    `<b>word</b>' if variable is set). Unlike in shell expansion, the
    substituted <b>word</b> does not itself undergo expansion and cannot contain
    closing brace characters or whitespace, even if quoted.</p>
<p class="Pp">To substitute the service argument, the `<b>$1</b>' syntax may be
    used. The complete syntax of the substitution is supported here. Services
    without an argument are treated as if the variable was unset, which affects
    some of the curly brace syntax variants.</p>
<p class="Pp">Note that by default, command-line variable substitution occurs
    after splitting the line into separate arguments and so a single environment
    variable cannot be used to add multiple arguments to a command line. If a
    designated variable is not defined, it is replaced with an empty
    (zero-length) string, possibly producing a zero-length argument. To alter
    this behaviour use a slash after <b>$</b>, as in `<b>$/NAME</b>'; the
    expanded value will then be split into several arguments separated by
    whitespace or, if the value is empty or consists only of whitespace, will
    collapse (instead of producing an empty or whitespace argument).</p>
<p class="Pp">Variable substitution occurs when the service is loaded.
    Therefore, it is typically not useful for dynamically changing service
    parameters (including command line) based on a variable that is inserted
    into <b>dinit</b>'s environment once it is running (for example via
    <b>dinitctl setenv</b>).</p>
<p class="Pp">The effective environment for variable substitution in setting
    values matches the environment supplied to the process for a service when it
    is launched. The priority of environment variables, from highest to lowest,
    for both is:</p>
<ul class="Bl-bullet">
  <li>variables from the service <b>env-file</b></li>
  <li>variables set by the <b>export-passwd-vars</b> and
      <b>export-service-name</b> load options</li>
  <li>the process environment of <b>dinit</b> (which is established on launch by
      the process environment of the parent, amended by loading the environment
      file (if any) as specified in <b>dinit</b>(8), and further amended via
      <b>dinitctl setenv</b> commands or equivalent).</li>
</ul>
<p class="Pp">Note that since variable substitution is performed on service
    load, the values seen by a service process may differ from those used for
    substitution, if they have been changed in the meantime. Using environment
    variable values in service commands and parameters can be used as means to
    provide easily-adjustable service configuration, but is not ideal for this
    purpose and alternatives should be considered.</p>
<p class="Pp">A &quot;pre-load&quot; variable substitution is performed for
    certain service properties (as documented), including <b>depends-on</b> as
    well as <b>before</b>/<b>after</b> and similar, instead of the usual
    (post-load) substitution. This form of substitution is performed before the
    service environment is loaded. It can substitute service arguments and
    environment variables set within <b>dinit</b> only; any service-specific
    variables that will be loaded from file (as specified using <b>env-file</b>)
    are not available.</p>
</section>
<section class="Ss">
<h2 class="Ss" id="META-COMMANDS"><a class="permalink" href="#META-COMMANDS">META-COMMANDS</a></h2>
<p class="Pp">A number of meta-commands can be used in service description
    files. A meta-command is indicated by an 'at' sign, <b>@</b>, at the
    beginning of the line (possibly preceded by whitespace). Arguments to a
    meta-command follow on the same line and are interpreted as for setting
    values.</p>
<p class="Pp">The following commands are available:</p>
<dl class="Bl-tag">
  <dt><b>@include</b> <i>path</i></dt>
  <dd>Include the contents of another file, specified via its full path. If the
      specified file does not exist, an error is produced. The <i>path</i> is
      subject to pre-load variable substitution (see <b>VARIABLE
      SUBSTITUTION</b>). It is resolved relative to the path of the service
      description file or fragment containing the directive.</dd>
  <dt><b>@include-opt</b> <i>path</i></dt>
  <dd>As for <b>@include</b>, but produces no error if the named file does not
      exist.</dd>
  <dt><b>@meta</b> <i>sub-command</i></dt>
  <dd>Introduces information (about a service) that is not used by
      <b>dinit</b>(8) but that may be used or processed by other tools. The
      following sub-command is supported by <b>dinitctl</b>(8):</dd>
</dl>
<div class="Bd-indent">
<dl class="Bl-tag">
  <dt><b>@meta enable-via</b><b> </b><i>service-name</i></dt>
  <dd>Specifies the default service that this service should be added as a
      dependency of in order to &quot;enable&quot; it (as per the <b>dinitctl
      enable</b> command).</dd>
</dl>
</div>
</section>
</section>
<section class="Sh">
<h1 class="Sh" id="EXAMPLES"><a class="permalink" href="#EXAMPLES">EXAMPLES</a></h1>
<p class="Pp">Here is an example service description for the <b>mysql</b>
    database server. It has a dependency on the <b>rcboot</b> service (not
    shown) which is expected to have set up the system to a level suitable for
    basic operation.</p>
<p class="Pp"></p>
<div class="Bd-indent">
<pre>
<span class="Li"># mysqld service</span>
<span class="Li">type = process</span>
<span class="Li">command = /usr/bin/mysqld --user=mysql</span>
<span class="Li">logfile = /var/log/mysqld.log</span>
<span class="Li">smooth-recovery = true</span>
<span class="Li">restart = false</span>
<span class="Li">depends-on: rcboot # Basic system services must be ready</span>
</pre>
</div>
<pre></pre>
<p class="Pp">Here is an examples for a filesystem check &quot;service&quot;,
    run by a script (<i>/etc/dinit.d/scripts/rootfscheck.sh</i>). The script may
    need to reboot the system, but the control socket may not have been created,
    so it uses the <b>pass-cs-fd</b> option to allow the <b>reboot</b> command
    to issue control commands to Dinit. It runs on the console, so that output
    is visible and the process can be interrupted using control-C, in which case
    the check is skipped but dependent services continue to start.</p>
<p class="Pp"></p>
<div class="Bd-indent">
<pre>
<span class="Li"># rootfscheck service</span>
<span class="Li">type = scripted</span>
<span class="Li">command = /etc/dinit.d/scripts/rootfscheck.sh</span>
<span class="Li">restart = false</span>
<span class="Li">options: starts-on-console pass-cs-fd</span>
<span class="Li">options: start-interruptible skippable</span>
<span class="Li">depends-on: early-filesystems  # /proc and /dev</span>
<span class="Li">depends-on: device-node-daemon</span>
</pre>
</div>
<p class="Pp">More examples are provided with the Dinit distribution.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="AUTHOR"><a class="permalink" href="#AUTHOR">AUTHOR</a></h1>
<p class="Pp">Dinit, and this manual, were written by Davin McCall.</p>
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">November 2025</td>
    <td class="foot-os">Dinit 0.20.0</td>
  </tr>
</table>
</body>
</html>