**Escaping input and passed parameters**
Whenever you are taking input, either to pass along to the command line or just to another function, it is smart to escape that input so as to keep the intentions of the input clear.

For example: If you have a function, `run()`, that passes along a list of strings to be run on the command line, you could take the input in two different ways:

```
filename = 'my new file'
run('touch {}.py'.format(filename))
```

```
filename = 'my new file'
run(['touch', filename + '.py'])
```

The first one here may end up running: `touch my new filename.py`, accidentally creating three new files, whereas the second one is both cleaner and more intentional, running the following command instead: `touch 'my new filename.py'`

**If it could be dangerous, don't make it default**
When making functionality that could be destructive or dangerous, force the user to explicitly call the dangerous part and make the default functionality as non-dangerous as possible.

As a general rule of thumb, you should assume that the user of your code have no idea what *they* are doing, nor what the code is going to do. Therefor, build in the child safety locks to force the users of your code to be explicit when dealing with potentially dangerous changes.
