At least the following requirements are necessary to run phpcrawl (v 0.8) in basic single-process-mode:
* PHP 5.2.1 or later version
* PHP with [OpenSSL-support](http://php.net/manual/en/book.openssl.php) for SSL-connections (https).
* Not necessary for http-connects.

In order to run phpcrawl in multi-process-mode, some additional requirements are needed:

* The multi-process mode only works on unix-based systems (linux)
* Scripts using the crawler in multi-process-mode have to be run from the commandline (PHP cli)
* The [PCNTL-extension](http://php.net/manual/en/pcntl.installation.php) for php (process control) has to be installed and activated.
* The [SEMAPHORE-extension](http://php.net/manual/en/sem.installation.php) for php has to be installed and activated.
* The [POSIX-extension](http://de.php.net/manual/en/posix.installation.php) for php has to be installed and activated.
* The [PDO-extension](http://de2.php.net/manual/en/pdo.installation.php) together with the SQLite-driver (PDO_SQLITE) has to be installed and activated.