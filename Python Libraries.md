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

The command line options set in this manner are all added to the `options` under a namespace matching the name of the task. So you would be able to access the options at options.foo_task.baroption
