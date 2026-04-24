
0:1414 secondsHello everyone. Having a good conference so far? Are you having a good conference so far? Good. Wonderful.
0:2222 secondsI have a message for you that I hope will be um a comforting message for folks who believe that uh their skill
0:3030 secondsset is no longer worth anything in this new age, which is I believe that software fundamentals matter now more than they actually ever have.
0:3939 secondsAnd I'm a teacher and I've been recently teaching a course called Claude Code for real engineers. Nice and provocative.
0:4848 secondsAnd in the process of kind of working on this course, I had to come up with a curriculum about AI coding, which is a
0:5656 secondsbit of a nightmare because things are changing all the time, right? AI is a whole new paradigm. We need to chuck out all of the old rules surely so that we can bring in the new stuff.
1:081 minute, 8 secondsAnd there's a kind of movement that has come up around this, which is the specs to code movement. And the specs to code
1:161 minute, 16 secondsmovement says that okay you can write a specification about how an application is supposed to work then you can use AI to turn it into code. If there's a
1:241 minute, 24 secondsproblem with the application you then go back to the spec. You don't really look at the code. You just change the spec.
1:291 minute, 29 secondsYou run the compiler again and you end up with more code. Raise your hand if you've heard of that. Keep your hand
1:371 minute, 37 secondsraised if you've tried it. Okay. I've tried it too. You can put your hands down.
1:421 minute, 42 secondsAnd what I noticed was I would run it and I would try not to look at the code but I would look at the code and I
1:501 minute, 50 secondsrealized I would get code out first of all and then I would run it I would get worse code and then I did it again I got even worse code and I got it again I
1:581 minute, 58 secondskept running the compiler kept running the compiler and I would just end up with garbage.
2:032 minutes, 3 secondsYou know raise your hand if that's happened to you. Yes. I don't think this works. the idea that we can just ignore the code and just have the code let it
2:122 minutes, 12 secondsmanage itself is just sort of v coding by another name and I didn't believe that back then I thought okay how do I fix the compiler
2:212 minutes, 21 secondshow do I make it so that it doesn't produce bad code each time or worse code and so I thought okay I need to explain to the LLM in English what a good
2:302 minutes, 30 secondscodebase looks like let me dig out one of my old favorite books which is a philosophy of software design by John
2:362 minutes, 36 secondsouster go on Amazon get it. Um, and he has a definition for what bad code looks like. He calls it complex code.
2:462 minutes, 46 secondsComplexity is anything related to the structure of a software system that makes it hard to understand and modify the system. Right? So, a a bad codebase
2:552 minutes, 55 secondsis a codebase that's hard to change. If you can't change a codebase without causing bugs, then it's a bad codebase. Good code bases are easy to change. So,
3:043 minutes, 4 secondsI thought, oh, that was good. Let's try another book. Let's try the paragmatic programmer. Go on Amazon, get it. They have a whole chapter on something called
3:123 minutes, 12 secondssoftware entropy. And this is exactly what I was seeing. Entropy is the idea that things tend towards um disaster and
3:203 minutes, 20 secondsuh floating away from each other and collapse. And this is exactly how most software systems behave too is that every time you make a change to a codebase, if you're only thinking about
3:293 minutes, 29 secondsthat change, not thinking about the design of the whole system, your codebase is going to get worse and worse and worse. And that's what I was seeing.
3:373 minutes, 37 secondsEverything inside the specs to code idea that you just run the compiler again and again was making worse code. Now there's
3:443 minutes, 44 secondsan idea that sort of drives the specs to code movement which is that code is cheap. Raise your hand if you've heard that phrase before that code is cheap.
3:523 minutes, 52 secondsYeah.
3:553 minutes, 55 secondsWell, I don't think this is right. I think code is not cheap. In fact, bad code is the most expensive it's ever
4:024 minutes, 2 secondsbeen. Because if you have a codebase that's hard to change, you're not able to take all of the bounty that AI can
4:094 minutes, 9 secondsoffer because AI in a good codebase actually does really, really well.
4:154 minutes, 15 secondsAnd this means good code bases matter more than ever, which means software fundamentals matter more than ever. That's the thesis of this talk. So,
4:224 minutes, 22 secondslet's actually get into practical stuff.
4:254 minutes, 25 secondsI'm going to talk about different failure modes that you may have experienced or you may not have experienced yet with AI and how you can avoid them by just going back to old
4:334 minutes, 33 secondsbooks and looking at good software practices. Sound good? So, the first one is that the AI didn't do what I wanted.
4:404 minutes, 40 secondsYou know, I I thought I had a good idea in my head and the AI just did something totally different or it did some uh like specs that I you know, it just made
4:484 minutes, 48 secondssomething I didn't want. Raise your hand if you've hit this mode.
4:514 minutes, 51 secondsCool. Okay. Well, this is what they say in the pragmatic programmer is that no one knows exactly what they want. Is
4:594 minutes, 59 secondsthat you and the AI, there is a communication barrier there, right? And so when you're talking to the AI, that's kind of like the AI doing its
5:075 minutes, 7 secondsrequirements gathering. It's basically working out from you what it is that you need. And I realized that there was
5:155 minutes, 15 secondsanother book, Frederick P. Brooks, the design of design, and it talks about this idea called the design concept. is that when you have more than one person
5:245 minutes, 24 secondsdesigning something together, you have this idea sort of floating between you,
5:285 minutes, 28 secondsthis ephemeral idea of the thing that you're building. And that thing that you're building or the idea of it is called the design concept. It's not an
5:365 minutes, 36 secondsasset. It's not something you can put in a markdown file. It is the invisible sort of theory of what you're building.
5:445 minutes, 44 secondsAnd so I thought, okay, that's what's going on. Me and the AI don't share a design concept. So I came up with a skill. The skill is very very simple.
5:535 minutes, 53 secondsIt's called grill me and it looks like this. Interview me relentlessly about every aspect of this plan until we reach
6:016 minutes, 1 seconda shared understanding. Walk down each branch of the design tree which is another thing from Frederick P. Brooks resolving dependencies between decisions
6:096 minutes, 9 secondsone by one. This skill is like uh the repo containing this skill has like 13,000 stars or something like it just went nuts. Went viral. People love this
6:176 minutes, 17 secondsthing. it. These couple of lines means the AI asks you like 40 questions, 60 questions. I've had it ask uh people a
6:256 minutes, 25 secondshundred questions before it's satisfied they've reached a shared understanding.
6:296 minutes, 29 secondsAnd it means it turns the AI into a kind of adversary where it's just continually pinging you ideas and trying to reach a
6:366 minutes, 36 secondsshared understanding. And that means that the conversation that you then generate, you can take that and turn it into a product requirements document or something. or if it's a small change,
6:476 minutes, 47 secondsyou can just uh do turn it directly into issues and then your AFK agent will then
6:536 minutes, 53 secondspick it up. And don't at me on this, but I personally believe this is better than the default plan mode in the tool that I
7:027 minutes, 2 secondsuse, which is claw code. Plan mode is extremely eager to create an asset. It really wants to uh just create a plan
7:107 minutes, 10 secondsand start working. whereas I think it's a lot nicer to reach a shared design concept first. So that's tip number one.
7:217 minutes, 21 secondsNow failure mode number two is that the AI is just way too verbose.
7:267 minutes, 26 secondsIt's like you're almost talking across purposes with the AI. Raise your hand if you uh feel this. If you ever experience that failure mode. Yeah. It's kind of
7:337 minutes, 33 secondslike the AI is like talking just using too many words to try to communicate what it's doing. It's not like you're talking uh using the same language. And this to me felt very very familiar.
7:447 minutes, 44 secondsRight? If you've ever been a developer for a long time and you've worked with let's say domain experts, someone building an application um let's say the
7:527 minutes, 52 secondsdomain expert wants you to build something on uh I don't know microchips. You have no idea what microchips are.
7:577 minutes, 57 secondsYou need to establish some kind of shared language, right? Because otherwise they're going to be using terms you don't understand. You're going to be translating that into code that
8:048 minutes, 4 secondsmaybe you don't even understand and certainly the domain expert won't. And so there's this kind of language gap between you and the domain expert. And so I went back to domain driven design.
8:168 minutes, 16 secondsDDD, this is something I'm still kind of on the edge of exploring, but everything I'm reading about DDD is just music to
8:238 minutes, 23 secondsmy ears. I freaking love it. And DDD has a concept of a ubiquitous language.
8:308 minutes, 30 secondsWith ubiquitous language, conversations among developers and expressions of the code and conversations with domain experts are all derived from the same
8:388 minutes, 38 secondsdomain model. It's essentially a markdown file full of a list of terms that you and the AI have in common. And you really focus on those terms and you
8:468 minutes, 46 secondsreally make sure that they're aligned with what it actually means and you use them all the time in the code when you're talking about the code when you're talking to domain experts or in
8:558 minutes, 55 secondsour case when you're talking with AI. So I made a skill. This skill is the ubiquitous language skill. Basically
9:029 minutes, 2 secondsjust scans your codebase, looks for terminology, and then um creates a markdown file. Creates the ubiquitous
9:109 minutes, 10 secondslanguage markdown file. A bunch of markdown tables with all of the terminology. And this then I pass it to the AI and I'm able to read it to and I
9:199 minutes, 19 secondsactually have it open all the time when I'm grilling with the AI and planning and that. And what I noticed by reading the thinking traces of the AI, it not only improves the planning, but it
9:289 minutes, 28 secondsallows the AI to think in a less verbose way and actually means that the implementation is more aligned with what
9:359 minutes, 35 secondsyou actually planned. So this has absolutely been a powerhouse. It's been unbelievably good. So that's tip number two. Create a shared language with the
9:449 minutes, 44 secondsAI. So okay, let's imagine that you've aligned with the AI. You know what it is you're supposed to be building. the AI
9:519 minutes, 51 secondshas built the right thing, but it doesn't work. Raise your hands if that's happened to you. Yeah, just doesn't
9:589 minutes, 58 secondswork. Well, there's an obvious thing that we can do to make that better,
10:0310 minutes, 3 secondswhich is we can use feedback loops. We can use um static types. You know, if you're not using TypeScript, u that's crazy. Uh if you're not using uh if
10:1210 minutes, 12 secondsyou're building a front-end app and you're not giving it the LM access to the browser so it can look around,
10:1710 minutes, 17 secondsabsolutely needs that. And you obviously also need automated tests.
10:2310 minutes, 23 secondsAnd one sort of thing I notice here is that even with these feedback loops, the LLM doesn't use them very well. It
10:3210 minutes, 32 secondsdoesn't kind of like get the most out of its feedback loops in the way that a veteran developer would. And so it does what it tends to do is just does way too
10:4010 minutes, 40 secondsmuch at once. it will produce like huge amounts of code and then think, "Oh, I should probably type check that actually or I should uh yeah, maybe check a test
10:4810 minutes, 48 secondson that or maybe do something like that." And this in the pragmatic programmer they describe as outrunning your headlights as essentially driving
10:5610 minutes, 56 secondstoo fast because the rate of feedback is your speed limit. The rate of feedback is your speed limit, which means that
11:0411 minutes, 4 secondsyou should be testing as you go, taking small deliberate steps. And the AI by default is really not very good at that.
11:1211 minutes, 12 secondsAnd so skill number three is TDD. You should be using testdriven development because TDD forces the LLM to really
11:2211 minutes, 22 secondstake small steps. You create a test first. You make that test pass and then you refactor the code to make it nicer and consider the design.
11:3211 minutes, 32 secondsThe issue here is that testing is really hard. Testing has always been hard.
11:3811 minutes, 38 secondsAnd the reason for that is there are a ton of different decisions you need to make when you write a test. You need to figure out how
11:4711 minutes, 47 secondsbig a unit do you want to test. You need to figure out what to mock. You need to figure out what behaviors do you even want to test in the first place. And all
11:5611 minutes, 56 secondsof these decisions are dependent. So if you are testing a really big unit like an entire massive application, then it might be quite flaky. You might not want to test that many behaviors. you know,
12:0612 minutes, 6 secondsif you only test this unit, you need to mock this unit. You know, it's all interlin. And I've been thinking about this for years for my entire development career.
12:1512 minutes, 15 secondsAnd what we notice is that good code bases are easy code bases to test,
12:2012 minutes, 20 secondsright? So, here we're starting to get back to the idea of code being important is that the better your codebase is, the better your feedback loops are. Because
12:2912 minutes, 29 secondsyou're able to um give better feedback to the LM, it produces better code.
12:3512 minutes, 35 secondsAnd so I thought what does a good codebase what does a testable codebase look like? Again we go to John erhout.
12:4212 minutes, 42 secondsHe talks about having deep modules in your codebase. Not shallow modules not lots of modules that expose like kind of
12:5012 minutes, 50 secondsum lots of functions. They should be relatively few large deep modules with simple interfaces. Let's compare them quickly.
12:5912 minutes, 59 secondsDeep modules, lots of functionality hidden behind a simple interface, hiding the complexity. You can look inside the deep module if you want to, but you
13:0713 minutes, 7 secondsdon't need to. You can just use the interface. Shallow modules, not much functionality, complex interface.
13:1413 minutes, 14 secondsAnd I'll just wait for you to take the photos.
13:1813 minutes, 18 secondsShallow modules in a codebase kind of look like this, where you have a ton of different tiny little blobs that the AI has to walk through and navigate. And
13:2713 minutes, 27 secondsthis is really hard for the AI to explore actually. And so often what you'll see is if you have a codebase like this, which AI is really good at
13:3413 minutes, 34 secondscreating code bases like this is that you'll have a situation where AI doesn't understand what your code is doing. It will attempt to explore the code, but
13:4313 minutes, 43 secondsbecause it's poorly laid out, filled with shallow modules, it doesn't maybe get to the right module in time or doesn't understand all the dependencies,
13:5013 minutes, 50 secondsall that stuff. It doesn't understand your code. And so what does a codebase full of deep modules look like? Well, it
13:5813 minutes, 58 secondslooks like this where it's the same code, but it's just structured inside boundaries where you have these interfaces on the top.
14:0814 minutes, 8 secondsAnd these interfaces, you should probably have a lot of control over them and design them really well. Otherwise, you know, AI might mess up the design.
14:1714 minutes, 17 secondsBut the implementation, you can kind of leave that to the AI a bit.
14:2114 minutes, 21 secondsSo, how do you turn a codebase that looks like this into a codebase that looks like that? Well, I've got a skill for that. Improve codebase architecture.
14:3214 minutes, 32 secondsTurns out this is not it's quite complicated to do this, but it's a like a set of steps that you can reusably do again and again. You just sort of
14:4114 minutes, 41 secondsexplore the codebase, look for opportunities where there's code that's kind of um related, and wrap all of that in a deep module.
14:5014 minutes, 50 secondsAnd this is a testable codebase because the boundaries around this code are so so simple. You test at the interface,
14:5714 minutes, 57 secondsyou verify using that interface and you're good to go. And so this is a codebase that rewards TDD.
15:0415 minutes, 4 secondsBut how about failure bone number six,
15:0615 minutes, 6 secondswhich is your okay, let's say your feedback loops are working. Let's say that things are kicking into gear.
15:1115 minutes, 11 secondsYou're able to ship more code than you ever have before, but your brain can't keep up, right? Uh, raise your hand if
15:1815 minutes, 18 secondsyou felt more tired than you have ever before in your development career. Yeah,
15:2215 minutes, 22 secondsme too. It's knackering. And I think that this is a codebase that actually makes it harder for your brain because
15:3015 minutes, 30 secondsyou as well as the AI need to keep all of that information in your head.
15:3415 minutes, 34 secondsWhereas this, not only is it simpler for you to read and understand, it also means you can kind of treat these
15:4215 minutes, 42 secondsmodules or these deep modules as gray boxes.
15:4715 minutes, 47 secondsyou can kind of say okay I'm going to just design the interface but I'm not going to worry too much or not review
15:5415 minutes, 54 secondsthe implementation too much you can do this obviously with uh things that are less critical in your application can't do this with uh you know various things
16:0216 minutes, 2 secondslike finance or whatever but in many many modules in your app you don't need to think about the implementation too much as long as you have a testable
16:1016 minutes, 10 secondsboundary outside the module and as long as you understand its purpose and can design it from the outside I have found this has really saved my brain because I
16:1816 minutes, 18 secondscan just go okay the AI I'll let you handle what's inside the big blob I'm just going to test from the outside and verify it so that's tip number five
16:2716 minutes, 27 secondsdesign the interface delegate the implementation but this means that whenever we're touching the code whenever we're
16:3516 minutes, 35 secondsplanning stuff we need to think about and be aware of the modules in our application we need to know that map really well it needs to be part of our
16:4316 minutes, 43 secondsubiquitous language we need to build into our planning skills as well. So my writer PRD inside the PRD I'm specific about the module changes and the
16:5216 minutes, 52 secondsinterfaces inside those modules how they're being modified. I'm thinking about them all the time. And this comes from Kent Beck. Invest in the design of
17:0017 minutesthe system every day. And this is the core of it right because specs the code we are not investing in the design of the system we are divesting from it.
17:1017 minutes, 10 secondsWe're getting rid of that. Whereas this I think is absolutely key.
17:1617 minutes, 16 secondsAnd so code is not cheap. That's the message I want you to take away. Code is important.
17:2317 minutes, 23 secondsAnd if we think about AI as a really great on the ground programmer, a kind of tactical programmer, a sergeant on
17:3017 minutes, 30 secondsthe ground making the code changes, you need someone above that. You need someone thinking on the strategic level
17:3817 minutes, 38 secondsand that's you. And that requires software fundamental skills that we've been using for 20 years for longer.
17:4617 minutes, 46 secondsNow, if you are interested in any of the skills I put up here, it's in the GitHub repo, Mac PCO skills. And if you're interested in the training that I do or
17:5417 minutes, 54 secondsuh any free stuff, I'm on YouTube, I'm on Twitter, but I'm also at aihero.dev where I have a newsletter that you can check out. Thank you so much. I hope
18:0218 minutes, 2 secondsthat this gives you confidence in this new AI age that you can actually make a good impact. Thank you.

