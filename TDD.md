## What is TDD?
Test Driven Development (TDD) is a procedure by which code is written. There are three main concepts in TDD: red, green, and refactor. Red represents writing a failing unit test before any production code is written, green is the stage where just enough production code is written to make that test pass, and the refactor stage is for making the production code better without changing the behavior.

![](https://marsner.com/wp-content/uploads/test-driven-development-TDD.png)

Extract from *Clean Code* p.122:
> #### The Three Laws of TDD
> 1. You may not write production code until you have written a failing unit test.
> 2. You may not write more of a unit test than is sufficient to fail, and not compiling is failing.
> 3. You may not write more production code than is sufficient to pass the currently failing test.  
>
>These three laws lock you into a cycle that is perhaps thirty seconds long. The tests and the production code are written *together*, with the tests just a few seconds ahead of the production code.

While it is vital to follow TDD, everyone follows TDD differently, and that's ok. It's a constant balance as Kent Beck explains: **"Are the teeny-tiny steps feeling restrictive? Take bigger steps. Are you feeling a little unsure? Take smaller steps. TDD is a steering process—a little this way, a little that way. There is no right step size, now and forever."** (Test Driven Development by Example, p.46)

## Why TDD?
**"...spend 15 seconds imagining a programming world in which all code was this clear and direct, where there were no complicated solutions, only apparently complicated problems begging for careful thought. TDD is a practice that can help you lead yourself to exactly that careful thought."** (*Test Driven Development by Example*, p.xii)

Writing tests first accomplishes several things:
- forces developers to really think about the problem and solution before diving into coding
- leads to iteratively solving small pieces of the puzzle
- self-validates at each step
- maintains a high percentage of test coverage
- builds trust among the development team (It is reassuring to know that you can trust someone else's code since it is thoroughly tested. And even if something does fail, the tests are there to provide guidance and documentation.)  
- prevents the pain of having to go back after production code is written and figure out how to cover our code, or even worse, someone else's code 😩

"Good tests not only tell a story, but they lead, step by step, to a well-organized solution." - Sandi Metz, *99 Bottles of OOP* p.54

>"Tests are as important to the health of a project as the production code is. Perhaps they are even more important, because tests preserve and enhance the flexibility, maintainability, and reusability of the production code. So keep your tests constantly clean. Work to make them expressive and succinct. ...If you let your tests rot, then your code will rot too. Keep your tests clean." - Robert C. Martin, *Clean Code* p.133

## Writing High-Quality Tests 
While testing is paramount, not all tests are created equal! This section focuses on the mechanics of writing good, strong, clean tests.

>"What makes a clean test? Three things. Readability, readability, and readability. Readability is perhaps even more important in unit tests than it is in production code. What makes tests readable? The same thing that makes all code readable: clarity, simplicity, and density of expression." - Robert C. Martin, *Clean Code* p.124

**Bad tests --> Struggle in Maintaining Tests --> Let's Forget the Tests --> Bug Ridden Code --> Fear of Making Changes --> No Refactoring --> Unsatisfied Customers and Developers**

> "...Test code is just as important as production code. It is not a second-class citizen. It requires thought, design, and care. It must be kept as clean as production code." - Robert C. Martin, *Clean Code* p.124

#### Some Clean Test-Writing Principles
Test behavior (what) not implementation (how).
- Aim for **one assertion per test** (no one will shoot you if you don't :wink: but it's preferred)
- Even **more importantly though, aim for one concept per test**. When one test contains multiple concepts it becomes unclear what is really being tested. Exceptions to this could be integration testing in which you have data that relies on the creation of other data.

Also, according to Robert C. Martin tests should be:
- **Fast** - when tests are too slow you don't want to run them
- **Independent** - tests shouldn't depend on one another. Integration testing again might be an exception to this.
- **Repeatable** - runnable in any environment
- **Self-Validating** - clearly indicate they passed; true or false
- **Timely** - write tests before code otherwise you might write something that is hard to test and consequently testing it will be avoided
(*Clean Code*, p. 132-133)

"Tests are not the place for abstractions—they are the place for concretions. Abstractions belong in code. If you insist on reducing duplication by adding logic to your tests, this logic by necessity must mirror the logic in your code. This binds the tests to implementation details and makes them vulnerable to breaking every time you change the code." (*99 Bottles of OOP* p.53)

"DRY is a very good idea in code, but much less useful in tests. When testing, the best choice is very often just to write it down." (*99 Bottles of OOP* p.54)

## When Not to Use TDD
We recognize that TDD cannot be used *all* of the time due to the sometimes exploratory nature of coding. When developers do not know how to approach a problem or don't know if something is possible, they can do a spike. A spike is a session of coding, researching, exploring, and trying things out without writing tests. Spikes are perfectly acceptable and even recommended in cases where developers need some time to explore the problem and solution. Spikes can last anywhere from one hour to a couple days. It is purely for learning purposes and **any code written during a spike should not be used in production code**; it should be removed and the solution re-coded using TDD now that the developer has a better idea of how to approach the situation.
