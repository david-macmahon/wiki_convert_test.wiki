Netcat only supports delay intervals in seconds (via the -i option) by
default. An absurdly ugly hack to enable microsecond delays can be
accomplished by changing line 729 in core.c (Netcat version 0.7.1):

``` c
delayer.tv_sec = opt_interval;
```

to:

``` c
delayer.tv_usec = opt_interval;
```

and recompiling. After making this change, the argument to the -i option
will be interpreted in microseconds.