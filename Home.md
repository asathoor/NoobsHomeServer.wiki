# The NoobsHomeServer Wiki

Notes from de development process.

## Apaches does not use index.php

Problem: Apache does not use *index.php* as the starting point.

Solution: 

~~~~

  cd /etc/apache2/mods-available 

  nano dir.conf

  DirectoryIndex index.php

~~~~

## Static IP address

After this I gave the Pi a static IP address.