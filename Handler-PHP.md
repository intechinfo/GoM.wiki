## Use case

If you work with a PHP project, our analyzer will detect the configuration file called "composer.json".
It will search required dependencies and dev required dependencies.

## Methods 

IProjectHandler Sniff()

Will look for any config file and return a specific (here, a PHP handler) handler who will continue the sniffing work.

IProject Read()

After sniffing, our reader will parse the config file and build a project (as a conceptual way) with targets if exists and dependencies.
 
