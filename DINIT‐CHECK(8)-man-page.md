<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
</head>
<body>
<table class="head">
  <tr>
    <td class="head-ltitle">DINIT-CHECK(8)</td>
    <td class="head-vol">Dinit - service management system</td>
    <td class="head-rtitle">DINIT-CHECK(8)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp">dinit-check - check service configuration</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<p class="Pp HP"><b>dinit-check</b> [<b>-d</b>|<b>--services-dir</b> <i>dir</i>]
    [<i>service-name</i>...]</p>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">The <b>dinit-check</b> utility checks the service configuration
    for <b>Dinit</b> services (see <b>dinit</b>(8)), and reports any errors it
    finds. This allows for finding errors before they can cause a service to
    fail to load during system operation.</p>
<p class="Pp">Errors reported by <b>dinit-check</b> include:</p>
<ul class="Bl-bullet">
  <li>Syntax errors</li>
  <li>Invalid parameter values</li>
  <li>Service dependency cycles</li>
</ul>
<p class="Pp">Unless altered by options specified on the command line, this
    utility uses the same search paths (for service description files) as
    <b>dinit</b>.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="OPTIONS"><a class="permalink" href="#OPTIONS">OPTIONS</a></h1>
<dl class="Bl-tag">
  <dt id="d"><a class="permalink" href="#d"><b>-d</b> <i>dir</i>,
    <b>--services-dir</b> <i>dir</i></a></dt>
  <dd>Specifies <i>dir</i> as the directory containing service description files
      (can be given multiple times to specify multiple service directories).
      Default directories are not searched for services when this option is
      provided. See <b>dinit</b>(8) for defaults.</dd>
  <dt id="n"><a class="permalink" href="#n"><b>-n</b>, <b>--online</b></a></dt>
  <dd>Operate in &quot;online&quot; mode; contact a running instance of
      <b>dinit</b> to obtain the service directories and environment variables
      (used for substitution in service setting values). The
      <b>--services-dir</b> (<b>-d</b>) and <b>--env-file</b> (<b>-e</b>)
      options will be ignored.</dd>
  <dt id="s"><a class="permalink" href="#s"><b>-s</b>, <b>--system</b></a></dt>
  <dd>Use defaults for a system instance. This affects default service
      directories, environment file, and (when in online mode) control socket
      path. It is the default when run as the root user.</dd>
  <dt id="u"><a class="permalink" href="#u"><b>-u</b>, <b>--user</b></a></dt>
  <dd>Use defaults for a user instance. This affects default service
      directories, environment file, and (when in online mode) control socket
      path. It is the default when not run as the root user.</dd>
  <dt id="socket"><a class="permalink" href="#socket"><b>--socket-path</b>
    <i>socket-path</i>, <b>-p</b> <i>socket-path</i></a></dt>
  <dd>Specify the path to the socket used for communicating with the service
      manager daemon. When not specified, the value from the
      <b>DINIT_SOCKET_PATH</b> environment variable is used, with the default
      path (as documented for <b>dinit</b>(8)) used if the variable is unset.
      This option is ignored unless <b>--online</b> (<b>-n</b>) is also
      specified.</dd>
  <dt id="e"><a class="permalink" href="#e"><b>-e</b> <i>file</i>,
    <b>--env-file</b> <i>file</i></a></dt>
  <dd>Read supplementary environment from <i>file</i>, which should be in the
      format used by <b>dinit</b>(8). If not specified, the default is as for
      <b>dinit</b>(8). This setting is not used when <b>--online</b> (<b>-n</b>)
      is specified.</dd>
  <dt id="help"><a class="permalink" href="#help"><b>--help</b></a></dt>
  <dd>Display brief help text and then exit.</dd>
  <dt id="service_name"><a class="permalink" href="#service_name"><i>service-name</i></a></dt>
  <dd>Specifies the name of a service that should be checked (along with its
      dependencies). If none are specified, defaults to <i>boot</i> (which
      requires that a suitable service description for the <i>boot</i> service
      exists).</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="NOTES"><a class="permalink" href="#NOTES">NOTES</a></h1>
<p class="Pp">For service properties that are subject to environment variable
    substitution, including <b>socket-listen</b>, <b>logfile</b>,
    <b>env-file</b>, <b>working-dir</b> and <b>pid-file</b>, the substitution
    may have a different result when performed by <b>dinit-check</b> than when
    performed by <b>dinit</b> if the two processes have a different environment.
    For this reason <b>dinit-check</b> will issue a warning whenever
    substitution is used, unless run in &quot;online&quot; mode (<b>--online</b>
    or <b>-n</b>), in which case environment variable values are obtained from
    the running instance of <b>dinit</b>.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><b>dinit</b>(8), <b>dinit-service</b>(5).</p>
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