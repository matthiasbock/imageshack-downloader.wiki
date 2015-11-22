Plan
====

 * retrieve a login cookie and store it in memcached
 * retrieve image list (on request) and store it in memcached
 * assume exclusive account access
 * retrieve image details (on request) and store them in memcached
 * serve info from memcached
 * paste new: upload jpg,png... deny other file types
 * write existing file: delete existing file and upload new
 * delete file

Functions
=========

 * [login]
 * [get picture list]
 * [get tag list]
 * [get album list]
 * [get album content]
 * [create album]

FUSE
====

 * http://fuse.sourceforge.net/
 * https://sourceforge.net/apps/mediawiki/fuse/index.php?title=FUSE_Python_tutorial
 * http://search.cpan.org/~dpavlin/Fuse-0.14/Fuse.pm#Fuse%3A%3Amain

memcached
=========

 * http://memcached.org/
 * http://de.wikipedia.org/wiki/Memcached
 * http://pypi.python.org/pypi/python-memcached

License
=======
GNU GPL v.2