# Editing text

The text processor for this template is `text-process-classic` included in [FE-PyTools](https://github.com/StanHash/FE-PyTools) (available here as a submodule). It works very similarly to circles' `textprocess_v2`.

The reason it is called "classic" is because I originally used another textprocess clone that I just called `text-process` that was even more ingrained to make-based things (it would just generate an installer and let make handle the rest), but eventually I decided to write a version that would be usable in classic buildfiles (which would cache processed files to improve build times). Changes in how I handled dependency analysis made it so that I eventually needed to ditch the original so this became the main variant I used.

## Overview

The main "text buildfile" (in classic terms) is the file `Writans/Text/TextMain.txt`. The `Writans/Text` folder is meant to hold all text files for projects based on this template.

The makefile segment `Writans.mak` is what defines the make rule for making the text installer from the text main file. **It is hardcoded to generate `Writans/Text.event` and `Writans/TextDefinitions.event` from `Writans/Text/TextMain.txt`** (no pattern rules or anything like that here), so if you want to generate other text installers or just need to rename them, you will need to modify the makefile segment accordingly.

`Writans/Text.event` will include `Writans/TextDefinitions.event`, but it is guarded so that if you end up including it yourself, no errors would occur. The definitions file is provided in case you need the definitions before you can afford to insert the data itself within your buildfile.

The default `Main.event` includes `Writans/Text.event` by default. Removing the include will make the text installer not generate.

Note that this text system expects the user to provide their own anti-huffman patch. For FE8U, it is included in pretty much every variant of the `_FE8EssentialFixes.event` file ([for example, get the one from the FEU Skill System](https://github.com/FireEmblemUniverse/SkillSystem_FE8/blob/master/Engine%20Hacks/_FE8EssentialFixes.event)).

## Text format

The format is more or less exactly the same as the one from `textprocess_v2`, which is to say:

- To define a text entry:

```
# <numerical id> [optional definition]
<text>[X]
```

- To define a text entry with automatic id (it will be exactly the previous id + 1):

```
## [optional definition]
<text>[X]
```

- To include another text file:

```
#include "<filename>"
```

**Note**: One notable difference (in fact, the only one off the top of my head) between `text-process-classic` and `textprocess_v2` is that included files are searched for relative to the folder in which the current file reside, as opposed to the root folder all the time.

By default, the `TextMain.txt` files comes with a dummy text entry that you may or may not want to remove. I personally keep it as it is an useful thing to have for temporary/testing text, and since it is mapped to entry `0x0903` is also serves as a nice anchor for automatic ids past it (since `0x0903` is the first story text id in FE8U).