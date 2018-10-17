This is the project page for the CSDP project of COIN-OR.  

CSDP is a library of routines that implements a predictor corrector variant of the semidefinite programming algorithm of Helmberg, Rendl, Vanderbei, and Wolkowicz. The main advantages of this code are that it is written to be used as a callable subroutine, it is written in C for efficiency, the code runs in parallel on shared memory multi-processor systems, and it makes effective use of sparsity in the constraint matrices.  CSDP has been compiled on many different systems.  The code should work on any system with an ANSI C Compiler and BLAS/LAPACK libraries. 

Detailed descriptions of CSDP and its parallel version can be found in the following papers.  
 
 * B. Borchers.  [CSDP, A C Library For Semidefinite Programming.](http://dx.doi.org/10.1080/10556789908805765)  Optimization Methods and Software 11(1):613-623, 1999.  [Preprint](http://euler.nmt.edu/~brian/csdppaper.pdf)

 * B. Borchers.  [CSDP 2.3 User's Guide](http://dx.doi.org/10.1080/10556789908805764) Optimization Methods and Software 11(1):597-611, 1999.  [Preprint](http://euler.nmt.edu/~brian/csdpuser23.pdf) 

 * B. Borchers and J. G. Young.  [Implementation of a primal-dual method of a primal-dual method for SDP on a shared memory parallel architecture](http://dx.doi.org/10.1007/s10589-007-9030-3) Computational Optimization and Applications 37(3):355-369, 2007.  [Preprint](http://euler.nmt.edu/~brian/csdpparimp.pdf)

CSDP has been used as an SDP solver within a number of other research projects.  A 
[list of publication which CSDP has been used](https://github.com/coin-or/Csdp/wiki/Publications-in-Which-CSDP-Has-Been-Used) is available.  

The [SDPLIB](http://euler.nmt.edu/~brian/sdplib/) collection of test problems in semidefinite programming can be used to test your installation of CSDP.

The current version of the [CSDP User's Guide](https://projects.coin-or.org/Csdp/attachment/wiki/WikiStart/csdpuser.pdf) is also available.
  
The most recent stable version of CSDP is 6.2.0.  Precompiled binary version of CSDP for Windows and Linux are available:

 * [CSDP 6.2.0 for 64 bit Windows 7, 8, 10](https://github.com/coin-or/Csdp/files/2485584/csdp6.2.0win64.zip)

 * [CSDP 6.2.0 for x86_64 Linux](https://github.com/coin-or/Csdp/releases/download/releases%2F6.2.0/csdp6.2.0linuxx86_64.tgz) 

Please contact the author, [borchers@nmt.edu](mailto:borchers@nmt.edu), if you need a binary version for some other computer architecture/OS.

You can obtain a copy of the source code of version 6.2.0 by downloading a 
[compressed tar archive](https://github.com/coin-or/Csdp/archive/releases/6.2.0.tar.gz)
Instructions for building and installing CSDP can be found in the INSTALL file in the top-level Csdp directory.  

If you want to access the most recent development version of CSDP, then you can obtain a copy by first installing the subversion tools on your system and then using the svn command:
 
```
git https://github.com/coin-or/Csdp.git
```

CSDP depends on high-performance BLAS and LAPACK libraries.  I've written a [blog posting about how use BLAS and LAPACK on Linux](http://brian-borchers.blogspot.com/2017/06/using-blas-and-lapack-on-linux.html)
https://github.com/coin-or/Csdp.git
Associated with the project is the [http://list.coin-or.org/mailman/listinfo/csdp CSDP mailing list]
for general discussion of CSDP and the 
[http://list.coin-or.org/mailman/listinfo/csdp-tickets CSDP tickets mailing list] for tracking bug reports.
If you would like to submit a ticket, you must first [https://projects.coin-or.org/Csdp/register register with TRAC].  

If you have questions about this web site or the code, please contact the [author](mailto:borchers@nmt.edu author).

Several software packages have built on CSDP or interfaced CSDP to other programming languages:

Ivan D. Ivanov at TU Delft has also modified an earlier version of CSDP for use on a distributed memory system.  His version of CSDP is available at [http://lyrawww.uvt.nl/~edeklerk/PCSDP/]http://lyrawww.uvt.nl/~edeklerk/PCSDP/).

Hector Corrada Bravo has developed [an interface between R and CSDP](http://cran.r-project.org/web/packages/Rcsdp/index.html an interface between R and CSDP).

Benjamin Kern is developing a [Python interface to CSDP](http://ifatwww.et.uni-magdeburg.de/syst/about_us/people/kern/index.shtml).

Benoit Legat and Elias Kuthe have developed [A Julia interface to CSDP](http://github.com/JuliaOpt/CSDP.jl).

