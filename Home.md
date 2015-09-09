# Welcome to the Weird Science wiki!

Javadocs here: http://zettabyte.ws/zettalib/javadoc/
(although they might not be up to date)

Most of the content in this wiki will be part of a separate library eventually, although I'm not quite sure what it will be called. There's already a mod called "ZettaIndustries" so "ZettaLib" might confuse the hell out of people. "FerretLib" might make people think we're furries and/or secretly Kihira and/or secretly Caigan.

Whatever we call it, a re-organization of the code is pending.

Right up until more than one mod is found to be using the code, the library will be bundled in Weird Science's jar file anyway.

-----
# Weird Science

## Gas 
Gas works on a "concentration" value, a small number of integers determining how much of our gas is in a given block. Concentration is backended on metadata, such that concentration = metadata + 1. Air blocks are treated as concentration level 0.

Generally, after gas is spawned in the world through various means (such as pushIntoBlock()), it then tries to "flow" into adjacent blocks on a tick (TODO: Implement ticking in a less hacky way - basically, upon adding a gas block it schedules itself for an update, and then schedules itself for another update every time it updates). This flow behaviour causes our block to transfer concentration into other blocks with a lower concentration (trying to equalize them) 

A gas block that is set as lighter than air will try to flow upward before trying to move in any other direction, and only flow in other directions if it cannot flow upward.

Gas block concentration levels correspond directly to quantized amounts of Forge Fluid mb. Trying to push less than this mb per concentration value (which, of course, depends on which gas block we're trying to push) just fizzles your forge fluid: your fluid goes nowhere and is treated as having been consumed regardless.

# Library
One common pattern (not sure what it's called) found in ZettaLib is that of having a "processor" class take in other objects - which may have a certain annotation or interface - and then mesh them into broader parts of the program from there. In all cases that I've written this kind of thing, _none_ of the objects that are processed by the processor need to know _anything_ about the processor.

What they do need to know how to interact with whichever other part of the program they're meant to interact with, but they do not need to know how they are made to interact with it.

One example of this is the @Conf annotation, and another is IGUIItemSlot.

( This might be called "dependency injection," but whenever I've seen or used the term "dependency injection" it has been in the context of manually handing references to other classes to various classes. So, this is automated dependency injection? )

## Initialization tools

## GUI

### Widgets