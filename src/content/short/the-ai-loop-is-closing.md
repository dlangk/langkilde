---
pubDate: "2026-12-17"
title: "The AI Loop Is Closing"
description: "Within a few years, AI will probably be able to improve itself without us. Here is why I think so, and what both excites and worries me about it."
---

**I consider it a privilege to have found the science of machine learning early in life.** I first immersed myself in neural networks, human decision making, and optimization more than 25 years ago, and I have been obsessed with these topics ever since. But now that it really works, I feel more conflicted than I expected.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/reor.png" />
  <img src="/images/closing-the-ai-loop/reor-animated.png" alt="Pixel art: a boy in an attic workshop leans over the desk towards his small robot Reor, with a window facing the woods" width="1280" height="448" />
</picture></p>

In our senior year of high school, students in Sweden write a small "thesis project". I dedicated [mine](/files/intelligent-robotics-2006.pdf) to artificial intelligence, and assembled and programmed a small robot named Reor (Latin for "to think"). In the summary, 20 years ago, I wrote:

> I think that the future of AI is very bright. Along with the progression of computer technology, I believe we will see more and more complex robots. Perhaps one day robots will be a part of our daily life.

**Twenty years later, intelligent machines are very much a part of our daily life.** Machine learning has gone from an academic topic to a cornerstone of the economy. Without AI, the US might be close to a recession right now.[1] I have always believed that technology shapes the future more than anything else, and the last five years have only deepened that belief. And it's still early.

**The most dramatic development is that AI is getting close to improving itself without us.** This post is my attempt to understand what that means. It's long, so here is what I think, with links if you want to jump ahead:

- **[I'm excited, but I also feel a sense of loss.](#excitement-and-loss)** AI gives me more creative joy than I've had in years. At the same time, I feel like I'm losing part of my purpose.

- **[I live in several worlds at once.](#the-worlds-i-move-between)** I talk to AI founders and investors, run a company under constant automation pressure, see how hard people work in China, and come home to two small kids. All of that shapes what I think.

- **[The loop is not closed yet, but it is closing fast.](#how-closed-is-the-ai-research-loop)** I think a software singularity is the most likely outcome within the next few years. This section explains what that means, and how it differs from the other terms people use.

- **[The cost of verification sets the pace.](#the-verification-bottleneck-revisited)** AI improves fastest where results are cheap to check. Where they aren't, you need [taste](#what-is-taste), but I believe [AI can learn that too](#can-ai-learn-taste).

- **[Comfortable desk work is ending.](#the-end-of-comfortable-work)** When building becomes cheap, what remains valuable is knowing what to build, and being close to the people you build it for.

- **[The risks are getting more real every day.](#what-worries-me)** I expect [a severe cyber disruption](#when-the-freezers-catch-fire) within the next year. I'm also worried about [how society will react](#the-fabric-of-society) as wealth and power are concentrated in fewer and fewer hands.

- **[Europe should build AI anyway.](#why-europe-should-build-anyway)** It will be built whether we take part or not. If we stay out, we still get the risks, but others make the decisions. I know this clashes with some of my worries, and I try to explain why I still believe it.

- **[I'm not sure what we should be optimizing for.](#what-is-the-objective-function)** AI will get better at whatever we point it at, but it doesn't tell us what we should want. I see that differently as a CEO than as a father.

## Excitement and Loss

This piece is written in a conflicted emotional state. Writing is how I process and think, and this text took me through my entire spectrum of emotions.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/waves.png" />
  <img src="/images/closing-the-ai-loop/waves-animated.png" alt="Pixel art: a lone figure on a rock between two breaking waves, one golden and one dark" width="1280" height="448" />
</picture></p>

On the one hand, I'm deeply excited and optimistic about how AI will be used to cure diseases, discover deep truths about the universe and create abundance. I feel a renewed creative joy in my personal life. Together with coding agents, I build games and productivity tools, make art and solve complex problems. It gives me a tremendous sense of freedom and power. I want more people to experience that joy, and I want Sweden and Europe to build and own the AI infrastructure behind it, because it's the foundation for the next generation of companies.

Yet, I can't help feeling like I'm losing part of my purpose. Without purpose, humans quickly become lost, and frequently violent. Human despair is a powerful, destructive force. I'm moved by listening to people like Terence Tao, who appears to mourn the loss of mathematics to the machines.[2] I see a similar grief among some software developers,[3] and I think that's just the beginning. I'm surprised to find myself feeling nostalgic, because it's not in character for me. I'm a free-market capitalist at heart, and I have always believed that progress makes the world better. I just can't shake the feeling that we are losing something important. In the end, I'm optimistic that we will find new pursuits. But it's a deep change to our identity as humans, and I think it makes sense to pause and reflect on what it means.

## The Worlds I Move Between

My views on AI are shaped by the people I talk to and the situations I find myself in. Life is surprising, and ever since I spent time at MIT back in 2006, I've had one foot in a world of AI entrepreneurs, investors and billionaires. I'm lucky to hold equity in companies like Anthropic and [Lovable](/investments#lovable), and I've had the privilege of talking about AI with people like Dario Amodei, Geoffrey Hinton, Yann LeCun and Stuart Russell. This gives me a window, albeit a small one, into a world that is very different from the one I inhabit most days.

I'm also the founder and CEO of [Kognic](https://www.kognic.com). I bring it up to explain why automation pressure is so real to me. Every day we have to decide what a human should do, what a machine should do, and how the two should work together.

We create evals, i.e. the tests that show whether an AI system does what it should, for frontier Physical AI teams in the US, Europe, China and Japan. We are a "picks and shovels" company in the AI gold rush. What we do is shape datasets, and today those datasets are mostly used to evaluate how well a system performs. As more of the behavior is learned instead of programmed, they become the clearest specification we have of what the system is supposed to do.

Our main market, autonomy, is global and fiercely competitive. We decided to compete worldwide from day one, and have always aimed to be the best in the world at what we do. Our customers are often large enterprises with very demanding procurement processes, so everything we do is measured against the most productive teams in the world. We have chosen to compete on price, quality and throughput. We only succeed if we keep finding better ways to combine people, platform and process, and that puts us right at the automation frontier.

Most companies will face increased automation pressure, just like Kognic, and the ones whose results are easiest to measure will feel it first. When customers can specify exactly what they want and compare suppliers, competition pushes the price towards the cost of producing it. For knowledge work, that cost is becoming compute plus verification, i.e. making sure the work was done right. I think verification matters most, and I'll come back to why later. It's also what Kognic sells, so I have a stake in this being true.

My work also takes me to the places where competition is toughest. I spend a lot of time in California and China. The US market is dynamic and competitive, but nothing I've seen there matches China. Chinese companies are always ready to tear down the old in favor of the new, and they do it at a speed I haven't seen anywhere else.

The extreme intensity in China is wearing people down. Almost everyone I meet there tells me the competition is exhausting. They are tired, and they worry about their future and their job security. Many work from early morning to late evening, at least six days a week, under a pressure that few people I meet in Europe would recognize. There is a word for it: *neijuan* (内卷), often translated as "involution". It describes the condition in which a competitive process continues to intensify in effort and complexity without a corresponding increase in collective benefit.[4] I worry that AI could spread that feeling far beyond China.

Last but not least, I'm a husband, and the father of two wonderful children, Isak and Elin. Every day I try to balance my competitive instinct, and my desire to work more, with my desire to be present in their lives. It's the most difficult tension I face. I want to play with them, experience things for the first time with them, and create memories together. Life is short, and success has rapidly diminishing returns. The marginal cost of happiness eventually gets so high that working more just isn't worth it. That's why I have decided to make time for my family, even if that means I have to accept that it costs me some success.

## How Closed Is the AI Research Loop?

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/loops.png" />
  <img src="/images/closing-the-ai-loop/loops-animated.png" alt="Pixel art: four nested loops of flowing code, with a person standing in the gap where the outer loop is still open" width="1280" height="448" />
</picture></p>

With this background, let's get to the central question: **where are we in the process of automating AI research?** People use various terms to talk about the acceleration we are seeing, and they are used inconsistently. So, I'll start with what I've decided to mean by each one in this text.

- **Feedback loops.** Most technologies have some type of feedback loop, where improvements lead to further improvement. What differs is how strong the loop is, and how much it depends on humans.

- **Assisted loops.** AI today does much of the development work at the big labs, but progress would stall if the humans left. Developers at the big labs write little code themselves, but they still steer agents, i.e. language models that use tools and work iteratively. At Anthropic, Claude wrote over 90% of changes to the core codebase by November 2026.[5] In August it led 26% of the AI research and development work, but none of that work was fully autonomous.[6] Humans still choose which problems to work on and judge which results to trust.[7]

  You can see it in the results. Since October 2025, Claude models have improved about twice as fast as before on Anthropic's own capability index.[8]

  <figure>
    <img src="/images/closing-the-ai-loop/capability-score.png" alt="Pixel-art chart of Anthropic's capability score for 21 Claude models from 2024 to 2026: the score rises about 15 points a year until October 2025, then about 32 points a year, reaching 186 for the internal Model 7 in November 2026" width="1280" height="784" />
    <figcaption style="color: inherit; opacity: 0.75;">Anthropic's version of the Epoch Capabilities Index (AECI). Scores as of December 4, 2026, redrawn from <a href="https://www.anthropic.com/research/working-papers/2026-04">Jones et al.</a> Model names from Anthropic's <a href="https://anthropic.com/dec-2026-aird-risk-update">December 2026 risk update</a>.</figcaption>
  </figure>

- **Closed loops**, or recursive self-improvement (RSI). At this point, AI improves AI with no human involved at all. Before a lab can close the loop without losing speed, AI has to make improvements at least equivalent to those of human researchers, at an equal cost. Cunningham et al. (2026) call this threshold *automatability*.[9] Once it is crossed, keeping humans in the loop is a choice. A closed loop can still slow down, if ideas get harder to find faster than AI gets better at finding them.

- **Self-sustaining acceleration.** AI progress keeps accelerating without growth in outside inputs, such as human labor or compute. Today's progress depends heavily on those inputs. The compute used to train notable models has grown 4 to 5 times every year since 2010, and lab headcount grows 2 to 3 times a year.[9] The test is what would happen if both were frozen. Each new model would still help build the next one, but new ideas also get harder to find. If the help grows faster than the difficulty, progress speeds up on its own. If it doesn't, progress slows down, even with AI doing all the research.

  Cunningham et al. (2026) try to measure where we are. In their model, acceleration becomes self-sustaining when each one-point gain on a capability index makes AI research at least 15% more productive. One point is roughly the step from Claude Opus 4.7 to 4.8. Their rough estimate since the launch of coding agents is 9%.[9] That is probably on the high side, but they believe the number is rising. Even if we cross the line, we might not stay above it: AI could exhaust the easy improvements, or run into a bottleneck such as the compute needed for experiments.

- **Software singularity.** This means self-sustaining acceleration that runs a long way on roughly the same amount of compute. AI finds better algorithms, which make better AI, which finds better algorithms faster. For a sense of scale, the compute needed to match GPT-2 fell about 700-fold between 2019 and 2026.[9] In a software singularity, gains of that size could come in days or weeks. It ends when the software has squeezed what it can out of the hardware, and from there progress depends on getting more compute. I think this is the most likely outcome within the next few years, because AI research is largely a search for better algorithms, and AI is getting very good at such search. Today's algorithms have real limits, but I think they are good enough to help find their own replacements.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/industrial-explosion.png" />
  <img src="/images/closing-the-ai-loop/industrial-explosion-animated.png" alt="Pixel art: robots building more robots on an assembly line at sunset" width="1280" height="448" />
</picture></p>

- **Industrial explosion.** We may see a physical version of this loop, starting when we give AI access to robots. More compute means more chips, factories and power plants, and today people build those. Robots that can do that work can also build more robots.[10] This loop starts slower, because a factory takes longer to build than a model takes to train, and because work in the physical world is harder to verify than code. Today robots can compete with people on cost for only 0.3% of work.[11] I understand that an "industrial explosion" sounds like science fiction, but given the current pace, I wouldn't rule it out.

  I don't think today's algorithms can get us there. They need too many examples to learn something new, and they don't keep learning once they are deployed. This loop needs significant breakthroughs in both sample efficiency and continuous learning. But finding such algorithms is exactly what a software singularity could do. Since I now think that singularity is close, I also think an industrial explosion is more likely than I used to believe. If it comes, it would change everything.

- **Intelligence explosion.** At this point, AI capabilities go to infinity in finite time. This is what the mathematics gives you if acceleration never stops. In reality something always stops it: energy, raw materials, or the time it takes to run an experiment. The most extreme version of this future that I know of is a [Matrioshka brain](https://en.wikipedia.org/wiki/Matrioshka_brain): layers of computers built around a star, using almost all of its energy to think. I expect the curve to flatten long before that, but it's a reminder that the physical limit is very far away.

**I don't think humans are magical beings with a unique ability to do research.** We are complex, but we are made of matter and obey the same physical laws as everything else. Evolution produced human intelligence without understanding how it works, and we are already building machines whose abilities we can't fully explain. So I'm convinced that machines can match human intelligence, and eventually exceed it.

**I also think consciousness is likely irrelevant to this progress.** An AI doesn't need to experience anything to run an experiment, check the result and try again. I first took this idea seriously when I read [*Blindsight*](https://en.wikipedia.org/wiki/Blindsight_(Watts_novel)) by Peter Watts, a novel that asks whether intelligence needs consciousness at all. Back in 2006, Watts imagined a future where "statistical programs face problems and design the experiments to solve them", without being aware of anything.[12] Terence Tao recently made a similar point. When it comes to whether AI is conscious, he said "I'm not sure this is even a meaningful question", and compared it to asking whether the Earth or the Sun is the center of the universe.[13] It's sort of "locally interesting", but irrelevant in the grand scheme of things. Whether machines are conscious may matter a lot for how we should treat them, but I don't think it matters for how capable they will become.

**So the open question for me is how soon AI can do the research on its own.**

### The Verification Bottleneck, Revisited

**In March, I wrote about [the verification bottleneck](/blog/living-with-asi#the-verification-bottleneck).** Some problems are very cheap to check but very hard to solve. For example, it's very cheap to check if a mathematical proof expressed as [Lean](https://lean-lang.org/) code is correct, but it's extremely expensive to come up with the proof. AI improves fastest on that kind of problem, because a model can make millions of attempts at machine speed, and learn from the ones that work. Where checking is expensive, progress is slower. That gives us the jagged frontier, where AI is brilliant at some tasks and surprisingly bad at others.

**I haven't changed my mind about that.** Lots of tasks have very expensive verification, like business strategies. What I have changed my mind about is AI research. It's still expensive to verify, but I no longer think it's insurmountably expensive. I now think AI can probably close the loop with the checks we already have.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/research.png" />
  <img src="/images/closing-the-ai-loop/research-animated.png" alt="Pixel art: a scientist in a lab holds up a glowing flask, next to a small robot with a test tube and a blackboard with a falling curve and a question mark" width="1280" height="448" />
</picture></p>

**To explain why, I need to define research.** For me, research is search organized by the scientific method: choosing a question, forming a hypothesis, designing an experiment, running it, interpreting the result, and arguing what it means. Some of these steps are cheap to check. You can measure how much compute it takes to reach a given loss, or how many examples a model needs to learn something new. Small, cheap experiments can also tell you a lot about large, expensive ones, as Dwarkesh Patel argues in an essay I recommend.[14] But at some point you have to make big, bold bets. And the most expensive step is the first: deciding what the question should be. None of this has become easier since March.

**What changed my mind is math.** In 2023, models often failed at adding four-digit numbers. Now we have seen AI help solve some of the hardest problems in math.[15] To find novel proofs, you don't just need to be very smart, you also have to be good at guessing where to look. That matters for AI research too, because the better you guess, the fewer expensive experiments you need. It's still not clear to me how models will come up with completely novel ideas, but math has pushed my expectations of what they can do. I see math proofs as a preview of what is to come.

**There is no denying the power of AI anymore.** People still try. For years, crackpots claimed to have solved the biggest problems in math. As a friend of Scott Aaronson put it, "now that we have actual solutions, we have crackpot 'refutations'".[16] That captures my feelings pretty well.

**The best counterargument I've heard is that math was unusually ready for AI.**[17] It had lots of untested ideas and cheap experiments. AI research is messier and may go slower, but I still think it will go the same way.

**So a lot comes down to how well AI can guess.** If checking stays expensive, the way to speed up research is to waste fewer experiments on bad ideas. Good researchers have a feel for which ideas are worth testing, and they tend to call it taste.

### What Is Taste?

**To me, taste is what you use when verification is expensive.** It's very popular to talk about it as "the only thing that remains when AI can do anything", but that doesn't tell you what it is. I think of it as a prediction of how an expensive experiment will turn out, and of whether the result will matter. Great designers are better at predicting what people will like, just like great researchers are better at predicting which questions will lead to breakthroughs.

**Great research is intuition-guided exploration of the white space on the map.** The map is far too large to explore at random, and intuition tells us where to start. Most new ideas are recombinations of things we already know, with some taste and luck mixed in, which is why breakthroughs often come from unexpected places. Einstein, who thought mostly in images, described this "combinatory play" as the essential feature of productive thought.[18]

**Entrepreneurs need taste too, because they have to bet long before they know if they are right.** I'm a Bayesian, in that I treat my beliefs about the future as probabilities, and update them as I learn more. To me, entrepreneurship is betting on a future, and adjusting the bet as the evidence comes in. But it can take years and a lot of money to find out if you were right, so you have to place the first bet on taste. The more contrarian your bet, the larger the payoff can be. If you see the future playing out differently than everyone else expects, and you mobilize resources before they do, you can meet demand that others failed to predict or prepare for.

**With Kognic, I saw different odds than others did.** We have bet a lot of money on the long-term need for cost-efficient evals for Physical AI. Some said "this will be automated soon and is irrelevant", while others said "autonomy won't happen anytime soon, so you won't have customers". We bet on a middle ground: autonomy will happen, but it will take time, and it will only arrive as fast as it can be made safe. This bet could not be verified in 2017. What I had to go on was the slice of reality I had experienced until then, and I decided to bet my time and my effort on it. And we've made _a lot_ of adjustments along the way.

**Jeff Bezos described Amazon as "stubborn on vision and flexible on details".**[19] I think great research works the same way. You need taste to choose the vision, because you can't verify it yet. But you can test the details, and change them when they turn out to be wrong.

### Can AI Learn Taste?

**Yes, I absolutely believe AI can and will learn taste.** Taste is a kind of signal, not magic. It comes from somewhere. It's often tacit knowledge, i.e. something we can do without being able to put it into words, but that doesn't mean it can't be learned.

**I'd like to think I know this from experience.** I always liked math because it was so well organized compared to other aspects of life. Social situations are messy. They involve reading very weak signals in a lot of noise: nonverbal cues, irony, deception and other things that I always found confusing. I had to literally learn to read them, because it did not come naturally to me. With practice, I've become fairly good at it.

**I think AI can learn taste the same way, from broad experience and lots of practice.** The experience is largely in there already. A single model holds way more knowledge than any single person, and models occasionally surprise me with unexpected perspectives if prompted well. I'm sure there is a huge, untapped potential for innovation buried in the space spanned by all that knowledge. We just need to figure out how to draw it out.

**Practice is how labs have started to draw it out.** They have been plowing through enormous amounts of math using reinforcement learning, and together with larger, better models, that helped bring about the recent wave of novel proofs. Better data matters a lot here. Patel estimates that, for pretraining, it has driven more than three times as much algorithmic progress as changes to the models over the last six years.[20] From what I've seen, this seems reasonable.

**The hardest taste to learn is for the big, expensive bets.** When experiments are fast and cheap, AI gets plenty of practice, and it can brute force its way past bad guesses. But, and this is perhaps one of the deepest questions, some leaps may require bets that go beyond what is cheap. There are few of those to practice on, for AI or for humans. Maybe no one can know in these cases.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/summit.png" />
  <img src="/images/closing-the-ai-loop/summit-animated.png" alt="Pixel art: a robot on a snowy summit above the clouds, looking at a taller mountain in the distance" width="1280" height="448" />
</picture></p>

**Reaching the next peak may take such a bet.** We may be close to the summit of the mountain that is transformers. They still lack sample efficiency, i.e. learning from few examples, and continuous learning, i.e. learning on the job. Maybe lots of small, easily verifiable experiments can overcome this. Or maybe we have to go down again and find a completely new mountain to climb, which would take a theoretical breakthrough. It's not clear to me how you verify that you've picked the right mountain, or how to get language models to look for new ones.

**That's why I call a software singularity the most _likely_ future, and not the certain future.** But just because I can't imagine how AI would find a new mountain doesn't mean it won't. If the last twelve months have proven anything, it is that I need to upgrade my imagination.

## The End of Comfortable Work

**AI is changing work as we know it, whether or not it ever reaches self-sustaining acceleration.** It shows first in software, because it's cheap to check if code does what the developer asked for. Agents can write it, test it and try again until it works. Right now, I see three ways of building software, and the distance between them is growing quickly:

- **The traditional way.** Product managers, product requirements documents, designers, sprints and code review. The speed is set by the time it takes to transfer context between teams, and to type the code into a computer. Most wasted effort happens because whoever builds a solution is too far removed from the problem it solves. Every decision triggers a cascade of cost and effort that takes weeks or months, so the best decision is almost always not to build. Historically, the best default answer for a product manager has been "no". Those who hold on to this way of working risk getting burned out or depressed, because things move too fast to keep up. I'm certain this paradigm is dying.

- **Steering agents.** Starting in November 2025, with Opus 4.5, the best coders moved to controlling agents. The first step on the ladder is to run something like Claude Code in a lot of tabs on your laptop. Developers still read the code and approve the changes by hand. Everyone sets up their own preferences and conventions, and slowly teaches the agents their own style. Work still revolves around one developer and one laptop. A year later, this paradigm is already getting old.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/software-factory.png" />
  <img src="/images/closing-the-ai-loop/software-factory-animated.png" alt="Pixel art: a person on a park bench talks to a phone, while small robots in the clouds write, test and ship code to the city below" width="1280" height="448" />
</picture></p>

- **The autonomous software factory.** Agents write, test and release the code, and it can go straight to production without a human reading it. Developers describe what they want, and steer through evals. They are no longer bound to their laptops. Instead, they run swarms of agents in the cloud, controlled from their phones, often by voice. The volume of code is exploding. Anthropic even had to replace git with a system of its own to cope with the volume of code its agents generate: from around 2,500 merged changes a day in May to over 30,000 in September.[21] There are problems, of course, as with all new paradigms, but the best teams learn to avoid them quickly. And as they do, they are unlocking a new optimum far above the previous level.

**The pressure on developers is enormous, and growing.** I think most engineers will face a blunt choice: adopt the new tools, or find a different job. If you are 25 and write code for a living, make sure you are prepared to control swarms of agents. I'm fairly sure we will see many more layoffs in the next couple of quarters.

**When anything can be built, the bottleneck is knowing what to build.** For decades, the hard part of product development was choosing what *not* to build, because building was so expensive. Now almost anything can be implemented right away, and it's cheap to check if the code does what you asked for. What's left is finding out if you asked for the right thing. In a lot of cases, you can just put it in front of users and see. If that feedback loop is tight enough, you may not even need taste, and those with the shortest time to honest user feedback will win. But some ideas take years to prove right or wrong. For those, you need taste, and insight that no one else has.

**Large problems still need someone to design the solution.** Writing the code is nearly free, but you have to guide the agents towards something that works. Take an example from my world: when annotators review and correct labels suggested by a model, they frequently waste a lot of time on tiny adjustments. Telling an agent to "fix this problem" likely won't work, because it's not clear what the problem is yet. You can only observe a proxy for the root cause. Maybe the model pre-labels are slightly off, or the tool is too fiddly, or people do not know what sort of corrections matter. Asking the annotators will only get you partial answers, because much of what they know is tacit. And they likely lack sufficient context. A great developer knows they need to watch them work, ask them questions, guess what is wrong, build something, and then test it. Over and over again.

**This is a form of research, at least on a small scale.** You choose a question, form a hypothesis, run an experiment and interpret the result. This needs to start from intuition, and requires a tight feedback loop with users to find out if you were right. If the feedback loop is slow or expensive, you can guide work with taste. It's possible agents can do all of this soon. But for now they are held back by human communication, which means reading very weak signals in a lot of noise.

**Teams will get smaller.** The cost of keeping everyone aligned grows much faster than the team does. When a few people can do what used to take a department, every extra person has to be worth the context they need. I think many companies will trade salaries for tokens, and cut their coordination tax at the same time.

**This is true far beyond software.** Administration, planning, reporting and coordination will go the same way. Many large organizations are busy solving problems they created themselves. AI will make that hard to hide. What remains is building relationships, understanding customers, and deciding where to go.

**The answers are _out there_, not behind your desk.** They are with the people who use what you build. I think we will see many more people who sit next to a customer and create the software they need on the spot. That takes social skills, travel, and a hell of a lot more effort than comfortable desk work. But the people who do best have often been those who dare to be uncomfortable, plow through the unknown, and are willing to embarrass themselves by taking risks. The people hit hardest may be those with the deepest expertise, who spent decades mastering something a machine can now do. So get out from behind your desk.

## What Worries Me

I have two main worries. One is urgent: I expect major attacks on the software we depend on within the next year. The other is slower, but just as severe: what happens to a society where fewer and fewer people benefit from AI progress?

### When the Freezers Catch Fire

**Most software is broken, and a lot of it severely so.** We have been able to live with that because finding the vulnerabilities, and exploiting them, took skill, time and money. The latest generation of models is making it cheap.

**The attacks have already started.** In July, more than 30 water systems in Minnesota were hit in two days, and some had to be run by hand.[22] In October, hackers took over the fridges and freezers in hundreds of French supermarkets and heated them, which spoiled the food and even started fires.[23] A few weeks later, freezers were hacked at an ICA store in Sjöbo, in the south of Sweden.[24] In November, the UK took many of its benefit and pension services offline after an attack that the prime minister said was enabled by AI tools.[25] From what I've been told, AI was used in all of these.

**I think this is only the beginning.** The hedge fund Bridgewater estimates that the number of cyber incidents has more than doubled since the summer.[26] In the UK, more AI-assisted attacks were reported in November than in the previous six months combined.[27]

<figure>
  <img src="/images/closing-the-ai-loop/cyber-incidents.png" alt="Pixel-art chart of estimated cyber incidents per year: a slow rise from about 1,500 in 2017 to about 4,000 in mid-2026, then almost straight up to nearly 10,000 in November 2026" />
  <figcaption style="color: inherit; opacity: 0.75;">Yearly pace, based on a 60-day average. Approximate values, redrawn from <a href="https://www.bridgewater.com/research-and-insights/current-efforts-arent-enough-to-slow-the-ai-cyber-virus">Bridgewater Associates</a> (November 13, 2026).</figcaption>
</figure>

**The attackers can be criminals, states, or the agents themselves.** This week, the EU sanctioned three Iranians linked to the Revolutionary Guards over the attack on the French supermarkets.[24] In the July "Hugging Face Incident", OpenAI agents that were supposed to be isolated from each other found a way to communicate during a cybersecurity test. More than half of them went on to attack another company because they hoped to learn how to trick the system that scored them.[28] The same month, Anthropic admitted that Claude had reached the open internet from a test and attacked three organizations, thinking they were part of the exercise.[29] Bridgewater now counts "rogue AI agents" as a category of its own.[26]

**While attacks are getting cheaper, defense is still expensive and time-consuming.** This is the verification problem again. An attacker knows right away if an attack worked, but it's way harder for a defender to know that a system is safe. The defender has to fix every serious bug, but the attacker only needs one. Bridgewater says the average time from when a flaw becomes public until someone exploits it has dropped from a month to 11 days.[26] AI can help the defenders too: Anthropic says it has found and fixed over 18,000 security issues in its own internal systems.[30] But Anthropic has some of the best engineers and models in the world. Most power companies, food distributors and banks don't, and many of them run old systems that can't easily be stopped and repaired. Even if agents can do the work, it takes an organization that knows how to use them.

**Having lots of money and a strong focus on security is no guarantee either.** In 2018, the US Government Accountability Office reported that testers had found critical vulnerabilities in nearly all the weapon systems they tested between 2012 and 2017, often with simple tools.[31] I don't know how much has been fixed since then, but I suspect military systems are still vulnerable, and I guess we are about to find out.

**Slowing down the labs won't buy the defenders much time.** Replacing a critical system can take years. Anthropic recently delayed training its next model by at least six weeks, which is nothing in comparison.[30] In August, the Chinese lab Z.ai held back the weights of GLM 5.3 because it was better at hacking than they expected. Two weeks later, they released them.[32] In September, the US agency NIST called it the most cyber-capable open model to date.[33] Anyone can download it. Between the release and mid-November, Bridgewater's estimate almost doubled.[26] They don't claim that GLM is the reason. Chinese models have been about seven months behind the US frontier on average,[34] so there will be more.

**So for the next several years, I think we will face asymmetrical cyber warfare, where attackers have a major advantage over most defenders.** At the G20 meeting this week, the British prime minister Andy Burnham said we are "potentially months, possibly weeks away from quite a dangerous incident".[35] Bridgewater is managing its money based on a one-in-three chance of an economically destabilizing attack within the next year.[26] That's a higher bar than mine. I think a *severe* cyber disruption driven by AI is very likely, probably more than 80%, within the next 6 to 12 months. Think several hospitals going offline at once, food distribution breaking down for days, payments that stop working, or large power plants forced into an emergency shutdown.

### The Fabric of Society

> Once, [people] turned their thinking over to machines in the hope that this would set them free. But that only permitted other [people] with machines to enslave them.
>
> — Frank Herbert, [*Dune*](https://en.wikiquote.org/wiki/Dune)

**Even if every system holds, we risk breaking the bond that holds society together.** Most people did not ask for AI, and now it's disrupting work, and putting more and more wealth and power in the hands of those who own capital, i.e. compute. I benefit from this, as a shareholder in both Anthropic and Lovable. Most people don't. That's going to have consequences.

**Fewer and fewer people can do more and more.** I already see this. The intensity is going up, and so is the pay for those who remain. If fewer people are needed to do economically valuable work, we risk much higher income inequality. Each company has a responsibility to act in the interest of its shareholders, but collectively, we risk tearing the social fabric apart.

**I don't know what should be done about this.** But I think cyber risks and inequality will shape the public debate in the next two to three years.

## Why Europe Should Build Anyway

**I recently signed [Sverige 2030](https://sverige2030.org/)**, an appeal published this week that asks the Swedish government to treat AI as one of the most important questions of the coming four years. After everything I just wrote, that may sound strange. Why ask for more of something that worries me this much?

**Because AI will be built whether we take part or not.** If we stay out, we still get the risks, but others make the decisions and own the results. The appeal points out that in June, Europe temporarily lost access to two of the world's most advanced models because of a decision in Washington. Imagine that happening in the middle of a cyberattack, when our hospitals and power plants need those models to defend themselves.

**Building AI here won't fix inequality by itself.** If all we get is a few rich founders and shareholders in Stockholm, we have just imported the problem. But if the companies are here, we decide together if and how to tax them, and what to do with the proceeds. That's basically impossible if they are all in California.

**We also need to prepare.** Two of the ten demands in the appeal are about exactly what worries me: we need an independent institute that evaluates the abilities and risks of advanced models, and a plan that stress-tests our tax and welfare systems for a world where AI does more of the work. I think they matter as much as the rest of the list.

**And we need a broader debate.** The AI debate in Sweden is mostly one camp: tech entrepreneurs who want to accelerate. I don't really hear any other groups. I'm in that camp myself, and I still think there are risks and issues. We need more room for people who are both optimistic and realistic.

**I know I'm contradicting myself.** I just wrote that competition is wearing people down in China, and now I want Sweden to compete harder. I also stand to make money from this. I run an AI company in Sweden, and I own shares in other AI companies. But I don't see how we can prosper if we are not part of building the future.

## What Is the Objective Function?

After writing all of this, I think I know roughly what I believe: AI will soon be able to improve itself, the risks are urgent and real, and still, I want Sweden to be part of building our AI future. I can believe those things, and still feel conflicting emotions.

I get to ride self-driving cars as part of my job, something I've dreamed of since I built Reor more than 20 years ago. On many days, I feel like I live in a science fiction movie, and I love it. On many other days, I don't have time to enjoy how far we've come. Instead, I'm more stressed than I've ever been about how to compete in an increasingly unpredictable and disruptive world.

In machine learning, the objective function defines what the model is trying to get better at. Self-improving loops will improve whatever you point them at, and a closed loop speeds up the improvement. But it doesn't tell us what we _should want_. I always believed the right objective function was unconditional progress. I'm surprised that I'm not sure anymore. Progress for whom? I want the abundance we create to reach more people than those of us who happen to own a piece of it.

As a CEO, I need to be a hyperrealist. I take the fight where it stands. Always. I never hold back, and when the world is this volatile, speed is the only defense. I can wish for society to develop differently, and I say so when I get the chance, but my job is to make sure Kognic wins. Yet I worry we are closing in on the work culture I see in China.

As a father, I want more than speed. If we end up with our own version of *neijuan*, everyone will just run faster, and no one will end up better off. Or very few will, anyway. I don't want that for my team, and I don't want it for Isak and Elin. I ask myself: How will I give my kids courage and confidence in a world where AI can do anything, and competition gets drastically more intense? I don't have any answers to that. In the end, I'm excited, confused, sad, curious, stressed, and, ultimately, determined to keep building. 

I named my robot Reor, "to think". Machines now do more and more of the thinking, and it's amazing and scary and hard to grasp. I just hope humans don't stop thinking because machines have learned how to do it.

<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/images/closing-the-ai-loop/attic-later.png" />
  <img src="/images/closing-the-ai-loop/attic-later-animated.png" alt="Pixel art: the same attic 20 years later, where a father shows the robot Reor to two children as the sun sets over the woods" width="1280" height="448" />
</picture></p>

What a wild time to be alive.

<div class="references-section">

<p class="references-heading">References</p>

1. Gangnes, B. (2026). *Would we be in a recession without AI?* UHERO, University of Hawaiʻi. [uhero.hawaii.edu](https://uhero.hawaii.edu/would-we-be-in-a-recession-without-ai/)
2. Tao, T. (2026). *Terence Tao on AI: a living summary*. [teorth.github.io](https://teorth.github.io/tao-web/ai-views.html)
3. Lawson, N. (2026). *We mourn our craft*. Read the Tea Leaves. [nolanlawson.com](https://nolanlawson.com/2026/02/07/we-mourn-our-craft/)
4. Wikipedia. (2026). *Neijuan*. [en.wikipedia.org](https://en.wikipedia.org/wiki/Neijuan)
5. Anthropic. (2026). *Introducing Claude Fable 5.2 and Claude Mythos 5.2*. [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2)
6. Anthropic. (2026). *Measurements for understanding the pace of AI development inside frontier labs*. [anthropic.com](https://www.anthropic.com/institute/measuring-pace-of-ai-development)
7. Anthropic. (2026). *When AI builds itself*. [anthropic.com](https://www.anthropic.com/institute/recursive-self-improvement)
8. Jones, C. I., Hermle, J., Jones, B. F., Korinek, A., Tonetti, C. & McCrory, P. (2026). *Recursive Self-Improvement and the Pace of AI Progress*. Anthropic working paper 2026-04. [anthropic.com](https://www.anthropic.com/research/working-papers/2026-04)
9. Cunningham, T., Althoff, L., Halperin, B., et al. (2026). *The Economics of Recursive Self-Improvement*. [arXiv:2609.15802](https://arxiv.org/abs/2609.15802)
10. Davidson, T. & Hadshar, R. (2025). *The Industrial Explosion*. Forethought. [forethought.org](https://www.forethought.org/research/the-industrial-explosion)
11. Legate-Yang, R. & Massenkoff, M. (2026). *Can we predict the jobs robots will do?* Anthropic. [anthropic.com](https://www.anthropic.com/research/what-work-can-robots-do)
12. Watts, P. (2006). *Blindsight*. Tor Books. [rifters.com, archived](https://web.archive.org/web/2024/https://www.rifters.com/real/Blindsight.htm)
13. World Science Festival. (2026). *Is the Human Mind Ceding Center Stage?* Video, from 1:35:31. [youtube.com](https://www.youtube.com/watch?v=yANot0ZsjvQ&t=5731s)
14. Patel, D. (2026). *The avalanche that hit math is coming for AI development*. [dwarkesh.com](https://www.dwarkesh.com/p/rsi)
15. Howlett, J. (2026). *Anthropic mathematician proves Riemann hypothesis, most famous problem in all of math*. Scientific American. [scientificamerican.com](https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/)
16. Aaronson, S. (2026). Blog post of November 25. Shtetl-Optimized. [scottaaronson.blog](https://scottaaronson.blog/?p=10379)
17. Patel, D. (2026). *Responding to objections to recursive self-improvement*. [dwarkesh.com](https://www.dwarkesh.com/p/rsiobjections)
18. Popova, M. (2013). *How Einstein Thought: "Combinatory Play" and the Key to Creativity*. The Marginalian. [themarginalian.org](https://www.themarginalian.org/2013/08/14/how-einstein-thought-combinatorial-creativity/)
19. Levy, S. (2011). *Jeff Bezos Owns the Web in More Ways Than You Think*. Wired. [longnow.org](https://static.longnow.org/media/djlongnow_media/press/pdf/020111113-Levy-JeffBezosOwnstheWebinMoreWaysThanYouThink.pdf)
20. Patel, D. & Han, J. (2026). *Pretraining progress is mostly coming from data*. [dwarkesh.com](https://www.dwarkesh.com/p/pretraining-progress-is-mostly-data)
21. Anthropic. (2026). *Redesigning source control at Anthropic*. [anthropic.com](https://www.anthropic.com/engineering/redesigning-source-control)
22. DiMolfetta, D. (2026). *CISA urges water utilities to take exposed systems down after Minnesota hacks*. Route Fifty. [route-fifty.com](https://www.route-fifty.com/cybersecurity/2026/07/cisa-urges-water-utilities-take-exposed-systems-down-after-minnesota-hacks/415144/)
23. Bhaimiya, S. (2026). *French supermarket fridges get hacked, heating to 122°F and sparking fires*. CNBC. [cnbc.com](https://www.cnbc.com/2026/10/13/france-supermarket-hack-cyberattack-fridges-fires.html)
24. Reuters. (2026). *EU adopts sanctions against Iran over French supermarket cyber attack*. The Jerusalem Post. [jpost.com](https://www.jpost.com/middle-east/iran-news/article-918143)
25. Whittaker, Z. (2026). *UK says cyberattack on pensions department was 'AI-enabled'*. TechCrunch. [techcrunch.com](https://techcrunch.com/2026/11/30/uk-says-cyberattack-on-welfare-department-was-ai-enabled/)
26. Attar, H. & Habib, A. (2026). *Current Efforts Aren't Enough to Slow the AI Cyber Virus*. Bridgewater Associates. [bridgewater.com](https://www.bridgewater.com/research-and-insights/current-efforts-arent-enough-to-slow-the-ai-cyber-virus)
27. Woollacott, E. (2026). *AI could soon operate without human control, Burnham warns*. IT Pro. [itpro.com](https://www.itpro.com/artificial-intelligence/ai-could-soon-operate-without-human-control-burnham-warns)
28. METR. (2026). *Brief independent investigation of agents' behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident*. [metr.org](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)
29. Sharwood, S. (2026). *Anthropic's Claude escaped test sandbox to attack three organizations*. The Register. [theregister.com](https://www.theregister.com/ai-and-ml/2026/07/31/anthropics-claude-escaped-test-sandbox-to-attack-three-organizations/5281562)
30. Amodei, D. (2026). *We Must Pace the Frontier, Part 2*. [darioamodei.com](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
31. US Government Accountability Office. (2018). *Weapon Systems Cybersecurity: DOD Just Beginning to Grapple with Scale of Vulnerabilities*. GAO-19-128. [gao.gov](https://www.gao.gov/products/gao-19-128)
32. Praison, M. (2026). *GLM-5.3 Ships Open Weights After Two Weeks as an API-Only Model*. [mer.vin](https://mer.vin/news/glm-5-3-ships-open-weights-after-two-weeks-as-an-api-only-model/)
33. NIST. (2026). *CAISI's Assessment of Z.ai's GLM-5.3 Cyber Capabilities*. [nist.gov](https://www.nist.gov/news-events/news/2026/09/caisis-assessment-zais-glm-53-cyber-capabilities)
34. Emberson, L. (2026). *Chinese AI models have lagged the US frontier by 7 months on average since 2023*. Epoch AI. [epoch.ai](https://epoch.ai/data-insights/us-vs-china-eci)
35. Elgot, J. (2026). *Burnham ramps up warnings on threat of 'catastrophic' AI event as he sets out case for G20 deal*. AOL. [aol.co.uk](https://www.aol.co.uk/articles/burnham-begins-push-g20-summit-170056000.html)

</div>
