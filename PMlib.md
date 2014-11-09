This Performance Monitor library records arithmetic performance of a user code during its execution and reports the summary. The PMlib is able to use for both serial and parallel environments including hybrid(OpenMP & MPI) code.

Contributors
------------
- Kenji    Ono
- Soichiro Suzuki
- Kazunori Mikami

Copyright
---------
- Copyright (c) 2010-2011 VCAD System Research Program, RIKEN.
All rights reserved.

- Copyright (c) 2012-2014 Advanced Institute for Computational Science, RIKEN.
All rights reserved.


License
-------
BSD (2-clause) License  http://en.wikipedia.org/wiki/BSD_licenses


Software Requirement
--------------------
* MPI library

Release
-------
- Version 3.0.1  `2014-11-09`
 - Change API to manage the measurement section from integer number to string label.

- Version 2.1.4  `2014-07-29`
 - add compiler and linker option for K/fx

- Version 2.1.3  `2014-05-22`
 - add example/Makefile_hand for fx10 and intel.

- Version 2.1.2  `2014-05-16`
 - Compilation on both login nodes and compute nodes on K/FX10.

- Version 2.1.0  `2014-05-03`
 - PAPI interface was adopted.

- Version 2.0.3  `2014-03-28`
 - change print string from 'Flat MPI' to 'FlatMPI'

- Version 2.0.2  `2014-03-08`
 - introduce mpi_stub.h and generate both serial and mpi version

- Version 2.0.1  `2014-03-04`
 - change output format for pm-config --version

- Version 2.0.0  `2014-02-11`
 - add CC compiler wrapper script for NERSC Hopper

- Version 1.9.9  `2013-11-02`
 - cleanup configure.ac

- Version 1.9.8  `2013-10-02`
 - include mpi.h before stdio.h to suppress error message #error "SEEK_SET is #defined but must not be for the C++ binding of MPI"

- Version 1.9.7  `2013-07-20`
 - Introduce Version.h and getVersionInfo()

- Version 1.9.6 `2013-07-15`
 - Update Makefile.am

- Version 1.9.5 `2013-07-09`
 - change implementation of make depend
 - use depend.inc file in Makefile_hand
 - update style of ChangeLog and NEWS
 - remove tp-uname
 - change policy; pm-config --cflags/--libs give only PMlib's option

- Version 1.9.4 `2013-07-04`
 - Add printVersion for 3 digit

- Version 1.9.3  `2013-06-27`
 - Modify pm-config.in

- Version 1.9.2  `2013-06-26`
 - Modify configure options of MPI.

- Version 1.9.1 `2013-06-25`
 - Modify configure.ac so that user is able to install on K/FX10 using cross compiler.

- Version 1.9     `2013-06-14`
 - autotools version

* Version 1.8     `2013-06-13`
 * Change install policy

* Version 1.7     `2013-05-08`
 * Split make_setting file

* Version 1.6     `2013-04-13`
 * Change make procedure
 * add LICENSE

* Version 1.5     `2012-12-05`
 * Change make procedure
 * Bug fix for in case of m_time_av is 0.0