In addition to any known issues outlined here, please review the [GitHub Issues](https://github.com/vmstan/gravity-sync/issues) page for real time user submitted bugs, enhancements or active/past discussions.

### Updater Issues

If the built in updater doesn't function as expected, you can manually run the git commands that operate under the covers.

```bash
git fetch --all
git reset --hard origin/master
```

If your code is still not updating after this, reinstallation is suggested rather than spending all your time troubleshooting `git` commands.

### sudo: no tty present

If you get the error `sudo: a terminal is required to read the password` or `sudo: no tty present and no askpass program specified` during your execution, make sure you have [implemented passwordless sudo](https://linuxize.com/post/how-to-run-sudo-command-without-password/), as defined in the system requirements, for the user accounts on both the local and remote systems.

### unrecognized option: preserve-status

Some minimalist Linux distributions (such as Alpine Linux) use an older version of Busybox, which misses the `--preserve-status` option on the `timeout` command. You can either update to a newer version of Busybox, or you can install the `coreutils` package in Alpine Linux, which includes a version of `timeout` which has `--preserve-status` implemented.