<table border="0">
  <tr>
    <td>
      <!-- VERSION -->v6.05.26<br>
      <!-- DATE -->27-May-2026<br>
      macOS / Linux / Windows<br>
      <a href="https://landenlabs.com">Home</a>
    </td>
    <td>
      <a href="https://landenlabs.com">
        <img src="screens/landen_labs_300.webp" width="300" alt="LanDen Labs">
      </a>
    </td>
  </tr>
</table>

# llwxjson
### Parse weather JSON, convert absolute times to be relative to now, and emit JSON.

[![Build status](https://github.com/landenlabs/llwxjson/actions/workflows/build.yml/badge.svg)](https://github.com/landenlabs/llwxjson/actions/workflows/build.yml)

### Builds
* OSX (M3)     Provided Xcode project (`llwxjson.xcodeproj`)
* Windows/DOS  Provided Visual Studio solution (`llwxjson-ms/`)
* Linux        Provided `makefile` under `llwxjson/`

### Visit home website
[https://landenlabs.com](https://landenlabs.com)

### Description

C++ v17 command line tool that reads a weather forecast JSON file, rewrites
absolute timestamps so they are expressed relative to the current time, and
writes the resulting JSON to standard output. The tool is suitable for use
either as a plain command line utility or as a CGI program behind an HTTPD
server.

Two input modes are supported:

* Pass the path to the JSON file as a command line argument.
* Pass the path via the `QUERY_STRING` environment variable (CGI bin style).
  When invoked through CGI the tool prefixes the output with the
  `Content-type: text/json` header; this can be suppressed with `-noHttpPrefix`.

Typical usage:
<pre>
llwxjson wxjson.json
llwxjson -dump wxjson.json
llwxjson -noHttpPrefix wxjson.json
setenv QUERY_STRING site=/path/wxjson.json ; llwxjson
</pre>

### For internal use only.

### Help Banner:
<pre>
llwxjson  Dennis Lang <!-- VERSION -->v6.05.26

Des: Make weather times relative to now
Use: llwxjson [options] file

 Options:
   -dump         ; Only dump parsed json
   -noHttpPrefix ; Disable http content-type output
   -verbose
   -test

 or pass filename using environment variable QUERY_STRING
   setenv QUERY_STRING /path/wxjson.json
</pre>
[Top](#top)

### Install on Windows (signed release)

Download `llwxjson-<version>-x64.zip` from the [release](https://github.com/landenlabs/llwxjson/releases),
unblock it, extract it, and run `powershell -ExecutionPolicy Bypass -File .\install-msix.ps1`.
`llwxjson.exe` and its MSIX package are signed with a self-signed `CN=LanDen Labs` certificate, which
the script trusts with one UAC prompt. The package puts the `llwxjson` command on your PATH.
`uninstall-msix.ps1` removes it again. See [how-to-install.md](how-to-install.md);
`scripts\build-dist.ps1` builds the signed zip locally.
