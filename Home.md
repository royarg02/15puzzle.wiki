# FAQ of Sorts
### What are the files "file0" and "file9"?
- `file0` is a sample statistics file for the **C** version of the program `oneFIVE.exe`
- `file9` is a sample statistics file for the **C++** version of the program `oneFIVE++.exe`<br>

Both of these files are binary files; thus cannot be modified easily using a text editor.<br>
_Stats file of one version may not work with the other version, so use carefully._

### Why are executables provided?
The source code depends on `windows.h` for successful compilation. If you want to compile the source code yourself, ensure your compiler has this file bundled.

### What's in statistics?
The statistics file records
   * Number of matches played
   * Total moves made throughout game
   * Total time played throughout game
   * Minimum, and average moves to complete a game
   * Minimum, and average time to complete a game

### Why the same program in both C and C++?
~~In C++ it is possible to input and output files through binary stream, which makes the file unreadable (and not editable) when opening files through any text editor(try this for the included `file9` in the repo) which makes it protected from unwanted formatting. This feature is not available in C(or it is, I have not figured it out yet).~~
For fun, _maybe_?

### Anything more to note?
- Issues:
   * [Excessive Flashing](https://github.com/RoyARG02/15puzzle/wiki/Excessive-Flashing)