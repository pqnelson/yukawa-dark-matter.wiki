# Running To Do List

1. Consider using [Gnuplot-Iostream](https://github.com/dstahlke/gnuplot-iostream) to automate plotting the data.
2. Have option to plot "Energy as a function of r".
3. Modify the Logger to change levels of verbosity *on the fly* rather than *only once at compile time*.
4. Double check the "Hit enter for default" ability works robustly (i.e., consider the "ignore '\n'" option rather than calling `std::cin.get()` twice.)
  - Perhaps refactor this code out, since it's being used at least twice? I suspect I'll need to use some fancy-pants template function `template <T t> bool useDefaultValue(const char *msg, T default, T &returnValue)` or something?
5. Add command line options processing, so I can run a bash script looping over values and print them out to a file automatically.