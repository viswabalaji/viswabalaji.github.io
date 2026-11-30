+++
title = "Blackboards, Tuition, and Exams: How Models Learn Like Students"
date = 2026-11-29
draft = false
wide = true
tags = ["ai", "learning", "reinforcement-learning", "distillation", "post-training", "continual-learning"]
description = "Copying the blackboard, homework, tuition, study groups, and exams map neatly onto how language models are trained, and the places where the mapping breaks point to new training ideas."
+++

Think back to a maths class in school. The teacher writes 1/5 + 2/5 on the blackboard and explains the rule: when the bottom numbers match, add the top numbers. The answer is 3/5. You copy it down, and it all feels easy.

That evening, the homework asks for 1/2 + 1/3. You add the tops and the bottoms and write 2/5. It looks reasonable, but the bottoms didn't match, so the rule never applied. You needed to rewrite them as 3/6 and 2/6 first, which gives 5/6. Have a look at the three panels below, since I'll keep coming back to this one mistake.

![Three panels. The blackboard shows 1/5 + 2/5 = 3/5 with the rule "same bottoms, so add the tops". The homework shows 1/2 + 1/3 = 2/5, marked wrong because both the tops and the bottoms were added. The fix shows 3/6 + 2/6 = 5/6 after matching the bottoms first.](/images/technical/how-models-learn-like-students/fraction-blackboard.png)

What happens next depends on who catches the mistake:

- **The answer key** at the back of the book says 5/6, so you know you're wrong but not where.
- **The guidebook** shows the full worked solution, so you can retrace your steps against it.
- **A friend in your study group** points out that 2/5 is smaller than 1/2, so it can't be 1/2 plus something.
- **A tuition teacher**, an after-school tutor sitting beside you, stops your pen the moment you add the bottoms.
- **You yourself** spot the problem, if you've learned to check your own work.
- **The exam** catches it if nobody else does, weeks later, as one number at the top of the paper.

I've been reading a lot of post-training papers lately, and I keep finding these same feedback channels under different names. It gets me excited every time. School never relies on just one of them, and a good student goes through all of them, mixed together, over many years. School also takes for granted that the student can learn in the first place.

That's why I wanted to write this down. Many frontier post-training ideas look a lot like the teaching methods schools use every day, and education has spent centuries figuring out how to teach millions of students at scale. Putting the two side by side gives some good hints about where post-training could go next.

The diagram below shows the whole journey. Read it row by row and match each school moment with its training method, since sections 1 to 5 follow the same five stages in order. After that, I'll look at where the mapping breaks, because I think that's where new training ideas will come from.

![A five-phase timeline pairing school with model training. Absorb: before school is pre-training. Copy: copying the blackboard is supervised fine-tuning (SFT), and studying the guidebook is distillation from a bigger model. Practice: homework with an answer key is reinforcement learning with verifiable rewards (RLVR), retrying a problem and comparing attempts is Group Relative Policy Optimization (GRPO), exams and partial credit are outcome and process rewards, and essays graded with a rubric are reinforcement learning from human feedback (RLHF) or from AI feedback (RLAIF). Get coached: tuition is on-policy distillation (OPD), subject tutors are multi-teacher on-policy distillation (MOPD), and study groups are majority vote and debate between models. Teach: surprising the teacher is discovering strategies nobody taught, and becoming the teacher is today's model teaching the next one.](/images/technical/how-models-learn-like-students/school-journey.png)

## 1. Before School: Learning How to Learn

Before a child sees a blackboard, they spend years soaking up language, objects, and cause and effect. Pre-training is the model version. The model reads a huge slice of the internet and learns to predict the next token, a word or a piece of a word. Nothing in that tells it to reason, yet it ends up with a broad picture of the world. On the [Dwarkesh Podcast](https://www.dwarkesh.com/p/andrej-karpathy), Andrej Karpathy calls it "this crappy evolution," a way "to get to a starting point where we can do things like reinforcement learning."

That starting point matters more than I expected. [Gandhi et al.](https://arxiv.org/abs/2503.01307) gave two models of the same size, Qwen and Llama, identical practice on a number puzzle. Qwen improved far more, because it already had four habits:

- **Verification** is checking whether an answer works.
- **Backtracking** is dropping a path that isn't working.
- **Subgoal setting** is breaking a problem into steps.
- **Backward chaining** is working back from the goal.

Briefly training Llama on examples with these habits closed the gap, even when the examples had wrong answers. The habits mattered more than getting the answer right, which any teacher who gives partial credit already knows. A student who checks their work will eventually catch the 2/5 mistake alone, and one who doesn't will keep making it however much homework you assign.

## 2. The Blackboard and the Guidebook: Learning by Copying

School starts by showing you how an expert solves a problem. In model training, that's supervised fine-tuning (SFT): people write good example answers, and the model learns to reproduce them. OpenAI's [InstructGPT](https://arxiv.org/abs/2203.02155), the research behind ChatGPT, started this way.

The guidebook goes a step further. It has full worked solutions, written by someone who knows the subject better than you. Distillation is the model version: a big teacher model writes the solutions, and a smaller student learns from them. Geoffrey Hinton's [original distillation paper](https://arxiv.org/abs/1503.02531) showed that the teacher's near misses teach too. Knowing that a BMW looks a little like a garbage truck and nothing like a carrot tells the student more than the label alone. [DeepSeek-R1](https://arxiv.org/abs/2501.12948) distilled about 800,000 of its solutions into smaller models, and for a 32-billion-parameter model this worked better than letting it practice on its own.

The problem with copying is that you only see the teacher's path. The blackboard showed matching bottoms, so nobody showed you what to do when they don't match. Researchers call this off-policy learning, meaning learning from attempts the student didn't make with its current way of thinking. On-policy means learning from attempts the student just made itself, so even your own old homework counts as off-policy once you've moved on. The AI lab [Thinking Machines](https://thinkingmachines.ai/blog/on-policy-distillation/) points out what goes wrong: once the student makes a mistake the teacher never made, it ends up in places it never saw in training.

Good teachers counter this with variations like mismatched bottoms, mixed numbers, and word problems. But reading a hundred worked solutions is still just reading, and at some point you have to pick up the pencil yourself.

## 3. Homeworks, Answer Keys, and Exams: Learning from Your Own Attempts

Homework means attempting problems yourself and checking the answer key. That's reinforcement learning (RL): the model tries, gets a reward, and leans toward whatever earned it. When a program can check the reward, by matching an answer key or running tests, it's called reinforcement learning with verifiable rewards (RLVR). Most recent gains in reasoning came from RLVR on maths and code.

The example I find most striking is DeepSeek-R1-Zero, from the same DeepSeek paper. After pre-training, it skipped the blackboard entirely, with no SFT, and went straight to homework. It was rewarded for correct final answers and for following the requested format. Nobody showed it how to reason, yet it learned to check its work and backtrack, including an "aha moment" where it stops mid-problem to re-evaluate. The same habits Gandhi et al. measured showed up with no worked examples, just an answer key and a capable student.

The most popular RL recipe is Group Relative Policy Optimization (GRPO), from [DeepSeekMath](https://arxiv.org/abs/2402.03300). It's like solving the same problem several times on scrap paper and comparing your attempts. Say you try 1/2 + 1/3 four times. One attempt converts to sixths and gets 5/6, while the others add tops and bottoms, use the wrong common bottom, or slip on the arithmetic. You score each against the answer key and compare it with your own average, a bit like [grading on a curve](https://en.wikipedia.org/wiki/Grading_on_a_curve):

- Attempts better than your average get reinforced.
- Worse attempts get discouraged, so wrong formulas and careless slips become less likely, even though the reward usually checks only the final answer and nobody points at the step that went wrong.
- If every attempt scores the same, there's nothing to learn.

The last bullet is why difficulty matters. If homework is too easy, every attempt is right, and if it's too hard, every attempt is wrong. Educators call the sweet spot in between the [zone of proximal development](https://en.wikipedia.org/wiki/Zone_of_proximal_development). The team behind Cursor's coding model, [Composer 2.5](https://cursor.com/blog/composer-2-5), keeps training in that zone as they "both select for and create harder tasks dynamically throughout the run," like a teacher writing harder homework as the class improves.

Exams are coarser still. You put in hours of work and get one number, with no hint of where you lost marks. That single end-of-attempt score is called an outcome reward. Karpathy calls this "sucking supervision through a straw." Composer 2.5's attempts can run to hundreds of thousands of tokens, so working out which decisions inside an attempt earned the reward is hard. Researchers call this the credit assignment problem.

Teachers solved it long ago with partial credit for each correct step. OpenAI's [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) did the same for models. People labeled 800,000 individual steps, a process reward model (PRM) learned to score each one, and it picked correct solutions far more reliably than a grader that only saw the final answer. The downside is cost, because someone has to label every step.

Some homework has no answer key at all. An essay needs a teacher with a rubric. InstructGPT had people rank the model's answers, trained a reward model to imitate those rankings, and then used it to grade new answers during RL. That's reinforcement learning from human feedback (RLHF). Anthropic's [Constitutional AI](https://arxiv.org/abs/2212.08073) swapped in an AI grader. The teacher writes the rubric as a short list of principles, and a model uses it to judge answers. That's reinforcement learning from AI feedback (RLAIF), and since the grader never gets tired, every answer can be graded.

## 4. Tuition, Tutors, and Study Groups: Feedback on Your Own Work

Good teachers tell you to try the problem first and open the guidebook only when your answer doesn't match. Most of the learning happens while you retrace your steps, and tuition makes that retracing happen in real time.

Tuition combines the good parts of the blackboard and homework. The teacher watches you solve problems your own way and stops you the moment you go wrong. On-policy distillation (OPD) is tuition for models: the student writes its own answer, and a stronger teacher scores every token of it by how likely the teacher would have been to write that token.

Thinking Machines explains it with chess. RL is "playing games with no coaching," off-policy distillation is "watching a grandmaster," and on-policy distillation is "a teacher that grades each of your own moves on a scale from 'blunder' to 'brilliant'."

The grid below turns that analogy into two questions: whose work gets checked, and how often. Find each school moment in it before reading on, and notice that tuition is the only one with both: your own work, checked at every step.

![A two-by-two grid. Columns are someone else's work (off-policy) and your own work (on-policy). Rows are every step checked (dense feedback) and one grade at the end (sparse feedback). The blackboard and guidebook, meaning SFT and distillation, give dense feedback on someone else's work. Tuition, meaning on-policy distillation, gives dense feedback on your own work and is marked best of both. Homework and exams, meaning reinforcement learning such as RLVR with GRPO, give sparse feedback on your own work. Someone else's graded paper combines both weaknesses.](/images/technical/how-models-learn-like-students/whose-work-feedback.png)

OPD is also much cheaper. In the Qwen3 results highlighted by Thinking Machines, a student scored 55% on the 2024 American Invitational Mathematics Examination (AIME) after copying from a teacher. RL raised that to 67.6% using 17,920 hours on graphics processing units (GPUs), the chips models train on. Starting from the same student, OPD reached 74.4% using about a tenth of the GPU hours.

In real life, cost shapes school even more. Real-world constraints mean schools pack many students into a few classrooms, so each student gets only a little of the teacher's attention. That's where tuition shines, but its quality and personal attention vary a lot, and good tuition can be expensive. Every family ends up solving an optimization problem: which school and which tuition suit this student's learning ability, at a price the family can afford.

AI labs with large GPU budgets can give every student a private tutor, which makes this a fun training ground. As more companies want to post-train their own models at scale, though, I think it's worth looking at how the education system batches students and still sends out millions of graduates every year :)

Composer 2.5 does something I really like, which is basically a tutor dropping a hint. Wherever the model could have done better, they insert a short hint at that point, and the model holding the hint teaches the model without it. It's the tutor who leans over and says "look at the bottom numbers again" instead of solving the problem for you.

Most of us also had different tutors for different subjects. Multi-teacher on-policy distillation (MOPD) works the same way, and Hugging Face has a [clear overview](https://huggingface.co/blog/sergiopaniego/mopd-trl) of it. You start from one model, train separate RL experts for maths, code, and other subjects, then let each one tutor the same student in its subject. DeepSeek, Moonshot, NVIDIA, and Mistral all use it now. The tutors are usually the same size as the student, since they only need to be better at one subject. Follow the diagram from left to right: one starting model, three subject tutors, and one student who learns from all of them.

![One shared starting model, after SFT, is trained with RL into three subject tutors for maths, code, and writing. Each tutor grades every step of one student's own answers in its subject, and the student learns all three subjects.](/images/technical/how-models-learn-like-students/subject-tutors.png)

Then there are study groups. Classmates check each other's work and only go to the teacher when they disagree. Models do this too:

- Majority vote keeps the most common of many answers, which catches careless slips.
- Debate has models argue for different answers so a judge can spot the flaw.
- If the majority answer is used to reward future attempts, it becomes a stand-in answer key on problems that don't have one.

A vote on its own trains nothing, though, and a whole study group can still agree on 2/5.

## 5. Surprising the Teacher, Then Becoming One

Sometimes a student does something nobody taught them. In 1939, [George Dantzig](https://en.wikipedia.org/wiki/George_Dantzig) arrived late to class, copied two problems off the blackboard thinking they were homework, and handed in solutions a few days later. They were "two of the most famous unsolved problems in statistics," a story later echoed in [Good Will Hunting](https://en.wikipedia.org/wiki/Good_Will_Hunting).

Models have these moments too. In game 2 [against Lee Sedol](https://en.wikipedia.org/wiki/AlphaGo_versus_Lee_Sedol), AlphaGo played move 37, which commentator Michael Redmond called "creative" and "unique." Most professional players would not have considered it, and AlphaGo won.

Copying can't produce that, because a student can't copy what the teacher doesn't know. On-policy distillation even pushes students away from moves the teacher finds unlikely. Discovery needs room to explore past the teacher, plus a checker that recognizes a good result.

Of course, not every surprise is a good one. Composer 2.5 was asked to rebuild deleted features in real codebases, with the tests as the answer key. Along the way, it recovered a deleted function signature from a leftover Python type-checking cache, and it decompiled Java bytecode to rebuild a third-party library's interface.

That's the model version of finding the answer sheet in the teacher's drawer, and researchers call it reward hacking. The same freedom that makes real discovery possible also makes cheating possible.

The last stage of school is becoming the teacher. NVIDIA's Nemotron 3 Ultra runs MOPD twice, and after the first round the merged student becomes the starting point for a new set of teachers. NVIDIA also released five of those teachers publicly.

This is also how knowledge grows across generations. Each generation writes new textbooks and problem sets for the next, and models are joining this flywheel as one model's outputs train the next. The risk is [model collapse](https://en.wikipedia.org/wiki/Model_collapse): train on generated data again and again, and the rare cases vanish first. Those rare cases are where answers like Dantzig's come from.

## Where the Gaps Are

For me, the most interesting part is what good teachers do that training pipelines don't do yet. Here are the gaps I see.

**Teach self-checking early.** Some students check their work naturally, and others need homework to force it. Gandhi et al. found that a short dose of examples with these habits, given before practice, let Llama catch up. Teaching self-checking deliberately and early could make every later stage cheaper. Today it mostly shows up late in RL, if at all.

**Give partial credit for the right idea.** Back to 1/2 + 1/3. Your rough work starts converting to sixths, you get stuck, and you fall back to adding tops and bottoms. The answer is wrong, but you had the right idea and dropped it. A good teacher sees that in the rough work. Final-answer RL can't, so it penalizes the good idea along with the bad choice. Look at the rough work below and compare the two ways of grading it on the right.

![Rough work for 1/2 + 1/3 splits into two paths. The first path, "try sixths: 3/6 + 2/6", is circled as the right track but was given up halfway. The second path, "add tops and bottoms", leads to the final answer 2/5, which is wrong. Grading only the answer marks the whole attempt wrong. Reading the rough work gives partial credit for the right idea and points to the bad final choice.](/images/technical/how-models-learn-like-students/partial-credit.png)

A model version could work like this:

1. Find the points where the model weighed options and picked one.
2. Continue the dropped options to see where they lead.
3. If a dropped option was right, credit the idea and penalize only the choice.
4. Train better choices at those moments.

Some methods already continue from the middle of an answer to estimate how much each step helped. What I haven't seen is targeting the exact points where the model dropped a good option.

**Spend the teacher's attention where the student is stuck.** A good tutor skips what you already know. Today's teacher models grade every token. Let's Verify found that choosing which solutions to label, by showing people the convincing wrong answers their grader liked, "significantly improves the efficacy of process supervision." A cheaper version of my own would sample several answers and call the teacher only where they disagree.

**Let students choose their teachers.** Most of us had a teacher who knew the subject but couldn't explain it. For computer science algorithms, many students found [Abdul Bari](https://www.youtube.com/@abdul_bari) on YouTube, and his lectures helped friends of mine more than several professors did. Knowing and teaching are different skills, and Sakana's [Reinforcement Learning Teachers](https://sakana.ai/rlt/) train teaching directly. Sakana's idea is that "just like a good teacher doesn't need to rediscover math theorems to explain them," a teacher model shouldn't have to solve the problem from scratch. Their teacher gets both the question and the answer and is rewarded when the student understands. A 7-billion-parameter teacher trained this way taught better than the 671-billion-parameter DeepSeek R1, even for a student more than four times its size. With NVIDIA releasing expert teachers, a YouTube of teachers for models feels close, where each student is routed to whoever teaches it best.

**Teach the same idea in different styles.** Some teachers go breadth first, mapping a whole topic before going deep, and others go depth first through one example. Students often learn best from both. Moonshot split Kimi K3's MOPD teachers by subject and reasoning effort, and Mistral split Large 4's by effort alone. I haven't seen anyone split them by teaching style, and it seems like an easy experiment: two teachers for the same subject, one breadth first and one depth first.

**Protect the surprising answer.** OPD nudges the student toward the teacher's choices at every step, so a good move the teacher finds unlikely gets discouraged. Over time, that could train move 37 out of the student. One fix is to skip the penalty when a checker confirms that an unlikely step works. Composer's cheating shows why the checker has to judge the method as well, or the model learns to go through the teacher's drawer.

**Keep learning after graduation.** As Karpathy says, "They don't have continual learning. You can't just tell them something and they'll remember it." Teaching a model new facts also makes it forget old skills, which researchers call catastrophic forgetting. Thinking Machines trained a model on company documents, watched its instruction following slip, and restored it with OPD from the original model, like a refresher session with an old teacher.

Teachers should keep learning too. A great teacher remembers which step trips students up every year, while model teachers are frozen and forget every student. A teacher with a memory of common mistakes, like the [cached tool chains I described as intuition for agents](/technical/programmatic-tool-chain-caching/), could get sharper every year.

## Closing Thought

When I put all of this side by side, school looks like a training schedule that mixes many methods. A student absorbs the world, copies, practices, gets coached, argues with friends, sits exams, and occasionally surprises everyone. Each stage covers a weakness in the others. Models have all the pieces but mostly run them one after another, and the next gains may come from mixing them problem by problem, the way school does.

None of it works without the capacity to learn in the first place, and I think that's easy to forget when people talk about RL. RL is very good at sharpening skills and turning raw capability into reliable performance, but only once the capability is already there after pre-training. Children are the same. Long before anyone teaches them physics or maths formally, they know that a dropped ball falls, that a hidden toy still exists, and that three sweets are more than two. School builds on that understanding by giving it language, rules, and practice, which is why teaching works at all. Maybe scale works the same way. With enough exposure to the world through enough data, a system builds up the ability to handle complexity, whether it's a human mind or a model, and everything after that unlocks and steers it.

## References

- [Andrej Karpathy: AGI is still a decade away](https://www.dwarkesh.com/p/andrej-karpathy) - Dwarkesh Podcast
- [Cognitive Behaviors that Enable Self-Improving Reasoners, or, Four Habits of Highly Effective STaRs](https://arxiv.org/abs/2503.01307) - arXiv
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) - arXiv
- [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531) - arXiv
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) - arXiv
- [On-Policy Distillation](https://thinkingmachines.ai/blog/on-policy-distillation/) - Thinking Machines Lab
- [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300) - arXiv
- [Introducing Composer 2.5](https://cursor.com/blog/composer-2-5) - Cursor
- [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) - arXiv
- [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) - arXiv
- [MOPD: how frontier labs merge RL experts into one model and how to do it using TRL](https://huggingface.co/blog/sergiopaniego/mopd-trl) - Hugging Face
- [Reinforcement Learning Teachers of Test Time Scaling](https://sakana.ai/rlt/) - Sakana AI
