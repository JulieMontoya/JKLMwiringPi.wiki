You need to have WiringPi installed and working.

You also need the Perl module Inline::C which you can get from CPAN.

Copy JKLMwiringPi.pm to the folder where your Perl script is located.

Then, the first time you run a script which `use`s the module, it will take awhile to compile the module; so your script will not start straight away.  This won't happen again on subsequent runs, until you copy in a new version of the .pm file.



_TODO:  Re-image up a pristine micro-SD card, and determine exactly what needs installing to make this work._