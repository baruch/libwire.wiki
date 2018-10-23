Assorted coroutine, fibers and green thread libraries and resources

## Libraries

* Low Level
  * [libcoro](http://software.schmorp.de/pkg/libcoro.html) -- very low level, just does the coroutine switching, cross-platform
  * [fcontext](https://github.com/reginaldl/fcontext) -- x86_64 only
  * [Cthreads](https://github.com/Peaker/cthreads) -- Very efficient, x86_64 and x86_32 only
  * [libcoroutine](https://github.com/sos22/libcoroutine) -- A different libcoroutine, with variadic function calls
* Coroutines
  * [libconcurrent](https://github.com/sharow/libconcurrent) & [libconcurrent homepage](http://code.google.com/p/libconcurrent/)
  * [Portable Coroutine Library (PCL)](http://xmailserver.org/libpcl.html)
  * [libconcurrency](http://code.google.com/p/libconcurrency/)
  * [libcoroutine](http://dekorte.com/projects/opensource/libcoroutine/index.html)
  * [libco](http://byuu.org/programming/libco/)
  * [libaco](https://github.com/hnes/libaco) -- A blazing fast and lightweight C asymmetric coroutine library (also with a detailed math proof).
* Fibers/Green-Threads
  * [libtask](https://code.google.com/p/libtask/)
  * [State Threads](http://state-threads.sourceforge.net/index.html)
  * [GNU Pth](http://www.gnu.org/software/pth/)
  * [RIBS](https://github.com/Adaptv/ribs2) -- Robust Infrastructure for Backend Systems
  * [threads.c](http://homepage.cs.uiowa.edu/~jones/opsys/threads) (at the bottom of the page)
  * [Protothreads](http://dunkels.com/adam/pt/)
  * [libfiber](http://www.rkeene.org/projects/info/wiki/22)
  * [libevfibers](http://olkhovskiy.me/libevfibers/) -- based on libcoro and libev
  * [lthread](https://github.com/halayli/lthread)
  * [fiber-framework](https://code.google.com/p/fiber-framework/)
  * [rinoo](https://github.com/reginaldl/librinoo)
  * [cgreenlet](https://github.com/geertj/cgreenlet)
  * [millc](https://github.com/sustrik/mill) -- Preprocessor that adds GoLang-like syntactic sugar to writing of user-space-threads
  * [Continuation Passing C](https://github.com/kerneis/cpc) - language based on C with tree transformation approach.
  * [qthreads](https://github.com/Qthreads/qthreads) - lightweight locality-aware user-level threading runtime with multiple green-thread schedulers, including an M:N one with work stealing

## Unsorted
 * https://github.com/mikewei/micoro
 * https://github.com/Zewo/libvenice
 * https://github.com/geofft/vireo

## Resources

* [Revisiting Coroutines](http://dl.acm.org/authorize?155562) by Ana Lucia de Moura and Roberto Ierusalimschy -- an expansive discussion of different coroutines and their classification and uses
* [Coroutine (Wikipedia)](http://en.wikipedia.org/wiki/Coroutine)
* [Fiber (Wikipedia)](http://en.wikipedia.org/wiki/Fiber_%28computer_science%29)
* [Green Threads (Wikipedia)](http://en.wikipedia.org/wiki/Green_threads)
* ["minimal user-level thread package"](http://www.cs.uiowa.edu/~jones/opsys/threads/)
* [Coroutines in C](http://www.chiark.greenend.org.uk/~sgtatham/coroutines.html) by Simon Tatham
* [Coroutines in C Redux](http://higherlogics.blogspot.co.il/2008/07/coroutines-in-c-redux.html)
* [A Minimal User-Level Thread Package](http://homepage.cs.uiowa.edu/~jones/opsys/threads/) by Douglas W. Jones
* [Cooperative Task Management](http://research.microsoft.com/%7Eadya/pubs/usenix2002-fibers.pdf) --  A 2002 USENIX paper from Microsoft that describes the software engineering advantages and disadvantages of different concurrency models in great detail.