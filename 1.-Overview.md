# Template overview

## The makefile

### Intro

First, if your not too familiar with make, here's a quick rundown on how it works: ([See also the GNU make manual for details and everything else you'd need](https://www.gnu.org/software/make/manual/html_node/index.html))

`make` works by reading rules from a "Makefile" (here it would be the file just named `Makefile`). "Rules" define how to make a file from zero or more other files (or a kind of file from another kind of file). Rules have three components:

- a target (that is the name of the file that rule should make).
- zero or more dependencies (the list of files that need to but up to date to make the target).
- a recipe (the list of commands that will make that file).

Some rules are special as they work through "patterns". For example a rule that makes `<anything>.dmp` from `<anything>.s` would be a pattern rule.

When you type `make <some target>`, `make` will look at the `Makefile` for a rule that makes that target. If its dependencies are not satisfied, it will also attempt to make those (and if after they still aren't, make fails and shows an error).

When `make` needs a file that already exists, it won't remake it unless its dependencies are "younger" than it (their last modified date is later). This is the whole power of make as it allows for very efficient builds.

When you type `make` without a target, it will just make the first target defined in the makefile. In the case of this template, it is the phony target `hack`. (So invoking `make` is equivalent to invoking `make hack`).

(GNU) Make also has a bunch of auxiliary features that allow us to define names and include other makefiles, sometimes under certain conditions. This is similar to the preprocessor from EA and is used quite a bit in our makefile.

### TODO

## The EA buildfile

### TODO