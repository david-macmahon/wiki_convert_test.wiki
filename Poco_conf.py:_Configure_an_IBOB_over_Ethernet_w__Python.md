import telnetlib

import time

t = telnetlib.Telnet('169.254.128.5') \#ibob address fd =
open('parspecTofu.txt') \#file with configuration commands

for line in
fd.readlines():

`   if not line.startswith('#'): # don't process lines that start with a pound sign`
`       t.write(line)`
`       print "Writing:", line`
`       time.sleep(1)`

t.close() fd.close()

1.  Save this, and run it (replacing filename.py for the real filename):

2.  python filename.py

3.