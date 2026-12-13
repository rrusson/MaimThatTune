# MaimThatTune
**A simple music guessing game built with React and some C#.**

![MaimThatTune](MaimThatTune.jpg)

## Features
- Randomly picks a song from a folder tree (set root folder in .config)
- Guess the song or artist--or try another track
- "Close enough" guess matching
- Some UI motion to enhance visual interest

## Server error logs
- The server writes error and critical logs to `C:\inetpub\logs\AppLogs\MaimThatTuneErrors.log` by default, including timestamps and exception details when available. Set `ErrorLogPath` through ASP.NET Core configuration or the `ErrorLogPath` environment variable to use another path. Existing logging level settings still apply.
- Files roll at 10 MiB and the most recent 10 files are retained. The application identity needs permission to create, write, and delete files in the log directory. Restrict access to that directory because exception messages and stack traces can contain sensitive information. File sink failures are reported to standard error; configure the host to capture it and monitor it alongside disk space and log retention.
