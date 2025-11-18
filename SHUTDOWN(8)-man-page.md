<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
</head>
<body>
<table class="head">
  <tr>
    <td class="head-ltitle">SHUTDOWN(8)</td>
    <td class="head-vol">Dinit - service management system</td>
    <td class="head-rtitle">SHUTDOWN(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp">shutdown, halt, poweroff, reboot, soft-reboot - system
  shutdown</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<p class="Pp"><b>shutdown</b> [<b>-r</b>|<b>-h</b>|<b>-p</b>|<b>-s</b>]
    [<b>--use-passed-cfd</b>] [<b>--system</b>]
  <br/>
  <b>halt</b> [<i>options...</i>]
  <br/>
  <b>poweroff</b> [<i>options...</i>]
  <br/>
  <b>reboot</b> [<i>options...</i>]
  <br/>
  <b>soft-reboot</b> [<i>options...</i>]</p>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">This manual page is for the shutdown utility included with the
    <b>Dinit</b> service manager package. See <b>dinit</b>(8).</p>
<p class="Pp">The <b>shutdown</b>, <b>reboot</b>, <b>soft-reboot</b>,
    <b>poweroff</b> and <b>halt</b> commands can be used to instruct the service
    manager daemon to perform a service rollback and then to shutdown the
    system. They can also perform shutdown directly, without service
  rollback.</p>
<p class="Pp">Note that for consistency with other packages &quot;halt&quot; and
    &quot;poweroff&quot; aliases are provided, however they have no special
    significance. The default action is to power down the system if called as
    any of &quot;shutdown&quot;, &quot;halt&quot;, or &quot;poweroff&quot;.</p>
<p class="Pp">Some features are available only on certain operating systems (and
    require kernel support).</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="help"><a class="permalink" href="#help"><b>--help</b></a></dt>
  <dd>Display brief help text and then exit.</dd>
  <dt id="r"><a class="permalink" href="#r"><b>-r</b></a></dt>
  <dd>Request a shutdown followed by restart. This is the default if executed as
      <b>reboot</b>.</dd>
  <dt id="k"><a class="permalink" href="#k"><b>-k</b></a></dt>
  <dd>Shutdown the system and boot directly into a new kernel, without firmware
      reinitialisation. A suitable kernel image must be loaded first; see
      <b>kexec</b>(8).</dd>
  <dt id="s"><a class="permalink" href="#s"><b>-s</b></a></dt>
  <dd>Restart the service manager and all user-space services without restarting
      the system. This is the default if executed as <b>soft-reboot</b>.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The current boot-time options will be passed on to the restarted dinit and
      remain in effect (note that system recovery options, for example, may
      re-initiate the recovery process). Services must be suitably configured in
      order for this option to be useful; using this option in environments
      where it is not specifically supported is not recommended.</dd>
</dl>
<dl class="Bl-tag">
  <dt id="h"><a class="permalink" href="#h"><b>-h</b></a></dt>
  <dd>Shutdown and then halt the system (without powering down).</dd>
  <dt id="p"><a class="permalink" href="#p"><b>-p</b></a></dt>
  <dd>Shutdown and then power down the system. This is the default unless
      executed as <b>reboot</b> or <b>soft-reboot</b>.</dd>
  <dt id="use"><a class="permalink" href="#use"><b>--use-passed-cfd</b></a></dt>
  <dd>Instead of attempting to open a socket connection to the service daemon,
      use a pre-opened connection that has been passed to the process from its
      parent via an open file descriptor. The file descriptor with the
      connection is identified by the contents of the DINIT_CS_FD environment
      variable.</dd>
  <dt id="system"><a class="permalink" href="#system"><b>--system</b></a></dt>
  <dd>Shut down directly, instead of by issuing a command to the service
      manager. Use of this option should be avoided, but it may allow performing
      a clean shutdown in case the service manager has stopped responding.</dd>
</dl>
<dl class="Bl-tag">
  <dt></dt>
  <dd>The service manager may invoke <b>shutdown</b> with this option in order
      to perform system shutdown after it has rolled back services.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SHUTDOWN_HOOKS"><a class="permalink" href="#SHUTDOWN_HOOKS">SHUTDOWN
  HOOKS</a></h1>
<p class="Pp">To allow for special shutdown actions, if an executable file
    exists at any of the following locations, it will be executed before the
    system is shut down but after terminating all other processes:</p>
<div class="Bd-indent">
<ul class="Bl-bullet">
  <li>/etc/dinit/shutdown-hook</li>
  <li>/lib/dinit/shutdown-hook</li>
</ul>
</div>
<p class="Pp">Only the first existing executable file from the above list will
    be executed. The first location is intended to allow customisation by the
    system administrator (and should usually be a script which on completion
    executes the 2nd shutdown hook, if present). The 2nd location is intended
    for distribution control. The script will be passed a single argument, one
    of &quot;poweroff&quot;, &quot;halt&quot;, &quot;reboot&quot; or
    &quot;soft&quot; depending on the shutdown type (for kexec, if supported,
    the argument will be &quot;reboot&quot;, as for a regular reboot).</p>
<p class="Pp">If found and successfully executed, the shutdown hook should
    perform any special shutdown actions that depend on all processes being
    terminated. If the shutdown hook cleanly unmounts (or remounts as read-only)
    all file systems including the root file system, it should exit with status
    0 (success), which will prevent <b>shutdown</b> from attempting to unmount
    file systems itself. If it does not unmount file systems, the script should
    exit with a status other than 0.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><b>dinit</b>(8), <b>dinitctl</b>(8)</p>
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