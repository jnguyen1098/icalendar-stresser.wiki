You need a single dynamic library named `libfinal.so`. You might have been instructed to create two shared library files à la `liblist.so` and `libcal.so` in earlier renditions of the assignment. If you have not already combined these two libraries into one with the advent of A3, *do so now* and call the resultant library `libfinal.so`.

#### Installation is as follows:
1. Place `libfinal.so` into the `lib` folder.
2. Run the `Makefile` to run the respective harness as follows:
    * `make run1` — **A1harness**—the `createCalendar()` parsing test
    * `make run2` — **A2m1harness**—the `createCalendar()` + `writeCalendar()` filewriting test
    * `make run3` — **A2m2harness**—the `validateCalendar()` object validation test
    * `make run4` — **A2m2harnessv**—the `validateCalendar()` error collision vulnerability test
    * `make clean` — removes all object files and executable files created during building of the harness

You may add `v` at the end of any of the `make run` commands in order to run the respective test with `valgrind --show-leak-kinds=all --leak-check=full --track-origins=yes`. Example: `make run3v`