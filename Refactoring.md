**"Refactoring is the process of changing a software system in such a way that it does not alter the external behavior of the code yet improves its internal structure."** — Martin Fowler, _Refactoring: Improving the Design of Existing Code_

So we've already established that clean code is better code. The issue is that most people, even great developers, don't write perfect clean code from the get go. It's an iterative process, like authoring a book; even the best authors must revise their new creations. So while we should strive to write better code from the start of a project, truth is we are always going to have to do some refactoring, and that's normal, desirable even! It is a natural part of the code-writing process no matter how clean the code is. Although we most definitely want to strive for clean code, remember that **"The point of refactoring isn’t to show how sparkly a code base is—it is purely economic. We refactor because it makes us faster—faster to add features, faster to fix bugs."** (Martin Fowler, Refactoring p.69)

"It’s also a common error to see refactoring as something people do to fix past mistakes or clean up ugly code. Certainly you have to refactor when you run into ugly code, but excellent code needs plenty of refactoring too. Whenever I write code, I’m making tradeoffs—how much do I need to parameterize, where to draw the lines between functions? The tradeoffs I made correctly for yesterday’s feature set may no longer be the right ones for the new features I’m adding today. The advantage is that clean code is easier to refactor when I need to change those tradeoffs to reflect the new reality." (Martin Fowler, Refactoring p.64)

"If a team has neglected refactoring, it often needs dedicated time to get their code base into a better state for new features, and a week spent refactoring now can repay itself over the next couple of months. ...But such planned refactoring episodes should be rare. Most refactoring effort should be the unremarkable, opportunistic kind." (Martin Fowler, Refactoring p.65)

**As you've probably already guessed, many of these concepts of refactoring come from *Clean Code*, *99 Bottles*, and *Refactoring*.**

## CAUTION!!!

**"Paradox: by not considering the future of your code you make your code much more likely to be able to adapt in the future."** (Kent Beck, Test Driven Development by Example, p. 203)

There is such a thing as trying to refactor too much too soon. It is ok to accept code that might not be completely DRY, has a data clump here, a primitive obsession there, or God forbid conditionals🤭. The reason for this concession is that unless you know what the next requirement is, it is possible to make the wrong abstraction. You thought the code needed to make room for a possible x but really the user comes back in a month or two and says they need y. And now you might have to undo it all for a refactor towards being open for y. Also, sometimes code that is mostly clean might be more readable than code that is squeaky clean. It's a judgement game. 
> It [simple code that is not completely DRY or squeaky clean] doesn't dispute that DRY is good, rather it believes that it is cheaper to manage temporary duplication than to recover from incorrect abstractions. (*99 Bottles*, p.51)

> "Let me stress that it's these changes that drive the need to perform refactoring. If the code works and doesn't ever need to change, it's perfectly fine to leave it alone. It would be nice to improve it, but unless someone needs to understand it, it isn't causing any real harm. Yet as soon as someone does need to understand how that code works, and struggles to follow it, then you have to do something about it." (*Refactoring: Improving the Design of Existing Code*, p.9)

**Everything is a balance.** At one end of the abstraction scale is code with zero abstractions that is accepting of duplication; on the other is code that abstracts every single duplication no matter how small. *99 Bottle of OOP* by Sandi Metz familiarizes readers with various solutions along that scale and walks the reader through green refactoring and finding the right abstractions.

> "Unfortunately, abstractions are hard, and even with the best of intentions, it's easy to get them wrong. Well-meaning programmers tend to over-anticipate abstractions, inferring them prematurely form incomplete information. Early abstractions are often not quite right, and therefore they create a catch-22. You can't create the right abstraction until you fully understand the code, but the existence of the wrong abstraction may prevent you from ever doing so. This suggests that you should not reach for abstractions, but instead, you should resist them until they absolutely insist upon being created." (*99 Bottle of OOP*, p. 11)

> "Design decisions inevitably involve trade-offs. There's always a cost. For example, if you've duplicated a bit of code in many places, the Don't Repeat Yourself (DRY) principle tells you to extract the duplication into a single common method and then invoke this new method in place of the old code. DRY is a great idea, but that doesn't mean it's free. The price you pay for DRYing out code is that the invoker of the new method no longer knows the result, only the message it should send. If you're willing to pay this price, that is, you are willing to be ignorant of the actual behavior, the reward you reap is that when the behavior changes, you need alter your code in only one place. The argument that OOD makes is that this bargain will save you money." (*99 Bottles of OOP*, p.11)

Lastly, when abstracting duplication that is similar but not identical, make them the same first by refactoring under green and then make the abstraction.

## Where to Start?

"What I prefer to do is tackle it in relevant pieces. Each time I pass through a section of the code, I try to make it a little bit better—again, like leaving a camp site cleaner than when I found it. If this is a large system, I’ll do more refactoring in areas I visit frequently—which is the right thing to do because, if I need to visit code frequently, I’ll get a bigger payoff by making it easier to understand." (Martin Fowler, Refactoring p.73)

Starting on any coding endeavor can typically be a challenge, and refactoring is no exception. Maybe you have an idea of what needs to happen, or maybe you have no clue. You might start down one path only to realize you should have taken another. Either way, the process starts with one, easy to break but simple, principle:
 
**KEEP IT GREEN!**

As advised by Metz and Owen: 
>Note that safe refactoring relies upon tests. If you truly are rearranging code without changing behavior, at every step along the way the existing tests should continue to pass. ...Tests are the wall at your back. Successful refactorings lean on green. Therefore, you should never change tests during a refactoring. If your tests are flawed such that they interfere with refactoring, improve them first, and then refactor (*99 Bottles*, p.61)

Ok, we should let the tests keep us in check. ✔️ **If the code that needs to be refactored is not covered by sound and thorough unit tests, _do not refactor_**. Add the necessary tests, and only begin refactoring when this is done.

Then what? Here are some points to guide you on your journey to well-refactored code:

### Identify Code Smells
"Improve code by identifying and removing smells, and have faith that as the code improves, a path to openness will appear. Making existing code open to a new requirement often requires identifying and naming abstractions." (*99 Bottles*, p.74)

Smells:                   
First check the [Clean Code](https://code.il2.dsop.io/apperators/apperators-wiki/-/wikis/Core-Coding-Principles/Clean%20Code) standards for Naming, Functions, Formatting, etc... to see if your code is violating any of the principles. Then look for stuff like:       
- **Duplication**. We all know this one and it's good to remove duplication. DON'T forget, though, making a wrong abstraction is worse than leaving a little duplication. 
- **Positive conditionals** are typically easier to understand than negatives. Also, consider encapsulating conditional logic to make it more expressive.                 
- Avoid **hidden temporal couplings** i.e. x() must be executed before y() but no one can explicitly see that. Make it obvious somehow.
- **Dead Functions** are functions that are no longer being called anywhere. Don't comment them out, just delete them. Version control still has copies of them. 
- **One language per file**. Do your best to minimize the number of languages used in a source file to 1. 
- **Unimplemented obvious behavior** means that by the function name you could reasonably believe the function to do "x", but it doesn't. When this occurs people lose faith in the naming of your functions.
- **Wrong levels of abstraction** muddy the waters between "higher level general concepts" and "lower level detailed concepts". Make sure such concepts are separated appropriately. 
- **Base classes shouldn't know about derivatives**. There are occasional exceptions, but in general a base/parent class shouldn't know at all about derivative/child classes. (e.g. An Animal class does not need to know about its derivative class Zebra.)
- **Too much information** means your class offers an interface that is too wide or open. 
  > The fewer methods a class has, the better. The fewer variables a function knows about, the better. The fewer instance variables a class has, the better. -- Clean Code pg. 292
- Like dead functions **dead code** is code that never gets executed. i.e. a check for a condition that never will get met or a catch for an error that will never happen. Get rid of dead code.
- Watch out for **inconsistency**, meaning make sure that if you do something one way, then other similar things are done the same way or follow the same conventions. 
- **Artificial coupling** happens when two modules are tied together but the coupling doesn't actually do anything. 
- **Feature Envy** in this context is not your stakeholders asking for tons of new shiny features just cause some other product in the world has them. It is when a class or method "envy" the scope of another class or method, wanting to know and access the details of that other object.
- **Selector Arguments** 
   > In general it is better to have many functions than to pass some code into a function to select the behavior. -- Clean Code pg.295
- Don't **obscure intent** with un-recognizably condensed names or secret conventions. 
- Prefer **non-static** functions over static ones. 
- Check to see if you're using **explantory variables**. i.e. var names key and value if capturing what will be a key, value pair. 
- **Understand algorithms** by not just getting them to work, but refactoring them to be obvious and expressive. 
- **Make logical dependencies physical**. Check out Clean Code pages 298 and 299. 
- **Polymorphism over switch/case and if/else**. 
- **Hide magic Numbers** behind well named constants. i.e. 3,600 should be hidden behind SECONDS_PER_HOUR. There are cases, though, where the constant is so well known and obvious that you don't need to give it a name. 
- Avoid **passing constants via inheritance**. If interface A has a constant that class C needs, don't have class B inherit from A and then C inherit from B just to get to that constant. Import the constant into C. 
- Consider using **enums over constants**

*These smells are extracted from pages 285-315 of Clean Code. 


### Tackle the Easy Problems First
Don't start with the hardest problem you've found.

**As Kent Beck stated on Twitter, "for each desired change, make the change easy (warning: this may be hard), then make the easy change".**

> "Programmers love hard problems. Many times the riskiest and most difficult bit of a larger problem feels the most interesting. It’s no wonder that many programmers gravitate towards starting a problem at its most confusing part. However, it just so happens that solving easy problems, through a magical alchemy of code, sometimes transmutes hard problems into easy ones. It is common to find that hard problems are hard only because the easy ones have not yet been solved." (*99 Bottles*, p.65)

### Follow the Flocking Rules
> Flocking Rules
> 1. Select the things that are most alike. 
> 2. Find the smallest difference between them. 
> 3. Make the simplest change that will remove that difference.  
> Changes to code can be subdivided into four distinct steps: 
>    1. parse the new code 
>    2. parse and execute it 
>    3. parse, execute and use its result 
>    4. delete unused code  
> ...  
> As you're following the flocking rules:
> - For now, change only one line at a time.
> - Run the tests after every change.
> - If the tests fail, undo and make a better change.  
> (*99 Bottles*, p.62)