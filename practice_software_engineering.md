# How To Practice Software Development
## Motivation
* Unpopular Opinion: Software is getting worse.
* My first development envionment: Visual Basic 6
* My second development environment: Visual C++ 6
* Part of the reason software is worse has to do with the people who write software.
  * Can we improve the software we write?
  * How would you improve your ability to write software?
  * Practice! But that's part of the problem, how do you do that?
## The Problem
* The best practice is going to be as near as you can get to what you want or need to do in a non-practice scenario
* Cziffra Video
  * Gap between where you are and where you want to be
  * You should not attempt to play this song until you can play it like this
  * Gradual progress
  * Variety of Practice
  * Theoretical knowledge and application of theory
* Hernandez Video
  * In the Cziffra you could in theory attempt to pound out this song until you get it right
  * If you were to try and practice like this, attempting to punch people as hard as you can and choke them out, you are not going to get to this level. You will get injured or arrested long before you get to this point
  * And yet we know Hernandez practices this, why?
  * First, in the video you see him smiling on the third attempt, he knows he has it because he has practiced.
  * Second, he attributes his winning streak to practicing smarter
* Software Engineering
  * Hopefully your goal is to get better, much better, than you are now
  * You need gradual practice
  * You need a variety of practice
  * You need theory and application of theory
  * Actual software engineering can be dangerous in terms of your employment, the amount of time you have to spend cleaning up messes, and the amount of money you cost yourself and/or your employer
* Work Sucks For Practice
  * Why?
  * For the reasons we just discussed
  * It's hard to make gradual progress
	* If you are junior engineer, you are at the mercy of more senior engineers
	* If you are senior engineer, you likely are in a rut, getting paid to do what you do well
  * It's hard to get a variety of progress
	* Most backend jobs are babysitting a database of some kind
	* Also usually involve make REST interfaces
	* If you are front end you are likely mostly using a front end framework to access said REST interfaces
	
## How To Practice
* What Are We Practicing? What is Software Development?
  * Developing a mental model of something in the real world
  * Developing a code model of that same thing which can be executed on a computer
  * Some process where a change to one triggers a change in the other
	* Junior developers like to think this is a linear process where you proceed from ideas to a single well-thought out implementation
	* More senior devlopers see this is a feedback model where changes to the mental model lead to changes in the code model. This leads back to changes in the mental model and the process starts over again.
	* Expert programmers know this is a random walk. The feeback loop does happen, but there are short-circuits, tight loops, sudden insiprations, etc.
* Deliberate Practice
  * We are looking to do deliberate practice with software
  * Ericsson's findings
* 10,000 hours
  * Not a good measure, practice is more about the quality of practice
  * We are already theorized this was the case with the earlier videos
  * Doing the same thing over and over at work counts much less towards 10,000 hours in any case than does deliberate practice
  
## Advent of Code
* How does it work? (see slide)
* How does it work? (continued on next slide)
* Live Coding
  * [Advent of Code 2020, Day 1](https://adventofcode.com/2020/day/1)
  * Basic code organization hints
  * Create a function that given a file name returns the contents of the file. You can usually do any parsing you need here. However, sometimes parsing changes from part 1 to part 2. In those cases you will separate parsing from reading.
  * Create functions that solve the problem, given the properly parsed data
  * Create a part one function that loads the file and passes the parsed data to it for solution. This allows you to switch between practice data and real data by just changing the file names.
  * For part 2, you will write additionl functions, possibly refactoring the existing functions.
  * Write a part 2 function that calls those function, given the properly parsed data
  * As you develop your code you may find yourself copy-pasting from previous days. If so, abstract those away into something that can be called by all days.
  * Also nice to develop a function that runs both parts for all days, asserting that the solution is correct. This is nice for when you do refacting on common code.
  
## Thinking
* What is Software Development?
  * It's mostly about developing mental models and thinking
  * This is why Brooks' _No Silver Bullet_ remains undefeated.
	* LLMs have **not** defeated _No Silver Bullet_.
		* [METR study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
		* [Mike Judge self evaluation](https://mikelovesrobots.substack.com/p/wheres-the-shovelware-why-ai-coding)
	* Tooling also has **not** defeated _No Silver Bullet_.
	* People are horrible at estimating their own productivity, need to do science.
* Fast and Slow Thinking
  * Practice thinking at different speeds while writing code. Fancy word: phenomenology; what’s the internal difference when you are thinking fast and slow?
  * Play on Kahneman’s book Thinking, Fast and Slow, which I didn’t like and don’t recommend
  * But, I think there are times when development should go as fast as possible, some code exists to be thrown away
  * Go as fast as possible on the early days to practice going fast
  * Slow down and take your time on the later days
  * What is slow at first will become faster later
  * Thinking at work, if it happens at all, tends to happen at what I call "process speed." Thinking is mandated during allowed times and thinking is by definition done when those allowed times are over
* Convergent and Divergent Thinking
  * See diagrams on slides
  * Big strength of AofC, encouraging divergent thinking
* Divergent Thinking in AofC
  * Revisit the earlier code demo
  * There was copy/paste, this is a clue that we are doing something bad
  * Triple nested loops are not necessarily bad, but they are again a clue we are doing something bad
  * What if there was a part 3 that asked for 4 numbers? Or a part N that asked for N+1 numbers. Do we now need N+1 nested loops?
  * Time to diverge in our thinking.
  * What is it we are really doing? We are trying to find all N+1 combinations of numbers that add up to 2020.
  * Combinations? Does anyone remember discrete math? Do I have to write a combinations function myself? Surely someone has already done this!
  * In my case I happened upon `alexandria:map-combinations`
  * More divergent thinking: Common Lisp named returns
	* For most newbies to lisp, myself included, this is a horrible and verbose feature
	* But it was very convenient and powerful here, both for myself and for the author of `alexandria:map-combinations`
	* Key is to learn how to think with and in a language, which requires diverging from your current ways of thinking
	
## Why Advent of Code?
* Word Problems (see slide, it's important to see the argument)
* AofC 2024, Day 21
  * Phenomenology, how did I solve it? What was it like to solve it? Frustrating followed by satsifaction.
  * The process is outlined on the slides following the problem definitions
* Key points
  * Need to develop mental and code models
  * Need to co-evolve mental and code models
  * Interesting phenomenon: in part 2 the code model from part 1 became my mental model in part 2
  * When this happens you are thinking in code and it's a good thing
  * Blending together lots of disparate aspects of computer science that are not usually taught and practiced together.
  * Algorithms are not things sitting in libraries, they are mental models of computations that can be bent, modified, changed, blended, etc.

## Things To Do In Advent of Code
* Learn a new language
  * Learning a new language makes you think differently
  * Start and finish an entire year in a new language (hard)
  * Re-work a year you already completed in a new language (easier)
  * I don’t recommend using AofC to learn a language you think is helpful at work or that you think work will pay you to use
  * Because by learning how to learn a language you can "fake it until you make it at work" convincingly
  * AofC helps by giving you chances to code a wide variety of solutions, different algorithms, get to know standard libraries. It’s surprisingly hard to make up things to do when learning a language. At the end of AofC you will have ~2-3K LOC in a new language.
* Learn new programming paradigms
  * Learning a new paradigm makes you think differently
  * Start and finish an entire year using a different paradigm, such as: procedural, object oriented, functional, etc. (hard)
  * Re-work a year you already completed in a new paradigm (easier)
  * Explore iterative, recursive, stack + state machine etc.
  * Like with a new language, the goal is to think differently
  * Do whatever you don’t normally do
  * Here I would recommend using a language you already know
  * This and learning a new language finally got me away from standard object oriented thinking, though I have still programmed professionally in Java and C# over the past 20 years. 2024 also gave me a good appreciation for the uses of object oriented thinking.
* Learn or Re-Learn computer science
  * Computer science teaches the basic units of thought in in writing software
  * AofC will quickly force you in later days to review, re-learn, or learn for the first time a lot of computer science that you don’t often use in professional programming.
  * Even if you never this computer science professionally, it’s a like weight lifting.
  * However, I find that most of the things I learn I end up using them. If you know something you can possibly use it, if you don't, you can't.
  * Destroys false confidence, gives you realistic confidence.
  * AofC generally requires non-traditional applications of computer science.
  * Take an example: Dijkstra’s shortest path algorithm. AofC will never say: use Dijkstra’s to find the shortest path.
  * Even better, you have to learn to implement Dijkstra's when there are intermediate goals, barriers, changing state, multiple starting points, and multiple ending points.
  * Protest: But I don't need any more computer science to write my CRUD applications and REST services!
	* You probably don't
	* Do you want to spend the rest of your life writing CRUD applications and REST services?
	* I'm on a personal goal to get engineers to stop doing these kinds of applications. If _any_ applications are going to be replaced by LLM generated goo, it's these types of applications.
	* Even if you are stuck doing these kinds of applications, what if knowing more made you 10x more productive? Made your apps 10x shorter? Or 10x easier to maintain and extend?
* Divergent Thinking and Imagination
  * Work problems can be stale when approached in standard ways
  * Hopefully AofC will help you see new and better ways of working
* Real Refactoring
  * Assertion #1: One time to refactor is while you are developing your mental model. This tends to be simple refactorings like eliminating variables, changing method names, breaking large methods into smaller ones, etc. This is pretty easy and not scary.
  * Assertion #2: Another time to refactor is when you have a lot of code and you realize that your mental model in code is now broken and can no longer be used. This is the origin of most technical debt. This is also the type of refactoring your IDE can’t help you with and is hard to make up practice scenarios to do this.
  * Every day in AofC you will have two parts to solve
  * In most cases there is a unified solution that can solve both parts
  * But, part two will usually break the mental model you used to solve the first part
  * This is a great opportunity to refactor part one to use the new unified mental model
  * This is the kind of refactoring that really makes a difference
  * Often there are themes in solutions to AofC. A later day will often force you to learn things that could have been used to solve earlier days more easily. This is a good chance to go back and refactor previous days.
* Libraries
  * Use AofC to explore libraries
  * If there is a library that can help you, use it, it's not cheating
  * For most high-level languages this often means getting to know the standard libraries better
* Frameworks
  * Frameworks are large, usually brittle, and don't last that long.
  * Most frameworks I have used are either to simplify UI and I/O or to do DI, neither of which are useful during AofC
	* By I/O I mean getting data to and from another computer in the most generic sense. This applies to ancient libraries like Java servlets and ASP.NET WebForms or newer libraries like React 19.1 and Vue 3.5
* Testing
  * See slide, this is bound to be controversial
  * I am for testing code, but I am not a fan of either test first or test driven design. Anyone who tells you that you have to do those practices is a leader of a cult and you should both throw rotten fruit at them and run away from them.
  * Testing does **not** mix with divergent thinking
* AI
  * See slide, this is bound to be controversial
* Speed Running
  * Never been a fan of this approach to AofC. [Eric Wastl himself](https://adventofcode.com/2024/about) says that participating in leaderboards is only for some people, but provides leaderboards to keep people happy.
  * I tried this with a group at work in 2024. It wasn't a good experience and I won't do it again.

## Miscellaneous Advice
* Reading and Writing Requirements
  * Communicating requirements between non-developers, senior developers, and junior developers is hard to do.
  * Eric Wastl, the creator of AofC, is an excellent practitioner of writing clear requirements. Reading them makes you a better writer too.
  * One of the best things he does is to write test specifications as part of his requirements. Developers need to do this more!
  * Rant: JIRA stories and epics are usually horribly written requirements. If everyone writing them was Eric Wastl, the world would be a better place. Be more like Eric.
  * Remember, software starts with vague ideas. Requirements are a good first step in reducing the vagaries.
* Hard Problems
  * In the last half of AofC you will likely arrive at problems you have no idea how to solve, this is a good thing.
  * Don’t look for answers, practice divergent thinking. If you do end up looking for answers, look for clues and hints, not solutions.
  * Do research
  * Learn to experiment and play in code
  * Learn to operate without a clear path forward
  * Learn how to learn better
  * The best kind of software development is not marching towards a goal you can see, it’s exploring the backcountry on trails you have never seen, or on no trail at all.
* Size Estimation
  * In the last half of AofC you will likely arrive at problems that cannot be solved with an obvious/naive approach.
  * For example part 2 of Day 19, 2024 when done naively will result in more than 575 trillion iterations, you need to be able to estimate this before trying the obvious approach.
  * Lesson #1: Learn to not write code when you know it can’t execute. This is a good skill to have in software development
  * Lesson #2: Learn shortcuts such as dynamic programming, memoization, A* search, etc.
  * Developers love to claim things are impossible. Managers assume, usually correctly, that the developer really meant to say, "It’s impossible for me." Don’t be that developer.
* Understanding Data
  * In the last half of AofC you will likely arrive at problems that require an understanding of the input data to solve.
  * Understanding your data is not cheating, it’s part of the solution.
  * It’s often the case that problems can’t be solved in general, but they can be solved for limited data inputs.
  * Data will often guide your solutions, just like in real life
* Analytic Solutions
  * Rarely, a problem in AofC will be easier to solve with pencil and paper than it will be to solve with a computer.
  * Also rare: sometimes a problem in AofC will require a specific bit of math to provide an analytic solution. Using the Chinese Remainder Theorem is a common one in AofC.
  * Another rare problem is one that requires a combination of an analytical solution and a computational solution. This happened on [AofC 2024, Day 24](https://adventofcode.com/2024/day/24).
  * I tend to find these days annoying, but perhaps it’s a good lesson that sometimes computers are not good at solving a problem.
  
