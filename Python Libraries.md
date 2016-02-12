### Paver
http://paver.github.io/paver/

##### Command Line Arguments
Documentation: https://paver.github.io/paver/pavement.html#command-line-arguments

Paver gives two options for cli arguments. You can either use its own built-in version, or a version based off of the Standard Library's [optparse](https://docs.python.org/3.4/library/optparse.html).

To use the `optparse` version you wrap the options in the `make_option` command. Example:

```
from paver.easy import *
from optparse import make_option

@task
@cmdopts([
    make_option("-b", "--baroption", help="This is the help message!")
])
def foo_task(options):
    pass
```

The command line options set in this manner are all added to the `options` under a namespace matching the name of the task. So for the above example, you would be able to access the options at `options.foo_task.baroption`.

##### Undocumented Features / Functions:

```
def sh(command, capture=False, ignore_error=False, cwd=None, env=None):
```
- Runs an external command.
- If capture is True, the output of the
    command will be captured and returned as a string.  
- If the command
    has a non-zero return code raise a BuildFailure.
  - You can pass
    ignore_error=True to allow non-zero return codes to be allowed to
    pass silently, silently into the night.  
- If you pass cwd='some/path'
    paver will chdir to 'some/path' before executing the command.
- If the dry_run option is True, the command will not actually be run.
- env is a dictionary of environment variables.
  - Refer to subprocess.Popen's
    documentation for further information on this."""

**Messaging:**
```
    def error(message, *args):
        """Displays an error message to the user."""
        tasks.environment.error(message, *args)
```
```
    def info(message, *args):
        """Displays a message to the user. If the quiet option is specified, the
        message will not be displayed."""
        tasks.environment.info(message, *args)
```
```
    def debug(message, *args):
        """Displays a message to the user, but only if the verbose flag is
        set."""
        tasks.environment.debug(message, *args)
```
