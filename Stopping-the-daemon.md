Because we need the DeeFuzzer to be a very stable streaming process with multiple channel management,
the multi-threaded implementation of deefuzzer instances avoids shutting down the process with a CTRL+C.
You have to kill them manually, after a CTRL+Z, making this:

```
    pkill -9 deefuzzer
```
or, more specificially::

```
    pkill -9 -f "deefuzzer example/deefuzzer.yaml"
```
