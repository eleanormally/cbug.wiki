# `CBUG`: An easy to use shell for debugging
<!-- 
add quick description paragraph on why this was made juuust in case
credits can be included here or elsewhere in the wiki
 -->
## Quickstart Guide
1. Download [Docker](https://www.docker.com) if you haven’t already.
2. Download the [latest release](https://github.com/eleanormally/cbug/releases) of CBUG. Unless you’re very familiar with building from source, we recommend downloading the zip file. Remember to unzip it.
3. Open the Terminal app. To use it, type the path to CBUG before all of your commands. If CBUG was kept in the Downloads folder, you can invoke it with `~/Downloads/cbug/bin/cbug`.
4. Use `[cbug_path] sync` once in your desired directory to begin.
5. Compile your program with CBUG in front of it, and make sure to use CBUG before all subsequent commands. Currently, CBUG uses Valgrind so see documentation on that to debug your code.
7. When done, use `clear` and `remove` to clean up the docker.

Congratulations! You can use CBUG! 

If you find any bugs, please contact us or submit an issue [here](https://github.com/eleanormally/cbug/issues).

<!--
for later usage on how to set up cbug as a call alone for the terminal
***

## In Depth
-->