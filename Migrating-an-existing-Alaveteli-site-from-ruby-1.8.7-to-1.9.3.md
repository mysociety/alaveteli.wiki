## Upgrading to Alaveteli version 0.22

If you’re already running Alaveteli under ruby 1.8.7, it’s a good idea to upgrade to release 0.22 before you switch to running under a later version of ruby (we currently support 1.9.3 and 2.0.0). A big difference between ruby 1.8.7 and 1.9.3 is the difference in handling string encodings. Alaveteli version 0.22 resolves a number of bugs related to this. 

##Switching ruby version 

If you’re running on debian, https://wiki.debian.org/Ruby contains some information about selecting the default Ruby interpreter system-wide, or on a per-user basis. One advantage of setting the ruby version on a per-user basis is that you can run the script to detect poorly encoded data under your new ruby version _before_ upgrading your alaveteli install.

On Ubuntu Precise, you can switch the default ruby version for the system from 1.8.7 to 1.9.3 with 

`sudo update-alternatives --set ruby /usr/bin/ruby1.9.1`

At mySociety, we set the ruby version per user for the Alaveteli installs that we host using rbenv. The default `.profile` file for users on our system sources a `.profile.rbenv` file if one exists. The `.profile.rbenv` file initializes rbenv. Our deployment scripts add an `.rbenv-version` file to the alaveteli directory of the site, specifying the ruby version we want it to run under. At the top of each Alaveteli crontab and daemon file, we insert a line prepending the users’ rbenv shims to the users' `PATH` variable.  

TODO how to get right ruby version for mailin and handlemail under rbenv.

TODO how to switch ruby version on Ubuntu 

##Cleaning up any badly-encoded data

One of the big differences between ruby 1.8.7 and 1.9.3 is in the handling of character encodings. You can read more about this in http://yehudakatz.com/2010/05/05/ruby-1-9-encodings-a-primer-and-the-solution-for-rails/.

TODO what to do about each of the issues in the rake task e.g. ideas about how to clean up. More detail on how to run the script.

Note: if you first installed Alaveteli at version 0.19 or later, your database should be `UTF-8` by default, so you shouldn't have any badly encoded existing data in the database.