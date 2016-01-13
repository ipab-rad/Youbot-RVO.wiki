Make sure that the hokuyo_node will be able to access the Hokuyo laser scanner.

Start by listing the permissions of the Hokuyo:

> ls -l /dev/ttyACM0

You will see something similar to:

> crw-rw-XX- 1 root dialout 166, 0 2009-10-27 14:18 /dev/ttyACM0

If XX is rw: the laser is configured properly.

If XX is --: the laser is not configured properly and you need to:

> sudo chmod a+rw /dev/ttyACM0

http://www.youbot-store.com/wiki/index.php?title=Use_the_Hokuyo_Laser_Range_Finder&hmswSSOID=7477aa5fa6edda214b178abc77280f78dbd46b5d