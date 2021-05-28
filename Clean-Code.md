## What is clean code?
Clean code is a difficult concept to define since it is often described using vague, subjective language and there are entire books that address what clean code is and is not. This page briefly covers major practices for writing clean code. It is an extreme summary and understatement of principles discussed in depth in [*Clean Code*](https://code.il2.dsop.io/apperators/apperators-wiki/-/wikis/Reading-List). In short though, clean code is well-organized, DRY (Don't Repeat Yourself), and readable (or clear). **Clarity takes precedence** even if it means occasionally breaking other guidelines. It's also important to remember that these principles may depend on the details of a situation and you may sometimes have to "break" one principle to keep another more predominant one.  

**"...the true test of good code is how easy it is to change it."** (Martin Fowler, Refactoring p.55)

## Why does it matter?
Writing clean code and refactoring unclean code to be clean has huge benefits for products and developers. Products have less bugs, are more maintainable, and thus more open to change - all of which save time, money, and headaches in the long run. Clean code is easier for developers to read, learn quickly, and manage; no one wants to get stuck wading through a swamp, every step requiring huge amounts of effort, no sense of direction, never knowing what lurks beneath the surface of that murky code water 🥺 . A clean code base encourages developers to make the necessary changes when requirements change. The goal is not just to write code that works, but code that is readable by future developers. Future developers should be able to read and understand the code with minimal effort, and only slightly more to change without breaking everything.

This wiki is a good place to start, however we strongly recommend reading [*Clean Code: A Handbook of Agile Software Craftsmanship*](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882) by Robert C. Martin in its entirety.

## Major Principles
### Design and Abstraction
**Everything is a balance.** At one end of the abstraction scale is code with zero abstractions that is accepting of duplication; on the other is code that abstracts every single duplication no matter how small. *99 Bottle of OOP* by Sandi Metz familiarizes readers with various solutions along that scale and walks the reader through green refactoring and finding the right abstractions.

> "Design decisions inevitably involve trade-offs. There's always a cost. For example, if you've duplicated a bit of code in many places, the Don't Repeat Yourself (DRY) principle tells you to extract the duplication into a single common method and then invoke this new method in place of the old code. DRY is a great idea, but that doesn't mean it's free. The price you pay for DRYing out code is that the invoker of the new method no longer knows the result, only the message it should send. If you're willing to pay this price, that is, you are willing to be ignorant of the actual behavior, the reward you reap is that when the behavior changes, you need alter your code in only one place. The argument that OOD makes is that this bargain will save you money." (*99 Bottles of OOP*, p.11)

> "Unfortunately, abstractions are hard, and even with the best of intentions, it's easy to get them wrong. Well-meaning programmers tend to over-anticipate abstractions, inferring them prematurely form incomplete information. Early abstractions are often not quite right, and therefore they create a catch-22. You can't create the right abstraction until you fully understand the code, but the existence of the wrong abstraction may prevent you from ever doing so. This suggests that you should not reach for abstractions, but instead, you should resist them until they absolutely insist upon being created." (*99 Bottle of OOP*, p. 11)

### Names should be...
- **Descriptive**
- **Distinguishable**
- **Unique** within its scope
- **Consistent** across functions, components, and files if it refers to the same thing
- **Pronounceable**
- **Concise** - do not repeat specifics that are already contextual
- **Short if possible**, BUT don't be afraid of long names - **do not sacrifice clarity** for the sake of shortness

### Functions should...
- Do one thing
- One level of abstraction (LOA)
- Go from top down
- Use polymorphism 
- Have as few arguments as possible
  - None is best
  - 1 is fine
  - 2 or more is getting hairy (there are exceptions)
  - It is perfectly okay to group related arguments into objects and pass the object as an argument
- Avoid boolean arguments since they indicate that a function does more than one thing
- Avoid side-effects

### Comments
Comments should be avoided. Code should ideally be expressive and readable enough that comments are unnecessary. Additionally, comments are not usually maintained along with the ever changing code, and therefore they often misinform readers as to what the code is really doing. "The proper use of comments is to compensate for our failure to express ourself in code" (*Clean Code*, Martin p.54). So before you add a comment, think about how else you can make the code more intention-revealing.

**This goes for ALL kinds of comments!! Also DON'T leave commented code lying around!! That stuff is dangerous!**

### Formatting
Consistent formatting is vitally important. The team should come to an agreement on what specific formatting is desired. This includes how folders and files are named, ideal file LOC, function LOC, etc. Below are formatting rules ALL teams should be following.

- Vertical Flow - detail should increase from top (least detail) to bottom (most detailed functions, information, etc.)
- Vertical Openness - blank lines between separate concepts; use whitespace or lack thereof to accentuate relationships and make things more readable
- Vertical Density - keep code relating to a single concept together
- Vertical Distance - keep similar concepts close together
- Variables - local declarations should be close to usage, instance variables should be at the top of their class
- Dependent Functions - close to each other and preferably caller above callee
- Line Length - 120 characters or less is ideal
- Horizontal Alignment is NOT needed nor helpful
- Indentation - It probably goes without saying, but indenting is our friend and reveals scopes and hierarchies. There are of course possible exceptions such as ``if(x) return y`` or:

### Data Objects and Structures 
Different programming paradigms all have their place. Just make sure your team is clear on what approach to take so that the architecture remains consistent. If the team decides on OO, then write OO. In the case where the team decides on a multi-paradigm language (e.g. typescript), the balance between various paradigms will likely be an ongoing process.

>Procedural code (code using data structures) makes it easy to add new functions without
changing the existing data structures. OO code, on the other hand, makes it easy to add
new classes without changing existing functions.
>
>The complement is also true:
>
>Procedural code makes it hard to add new data structures because all the functions must
change. OO code makes it hard to add new functions because all the classes must change.
>
>So, the things that are hard for OO are easy for procedures, and the things that are
hard for procedures are easy for OO! - Clean Code pg. 97

>Objects expose behavior and hide data. This makes it easy to add new kinds of objects
without changing existing behaviors. It also makes it hard to add new behaviors to existing
objects. Data structures expose data and have no significant behavior. This makes it easy to
add new behaviors to existing data structures but makes it hard to add new data structures
to existing functions.
>
>In any given system we will sometimes want the flexibility to add new data types, and
so we prefer objects for that part of the system. Other times we will want the flexibility to
add new behaviors, and so in that part of the system we prefer data types and procedures.
Good software developers understand these issues without prejudice and choose the
approach that is best for the job at hand. pg.101

### Error Handling
- Throw exceptions versus returning error codes (or return an appropriate error code along with a thrown exception)
- Use ``try-catch`` blocks
- Exceptions and error messages need to give sufficient information and context as to what failed and why. **THIS MIGHT BE MADE NULL DEPENDING ON SECURITY ELEMENT REQUIREMENTS**
- Avoid returning null and then having to error check for null. For example, if writing a function that returns a list of something, consider returning an empty list instead of null if no data exists. Of course sometimes when working with 3rd party libraries you might have to do null checks. i.e.
```
async getMissionById(missionId: string): Promise<Mission> {
  const result = await this.missionModel.findById(missionId).exec();
  if(result === null) {
     throw new Error();
  }
  return result;
}
```
**This a Mongoose query that translates the request into a MongoDB query which returns null versus a default or empty object.*

### Boundaries
Boundaries are places where one project's code meets another, whether that code is written by a different organization or maybe just another team within the organization (e.g. our teams code interfaces with 3rd party code). Here are some thoughts on managing boundaries well:
- Consider using Learning Tests to learn 3rd party code and ensure it does what you want it to.
- If you don't know exactly how the 3rd party interface will look you can layout your ideal interface and then create an "adapter" to convert between your interface and the 3rd party interface when it's finally delivered to you.

Or as summarized by James Grenning in Clean Code (p.120):
>We manage third-party boundaries by having very few places in the code that refer to
them. We may wrap them as we did with Map, or we may use an ADAPTER to convert from
our perfect interface to the provided interface. Either way our code speaks to us better,
promotes internally consistent usage across the boundary, and has fewer maintenance
points when the third-party code changes.

### Unit Tests
Apperators has a whole page dedicated to TDD and unit tests [here](https://code.il2.dsop.io/apperators/apperators-wiki/-/wikis/Core-Coding-Principles/TDD).

### Classes
- Follow standard practice for variable declaration: variables at the top, private static followed by private instance. 
- Make 'em Small! Lines of code should be minimized if possible, but even more importantly the responsibilities of the class should be as singular or minimal as possible. 
- "We should also be able to write a brief description of the class in about 25 words, without using the words 'if,' 'and,' 'or,' or 'but.' (Clean Code, p.138)

### System Architecture
This is a big topic that we can't possibly cover in a few bullet points. But heck we'll try anything...
- Don't over design in the beginning.
- Don't abstract too early
- Make systems in such a way that changing is easy (or at least not extremely painful or even impossible). 
- Delay decision making until the last moment when you have as much information as you can possibly get.
- Systems need to be modular
- Consider Aspect Oriented Programming to handle cross-cutting concerns

### Design Rules
Kent Beck's design rules are as follows:
- Runs all the tests - "Systems that aren’t testable aren’t verifiable. Arguably, a system that cannot be verified should never be deployed." (Clean Code, p.172)
- Contains no duplication - Removing duplication can reduce complexity and save time through reuse. **There are some (see the David Heinemer Hansson video, "How to Become a Good Programmer", linked at the end of this page) who would argue that sometimes duplication makes code more readable where too much abstraction would muddy the waters.** As with all things, it is a balancing act. We generally subscribe to the belief that abstraction leads to cleaner, clearer, more readable code, but as most principles in this page, it often depends on the specific situation.
- Expresses the intent of the programmer - "...the most important way to be expressive is to *try*." (Clean Code, p.176).
- Minimizes the number of classes and methods

### Concurrency
As developers we often know better but end up making things more complicated than they have to be. This is especially the case with concurrent or parallel programming. While concurrency is naturally complicated, we can manage the struggle with some guiding principles. 

- Separate concurrent code from non-concurrent code
- Make sure the non-concurrent code works first in an isolated manner
- Lock resources, but don't go crazy with locking
- Don't dismiss "random" failures. Do appropriate testing (i.e. instrumentation and on different platforms) to produce failures and treat them as issues with your code not as "one-offs".
- Be familiar with the common algorithms and problems

### Resources
**Articles**           
[Why Concurrency is Hard?](https://hackernoon.com/why-concurrency-is-hard-a45295e96114)       
["The Sacred Art of Concurrent and Parallel Programming"](https://braveclojure.com/concurrency)

**Videos**  
[Churn vs. Complexity](https://www.youtube.com/watch?v=YtROlyWWhV0) by Sandi Metz  
**Controversial Thought:** 😄 [How To Become a Good Programmer - David Heinemeier Hansson](https://www.youtube.com/watch?v=nHIu9b4ny2o)