# Event Assembler on `make`

## Boring introductory History lesson

Once upon a time, hacking GBA Fire Emblem ('GBAFE' from now on) games was primarily done through using a variety of tools (including good old hex editors) to modify the ROM directly. It worked, but it was flawed as mistakes could be hard to recover from without starting over from a backup (that one would sometimes forget to do) and tools wouldn't necessarily work well together (one in particular had become notorious for the many headaches it caused).

In around 2015/2016, the wise CrazyColorz5 decided that they didn't like that and decided to instead [use one tool (Event Assembler, 'EA' from now on) to do everything at once](https://feuniverse.us/t/ea-wip-a-guide-to-inserting-everything-through-ea/1627?u=stanh). With this method, every piece of data would be declared within an EA event file. The benefit to using this method is that instead of editing the ROM directly, each edit had to be described, making "modifying" previous edits very easy, and were re-applied at each EA invocation. This was the start of "Everything Assembler" and the "EA buildfile method".

Of course, EA wasn't originally built for this purpose: it was just an assembler-like program designed for writing GBAFE event scripts. Additional features would be added to EA with this new method in mind, such as the very useful `PUSH`/`POP`, and the incredibly powerful but also controversial (more on that later) `#incext` family of preprocessor directives which allowed calling external tools to produce data and events from within event files directly.

Such tools would also be written by Colorz (ParseFile, Png2Dmp, PortraitFormatter...) and later circleseverywhere (PFinder...). Later circleseverywhere would also write tools meant to be ran outside of EA, and would provide a `MAKE HACK.cmd` batch script file meant for building the whole thing at once. This is essentially how most buildfiles stand today, and I'll refer to this method as the "classic [MAKE HACK.cmd] buildfile/method".

This method became the de-facto method of GBAFE hacking for a little while, as it was in almost every way an improvement over classic ROM-editing, and was what allowed projects such as the [Chapter Creation Blitz](https://github.com/FireEmblemUniverse/CCB_Round1) and the [FEU Skill System](https://github.com/FireEmblemUniverse/SkillSystem_FE8), but it would eventually loose a bit of steam by late 2017 with the popularisation of the (excellent) all-in-one direct ROM-editing tool [FE_Builder_GBA](https://feuniverse.us/t/fe-builder-gba/2845?u=stanh). FE_Builder_GBA is a legit good alternative to EA buildfiles in my opinion with each method having their pros and cons.

Anyway, back to MAKE HACK: Despite it working perfectly fine, I found that this method had one huge mega super flaw: it's *slow*. Hacks would take *minutes* to build every time as everything needed to be rebuilt for every edit made. Of course, efforts have been made by me and others to make classic buildfiles build faster, by rewriting tools to use caches or just [by removing `#incext` invocations in favor of just manually processing files](https://feuniverse.us/t/incext-vs-incbin-or-how-do-i-make-my-buildfiles-build-fast/6403?u=stanh).

But with EA/make, all of this just comes with it by design, and without loosing the convenience of auto-generating data.

## What is EA/make

To put it simply, EA/make is just classic buildfiles with 2 fundamental differences:

- `MAKE HACK.cmd` is entirely replaced with a good old Makefile, allowing us to use the powerful features that the traditional `make` utility gives us.
- `#incext` and company are "re-implemented" via simple dependency analysis (by scanning the buildfile for includes and listing all of the referenced files) and extension-based pattern rules within the Makefile.

What we end up with is a build system where we most of the time only need to run EA to build our ROM, and more often than not only need to regenerate data for a few files (the ones that have been modified). What we end up with is a build that is *orders of magnitude* faster on average (with only the first build being potentially longer than classic buildfiles): we can now count time in seconds instead of minutes!

## Should I use EA/make?

It depends. Despite EA/make being in my opinion very beneficial once you get it going, it can take a while to get it set up (longer than classic buildfiles). This template is meant to help people getting started more easily but still. Another issue EA/make has is that it is not used much and therefore it is kind of hard getting help with using it.

This is why I will say that if you are not already familiar with EA buildfiles I would suggest you look at [classic buildfiles](https://tutorial.feuniverse.us) before instead, as they are easier to get into and much of what you will learn from them still apply here.

Of course, this is assuming what you want to do fits buildfiles at all. If you don't plan on diving in too deep into high end hacking maybe you would just be better off using [FE_Builder_GBA](https://feuniverse.us/t/fe-builder-gba/2845?u=stanh) instead.

## Setting up

This template has two external dependencies:

- devkitARM. [See dkp's wiki for details on setting up](https://devkitpro.org/wiki/Getting_Started). The template could also be modified to work with another GCC/binutils-based toolchain targetting ARM as this doesn't make use of any gba-specific features provided by devkitARM.
- [Python (3)](https://www.python.org/downloads/). Python-based tools could be packaged using PyInstaller in a way that allow them to be ran natively but I would suggest not doing that as it slows down tool invocation a bunch.

Of course, this being EA/***make***, it also depends on make (GNU make specifically). Thankfully, installing devkitARM on Windows is likely to also provide you the MSYS2 environment which includes it and many other things. And GNU/Linux systems are likely to come with it out of the box. (I do not know about OSX).

Once you get all of this going, you can clone the repository or click that fancy 'Use this Template' button.

Note that this makes use of the [git 'submodules'](https://git-scm.com/book/en/v2/Git-Tools-Submodules). If you didn't clone the repository using `git clone --recursive`, then you will need to `git submodule update --init --recursive` before being able to use all features of this.

Now that we have the *external* dependencies out of the way, let's start populating the Tools folder (nope we aren't done yet).

Thankfully that's relatively easy. You just need to put the following items in the Tools folder:

- [Event Assembler](https://feuniverse.us/t/event-assembler/1749?u=stanh). The folder itself, renamed as `EventAssembler`. Note that this expects the Event Assembler Tools folder to be populated properly too.
- [ea-dep](https://github.com/StanHash/ea-dep/releases). Under the name `ea-dep.exe` (or just `ea-dep` on non-Windows systems).
- [lyn](https://github.com/StanHash/lyn/releases). Under the name `lyn.exe` (or just `lyn` on non-Windows systems). This isn't strictly required to build the template itself but will be useful quickly nonetheless.

And, finally, you need yourself a ROM. Grab yourself a FE8U ROM and put it in the root of this project folder, under the name `FE8U.gba`.

Phew, we're done! Now you can open your (MSYS2, on Windows) terminal, go to this project folder and type `make hack`. If everything went according to plan, this should have made you a `HACK.gba` ROM... that is almost[*] identical to vanilla FE8U. Well yea this template doesn't actually include much hackery yet, that's for you to provide! =)

[*]: The template provides a dummy text entry for demonstration purposes. Other than that it installs nothing.