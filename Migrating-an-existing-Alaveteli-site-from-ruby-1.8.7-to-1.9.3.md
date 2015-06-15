## Upgrading from ruby 1.8.7 to 1.9.3

If you’re already running Alaveteli under ruby 1.8.7, it’s a good idea to upgrade to release 0.22 before you switch to running under a later version of ruby (we currently support 1.9.3 and 2.0.0). A big difference between ruby 1.8.7 and 1.9.3 is the difference in handling string encodings. Alaveteli version 0.22 resolves a number of bugs related to this. 