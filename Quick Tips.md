**Escaping Input and Passed Parameters**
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
