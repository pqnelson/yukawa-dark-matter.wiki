# Running To Do List

1. Consider using [Gnuplot-Iostream](https://github.com/dstahlke/gnuplot-iostream) to automate plotting the data.
2. Have option to plot "Energy as a function of r".
3. Modify the Logger to change levels of verbosity *on the fly* rather than *only once at compile time*.
4. Double check the "Hit enter for default" ability works robustly (i.e., consider the "ignore '\n'" option rather than calling `std::cin.get()` twice.)