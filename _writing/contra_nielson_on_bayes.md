---
layout: writing
title: "Contra Nielson on Bayesianism"
description: Cox's theorem does not give us the logic of science
date: "2026-11-28"
status: published
image: /assets/writing_images/flamingo-sun.jpg
---

<img src="/assets/writing_images/flamingo-sun.jpg" alt="A giant flaming flamingo flies across a sunset sky while someone reads on a hillside by the sea">

I listen to every episode of Bruce Nielson's podcast, [_The Theory of Anything_](https://podcasts.apple.com/us/podcast/the-theory-of-anything/id1503194218). Most episodes I listen to twice. It's required nerd-bait for someone who wants to get lost in the weeds of the philosophy of knowledge, and doubly required for those who are interested in the ideas of Karl Popper.

Most of the time I find myself in rough agreement with Bruce. But he has finally touched a topic where we have significant differences, which is much more fun. That topic is the eternally-annoying-yet-fascinating subject of Bayesianism and, more broadly, how probability relates to epistemology.

Bruce has been diving into the literature on Bayesianism, in particular on early work by Jaynes, Cox, and Halpern, and how probability fits into science. The basic Bayesian worldview is that we assign probabilities to theories, and these probabilities move up or down over time according to the evidence. We are looking for theories with high probability, and our confidence that a theory is true (or, at least, better than its competitors) rises with its probability.

(For any statisticians who are confused: Bayesianism in this sense is distinct from the sense in which it is used in formal statistics. Here we are not doing inference on parameters in well-defined probabilistic models, we are putting probabilities directly on English-language propositions. For this reason, it is often called [Bayesian epistemology](https://plato.stanford.edu/entries/epistemology-bayesian/). I will say more about the distinction between Bayesian epistemology and Bayesian statistics at the end.)

This is a very common—perhaps even intuitive—view of how reason and rationality ought to work. Many people I respect hold it, from Steven Pinker, Sean Carroll and Scott Alexander to Sam Harris and Julia Galef. But despite this avalanche of support, I happen to think Bayesianism is wrong. It is wrong, as I like to say, both descriptively and normatively: It is not how humans do in fact navigate the landscape of belief, nor should it be.

Most "critical rationalists"—those who think that Karl Popper knew up from down when it comes to epistemology—also disavow the Bayesian picture. Popper himself came out swinging against it, and I'll revisit some of his arguments below. Bruce, intriguingly, is a gadfly on this front. He both adopts Popper's epistemology and thinks that Bayesianism is correct. In particular, he thinks that Bayesianism fits _within_ Popper's epistemology—a tool that helps us with the falsificationist project.

He summarizes his perspective in a [recent episode of his podcast](https://podcasts.apple.com/us/podcast/episode-153-deutsch-vs-coxs-theorem/id1503194218?i=1000802467337), which I'll be quoting from extensively.

> My view is that Bayesianism makes up a tiny slice of critical rationalism. Specifically, it is the logic of what happens when you try to look at the relative strengths of theories based on how well-criticized each theory is. … The relationship between probability theory and critical rationalism is identical to the relationship between deductive logic and critical rationalism. (Ep. 153, 38:01)

That is, once you have a fixed set of theories in front of you, Bayesianism provides the right logical engine needed to decide how likely each one is relative to its competitors:

> Bayesianism is actually a calculus of measuring relative success at surviving currently known criticisms. … Bayesianism doesn't tell you absolutely how plausible this theory is. It simply tells you how plausible it is compared to its current known competitors, given the currently available criticisms and background knowledge. (Ep. 154, 1:02:32)

He has adopted this view because of [_Cox's theorem_](https://en.wikipedia.org/wiki/Cox%27s_theorem), which the last several episodes of his podcast have been devoted to studying. We'll get into the details below, but as a first approximation Cox's theorem tells you that if you assign scalar values (i.e., real numbers like 1, 2, 0.4, 5/2, etc), called _plausibilities_, to a set of theories, and those plausibilities obey certain criteria, then they are just rescaled probabilities. Bayesians identify these plausibility assignments with belief, and interpret Cox's theorem as saying that the beliefs of a rational agent must conform to probability theory.

In Bruce's words:

> Cox's theorem says that any consistent way of weighing competing explanations against evidence under a short list of reasonable requirements is mathematically forced to behave like probability theory. (Ep. 153, 35:50)

A first objection might be that "weighing competing explanations" is not the same as putting a number on them, as Cox's theorem requires. But Bruce says nay, comparing theories always requires collapsing their pros and cons into scalar values:

> The moment you actually have to choose between theories rather than just admire their different virtues, you have no choice but to flatten these criteria into a single ranking, and the instant you do that, Cox's theorem kicks back in. (Ep. 153, 4:26)

He concludes with the somewhat fatalistic remark

> There's no way around this, guys. … If you're choosing between theories, Cox's theorem is going to hold. (Ep. 153, 27:02)

I have several objections to Bruce's arguments.

The first is that there are indeed other ways to rigorously compare theories besides assigning each a single scalar value. It is not true that we must compare theories this way and it is not true that we do. Bruce is misreading both what Cox tells you about how rationality works and how it ought to work.

In fact, several alternative ways of formalizing belief and uncertainty were documented by Vaden Masrani [when arguing with the longtermists about Cox's theorem](https://vmasrani.github.io/blog/2021/the_credence_assumption/). As usual with Vaden, his post is entertaining, raucous, and highly worth reading. He takes aim at precisely this assumption in Cox's theorem and dismantles it quite compellingly. But Vaden's furor is aimed specifically at the longtermists, so he doesn't handle all the issues that Bruce raises. Alas, here we are.

My second objection grants Bruce the assumption that we assign numbers to theories to compare them and shows, using his own example, that Cox's theorem _still_ doesn't follow.

Because he's a critical rationalist, Bruce thinks in terms of criticism instead of support. He therefore wants to assign "criticism scores" to theories and then apply Cox's theorem. But his argument is too hasty, and he concludes that Cox's theorem holds simply by virtue of the fact that we've attached numbers to things. The theorem, however, has other assumptions that these numbers must satisfy, and I'll argue that any reasonable "criticism score" does not satisfy them. So it is not true that "the instant you [assign numbers to theories], Cox's theorem kicks back in."

None of this, of course, should be read as an attack on Bruce himself, who I respect tremendously. He is my go-to source for criticisms of my own epistemology because he has developed the ability to hold his own views at arm's length and criticize them, something very few of us ever learn to do. Like everyone, he has a mix of true and false ideas, and I just happen to think his view on Bayesianism is one of the latter.

# 1. Cox's theorem

<img id='img-70' src="/assets/writing_images/cox-original-paper.png" alt="The first page of Cox's original paper">
<p class='caption' id='center' markdown='1'>Cox's original paper</p>

The setting of Cox's theorem is that we're reasoning about some set of propositions (eg: there is a cat in my basement, there is no cat in my basement, there is a rhinoceros in my basement, I have no basement this is all a simulation, the Bayesians are right about everything, etc). We assess each proposition $$A$$ by assigning it a _plausibility_ score, $$f(A)$$. Sometimes we make our background knowledge $$K$$ explicit and write $$f(A \mid K)$$.

Cox's theorem shows that $$f$$ must act (mostly) like a probability measure if the plausibility score satisfies certain assumptions. These are:

1. *Real numbers.* Plausibilities are real numbers. Larger means more plausible.
2. *Negation.* The negation of a proposition $$A$$, written $$\neg A$$, is also assigned a plausibility, and it is determined by the plausibility of $$A$$. The plausibility that there's *no* cat in my basement is entirely determined by how plausible it is that there is one.
3. *Conjunction.* There is a function $$F$$, strictly increasing in each argument, satisfying $$f(A \wedge B \mid K) = F(f(A \mid K), f(B \mid A \wedge K))$$. (The notation $$A \wedge B$$ means $$A$$ _and_ $$B$$.) How plausible it is that there's a cat _and_ a rhinoceros in my basement depends on how plausible the cat is, and how plausible the rhino is once you assume there's a cat.
4. *Consistency.* Logically equivalent propositions get equal plausibility.
5. *Regularity.* Conjunction and negation are continuous functions and the set of plausibility values must be dense in the real numbers. (You can ignore that last part, it doesn't matter. For those who really want to nerd out, this was the focus of [Halpern's counterexample to naive versions of Cox's theorem](https://www.cs.cmu.edu/afs/cs/project/jair/pub/volume11/halpern99b.pdf).)

Once those five assumptions are met, we can conclude that there is a strictly increasing function $$g$$ such that $$g(f(A \mid K))$$ acts like a probability. That is, we can define $$P(A \mid K) = g(f(A \mid K))$$, and $$P$$ then satisfies

- $$P(A \mid K) = 1$$ if $$K$$ entails $$A$$ (i.e., if $$K$$ implies $$A$$),
- $$P(\neg A \mid K) = 1 - P(A \mid K)$$,
- $$P(A \wedge B \mid K) = P(A \mid K) \cdot P(B \mid A \wedge K)$$.

These are three properties of the "probability calculus," i.e., the set of arithmetic rules which govern how probabilities behave. In English, the conclusion says that any plausibilities that satisfy assumptions 1-5 behave as rescaled versions of probabilities. Bayesians argue that these assumptions are axiomatic for any rational agent, and conclude that the beliefs of such an agent satisfy (a rescaled version of) the laws of probability.

Going forward, I'm going to stop qualifying every statement about beliefs and probability with "rescaled." When I say that Bayesians think our beliefs obey (or should obey) the laws of probability, I mean that they satisfy assumptions 1-5 of Cox's theorem, and can thus be turned into probabilities after applying the function $$g$$.

(As a technical matter, Cox's theorem doesn't fully recover modern probability theory, since it only shows that $$P$$ must be finitely additive. [Kolmogorovian probability theory](https://en.wikipedia.org/wiki/Probability_axioms) assumes that all measures are _countably_ additive. Having finite additivity only would break many of our most cherished results. But this won't matter in our case as we'll only ever apply Cox's theorem to reasoning about finitely many propositions.)

A consequence of Cox's assumptions (three and four in particular) is that logical entailment can only increase plausibility. That is: If $$A$$ implies $$B$$ (the cat is in the basement implies that the cat is in my house), then $$f(A) \leq f(B)$$ (of course, this holds for probability as well).

## 1.1 Decisions vs belief

Cox's theorem is about _beliefs_, not about decision-making. Formal models of decision-making (eg [expected utility theory](https://plato.stanford.edu/entries/rationality-normative-utility/)) require a utility for each option, in addition to the probability of that option.

This is intuitive: Just knowing that something is more likely doesn't make it the best option. You might go all-in during a poker game with poor odds simply because the possible payoff is large. Likewise, if there's only a 5% probability of having cancer, it might be worth it to spend money on a follow-up appointment because the stakes of getting it wrong are very high.

In his episodes on Cox and Bayesianism, Bruce often uses the language of decision-making (see several of the quotes above, e.g., when "you're _choosing_ between theories."). I _think_ he's doing this in an informal way and actually means something like "the decision of what probability to put on theories," or sometimes "pick the option with the highest probability," in which case only having probabilities suffices.

That's at least what I'm going to take him to mean. If he means decision-making in a formal sense, then I disagree with him doubly and this post would get twice as long.

## 1.2 An historical aside on Cox and Bayesianism

Some Bayesians, especially those influenced by E.T. Jaynes, claim that Cox's theorem provides the foundation for their epistemology. This is vastly overstating the case. Cox's theorem is a statement about how your beliefs must jointly behave over a set of theories under consideration, if you adopt the premise that your beliefs obey assumptions 1-5. It says nothing about how to generate new theories, when to act on a theory, what theories to consider in the first place, or even how to update your beliefs in light of new evidence. (You can back out Bayes' theorem from Cox's conclusion, but nothing in his assumptions says that your new beliefs have to conform to it). It is, at best, a very limited part of epistemology.

<img id='img-40' src="/assets/writing_images/jaynes.webp" alt="E.T. Jaynes">
<p class='caption' markdown='1'>For instance, many of the Bay Area rationalists seem to use Jaynes to justify their Bayesian epistemology. My mind is torn about how much this was Jaynes' fault. He's quite careful in his statements about where Bayesianism applies and where it doesn't, so it's a bit of a mystery how his ideas gave rise to so much dogmatism and the idea that you absolutely [must use probability or you're doomed to irrationality](https://www.lesswrong.com/posts/bkSkRwo9SRYxJMiSY/beautiful-probability).</p>

(More sophisticated attempts to justify Bayesianism rely on other arguments, such as [Dutch books](https://plato.stanford.edu/entries/dutch-book/) (eg Ramsey, de Finetti), [accuracy arguments](https://plato.stanford.edu/entries/epistemic-utility/) (Joyce, Pettigrew), or [representation theorems](https://plato.stanford.edu/entries/decision-theory/#SavThe) (eg Savage's). In my view, these all still fail.)

Bruce recognizes all of this. He doesn't view Bayesianism as an epistemology on its own, and only wants to use it as a tool within Popper's broader framework. I think this is precisely the right attitude. I also think Bayesianism should be viewed as a tool, but in a different, more constrained way than Bruce does. I'll elaborate on this at the end.

# 2. Do we have to compress theories to a scalar?

Bruce opens his case with the [Increments interview with David Deutsch](https://www.youtube.com/watch?v=jGht9LNHytU&t=2838s), where Deutsch is discussing how one decides on a theory of when the next bus is coming. As a dedicated Popperian, he frames the problem as one of elimination: If you have multiple theories, then you criticize them until only one is left standing.

Bruce thinks that this example is just Cox's theorem in disguise. He claims that Deutsch is really assigning weights to theories based on how well criticized they are, and these weights are acting as the plausibilities in Cox's theorem. So, under the hood, Deutsch is really acting in accordance with probability theory:

> That implicit set of weighted values you carry around when you're weighing explanations against their criticisms — that's exactly what a belief state means in Bayesian terms. (Ep. 153, 25:23)

And then a bit later,

> Any formalization you make of what Deutsch is saying, according to Cox's theorem, is going to turn out to be probability theory. (Ep. 153, 28:56)

There are several things that Bruce could mean by this. I'm not sure which one it is, so let's go over all of them.

## 2.1 Descriptive vs prescriptive, implicit vs explicit

Bayesian claims about how human reason interacts with probability typically fall into four camps:

<img id='img-90' src="/assets/writing_images/cartoon-cox-four-readings.png" alt="A two-by-two grid: descriptive vs prescriptive, and implicit vs explicit">
<p class='caption' markdown='1'>Here, "judgements" means some reasoning process that isn't necessarily probability. The Bayesian worldview says that these judgements can be converted into the language of probability. The descriptive-implicit quadrant holds that this conversion respects the rules of probability, while the prescriptive-implicit quadrant says that they _should_ respect the rules of probability.</p>

First, one can reason with probability explicitly or implicitly. The former means actually thinking in terms like "The probability that I put too much olive oil in the pan is 84.3%." The latter means that you're doing something else—perhaps you're consciously thinking in terms of criticism like Deutsch—but probability is secretly there in the background, presumably as a result of Cox's theorem. So whatever else you're doing is still satisfying assumptions 1-5.

An orthogonal distinction is whether it is _descriptively_ true that we reason with probabilities, or whether this is a _prescriptive_ mandate. That is, when humans reason, is our brain doing something like probability theory automatically, or do we have to learn to do it?

Aside from the explicit-descriptive quadrant (I can't find anyone who thinks we are simply born doing explicit probability calculations in our head), each of the other three quadrants has its proponents. Eg:

<img id='img-90' src="/assets/writing_images/cartoon-cox-four-readings-thinkers.png" alt="The same two-by-two grid, with thinkers placed in each quadrant">

Cox's theorem can be used to argue for any of these quadrants. The descriptive-implicit camp uses it to say that our brain assigns something like plausibilities to the various theories that we're considering, and then experimentally tries to show that those plausibilities obey the assumptions of Cox's theorem (eg [Chater, Tenenbaum & Yuille, 2006](https://www.cs.jhu.edu/%7Eayuille/pubs/ucla/A201_nchater_a_TICS2006.pdf)). The two prescriptive camps use it to say that probability is the only rational and coherent way to reason under uncertainty, so your beliefs better damn well conform to it, whether you're explicitly using probability or not.

I've listened to Bruce's episodes on this topic several times now, and I cannot tell in which quadrant he sits. Sometimes he's describing what people should do, eg "critical rationalists **should adopt probability theory** with that critical rationalist interpretation for many situations" (Ep. 153, 25:15), and sometimes what people are already doing implicitly: "That feeling of, should I take this seriously or not, that is effectively a number, but **just at a subconscious level**, according to Cox's theorem" (Ep. 154, 15:01).

Sometimes implicitly and descriptively:

> This is, I think, **exactly how people actually think in real life**. And I'm saying let's formalize it… Any formalization you make of what Deutsch is saying, according to Cox's theorem, is going to turn out to be probability theory. (Ep. 153, 28:40)

Sometimes he's very sure that we must use probability:

> [A]ny consistent way of weighing evidence between competing explanations is forced mathematically into the shape of the probability calculus. Not one way among many, it's the only way. (Ep. 153, 3:47)

and sometimes not so sure:

> Bayesian "epistemology" is really just falsificationism. It's falsificationism dressed up in probabilistic numbers. And there's nothing wrong with doing that. … **I take issue with, for example, the fact that they think you should always do that**. **You shouldn't always do that. Sometimes it's a good idea and sometimes it isn't.** … [W]hich way you go about falsifying things or criticizing things, there's multiple ways to go about that. … **Not all of them do have a Bayesian interpretation, but even if all of them did, it still wouldn't follow that you should necessarily put it into a probability calculator.** (Ep. 154, 1:13:08)

I cite these conflicting examples not as any strike against Bruce, who is typically an extremely clear thinker, but as evidence of how easy it is to slide back and forth between different claims when arguing about this stuff. This is what I meant when I said the subject was annoying. It's often very hard to tell what people mean, and claims change from one sentence to the next.

(Undoubtedly, this has something to do with the language of formal probability intersecting with everyday language: Probable/improbable, likelihood, evidence, hypothesis, etc, all have both formal and informal meanings, and this causes huge amounts of confusion.)

To be safe, we'll refute all four quadrants.

## 2.2 Against the descriptive quadrants

In his descriptive moods, Bruce will say things like

> Cox's theorem proves that any decision… is mathematically equivalent to assigning values via the probability calculus, whether those numbers are conscious or not. (Ep. 154, 9:10)

A theorem cannot tell you what brains are actually doing. It can only tell you what brains are doing _if_ they satisfy the assumptions of the theorem. And that is an empirical question. One that, in this case, has been settled decisively against Cox. For instance:

- [The Ellsberg paradox](https://en.wikipedia.org/wiki/Ellsberg_paradox) shows that people reliably treat risk vs ambiguity differently in a way that probability cannot represent. In fact, economists have had to develop different utility theories just to account for this (eg [maxmin expected utility](https://doi.org/10.1016/0304-4068%2889%2990018-9)). This contradicts assumption one in Cox's theorem. (See [Ellsberg, 1961](https://doi.org/10.2307/1884324) or [Camerer & Weber, 1992](https://doi.org/10.1007/BF00122575).)
- I know we're all sick of hearing about feminists and bank tellers, but just to remind you of the famous Kahneman and Tversky experiment: People reliably rate the proposition "Linda is a feminist and a bank teller" as more likely than "Linda is a bank teller." This contradicts assumption three. ([Tversky & Kahneman, 1983](https://doi.org/10.1037/0033-295X.90.4.293))
- Another one from Tversky: People give different probabilities to the same event based on how it is phrased, contradicting assumption four. For instance, if you ask how likely it is that someone died of "natural causes," most people give you a lower number than if you ask about "heart disease, cancer, or some other natural cause." But this is the same event, just elaborated. ([Tversky & Koehler, 1994](https://doi.org/10.1037/0033-295X.101.4.547), [Fischhoff, Slovic & Lichtenstein, 1978](https://doi.org/10.1037/0096-1523.4.2.330)). Even the order in which people see the same evidence changes their final judgment ([Hogarth & Einhorn, 1992](https://doi.org/10.1016/0010-0285%2892%2990002-J)), which is a well-known issue when designing surveys ([Wang et al., 2014](https://doi.org/10.1073/pnas.1407756111)).

All of these examples involve applying probability in cases with a well-behaved finite number of options (so-called ["small worlds"](https://benchugg.com/writing/commentary_is_all_that_matters/))—exactly the setting where Bruce invokes Cox's theorem. They aren't funky, infinite event edge cases that are far removed from real life. They are the opposite. If humans are reasoning via probability, it should be on display right here.

Instead, we see that humans often reason in messy, context-dependent, non-mathematical ways, and any claim that beliefs are necessarily isomorphic to the probability calculus must grapple with this.

## 2.3 Against the prescriptive quadrants

So much for the claim that human belief always conforms to probability. But what about the claim that it _should_ conform to probability? This is really the meat of the disagreement, and the rest of the blog post will rebut this assertion in several ways. This subsection points out that there are other options, while Sections 3 and 4 will argue that some of those options are better than Cox's.

But first a question to the Bayesian: What's your principle for why my beliefs, on pain of irrationality, must conform to five abstract mathematical ideals? The answer cannot be "Cox's theorem," since a theorem cannot justify itself.

And it's not as if there aren't other possibilities. Bruce has been confronted by at least one, by [Sam Kuypers](https://samuelkuypers.substack.com/). Sam notes that even if we assign numbers to theories, these numbers may not be one-dimensional, since we often evaluate theories along several dimensions. Maybe one criterion is how testable the theory is, another is how ad hoc it is, a third is how simple it is, a fourth, less flattering one is how this theory will make me look if I accept it, and so on.

Bruce's response is that, while it's all well and good to consider multiple criteria, at the end of the day you need to compress all of these considerations down to a single number:

> Remember, what we actually want is to choose between competing theories, so it won't do to accept Sam Kuypers' objection that there are multiple conflicting criteria. That just gives you a partial order. ... So you have no choice but to weigh the various criteria and flatten them into a single value. (Ep. 153, 17:40)

Ok, I said I was going to ignore the distinction between decisions and belief, but it matters here. If Bruce grants that you only need a single number once it's time to choose between theories (i.e., make a decision), _then he has already conceded that, before then, Cox's assumptions don't hold._

But even when it comes to decision-making, you still don't need to compress things to a single number. Consider the following basic model: Each theory has five numbers associated with it, reflecting the five criteria that I care about. If one theory has all five numbers greater than all the others, then I opt for that one. Otherwise I keep gathering more information. This is a coherent way to make decisions without compressing each option to a single number.

Even if we grant Bruce that we want to have a total order on our theories, this _still_ doesn't mean we need to assign each a single number. For instance, a [lexicographic order](https://en.wikipedia.org/wiki/Lexicographic_order) on $$\mathbb{R}^n$$ (i.e., tuples of real numbers $$(x_1, x_2, \dots, x_n)$$) is a total order.

You don't need to take my word for any of this. There are entire other subfields dedicated to different axiomatizations of uncertainty and belief. Vaden [goes over](https://vmasrani.github.io/blog/2021/the_credence_assumption/) a few of them ([Dempster-Shafer theory](https://en.wikipedia.org/wiki/Dempster%E2%80%93Shafer_theory) and [non-Boolean logics](https://en.wikipedia.org/wiki/Non-classical_logic)), and there are still others, eg [imprecise probabilities](https://plato.stanford.edu/entries/imprecise-probabilities/), [possibility theory](https://plato.stanford.edu/entries/formal-belief/#PosThe), and [ranking theory](https://plato.stanford.edu/entries/formal-belief/#RanThe). So if you think we must obey Cox's assumptions, first you need to tell me why all these other systems are wrong and irrational.

Finally, if you're going to tell me that I must assign numbers to theories, and moreover that these numbers must conform to probability theory, then you owe me an explanation as to why people who have explicitly tried to reason this way have adopted extreme conclusions. Eg:

- Sam Bankman-Fried [was a committed Bayesian](https://marginalrevolution.com/marginalrevolution/2024/03/be-careful-what-you-announce-about-your-expected-value-maximization.html) who committed billions of dollars in fraud because it looked good "in expectation",
- The [strong longtermist position](https://static1.squarespace.com/static/5506078de4b02d88372eee4e/t/5f1704905c33720e61cd3214/1595344019788/The_Case_for_Strong_Longtermism.pdf) uses Bayesianism to advocate spending money on preventing "AI controlled robots and armies" instead of funding malaria interventions (more details [here](https://vmasrani.github.io/blog/2020/against_longtermism/)),
- And a Bayesian [advocates shutting down all AI research](https://time.com/6266923/ai-eliezer-yudkowsky-open-letter-not-enough/).

Insofar as you disagree with any of them, you must account for how their explicit use of Bayesianism went wrong.

# 3. Just assigning numbers doesn't get you probability theory

Let's suppose you disagree with everything above, and you think that when reasoning about theories we must put numbers on them. Once we do that, are we forced into the logic of Cox's theorem? Certainly not.

## 3.1 Small worlds and good explanations

Back to the Increments episode that Bruce uses to make his case. There, Deutsch comments on how you might have various explanations for a phenomenon, and weaker and stronger criticisms of each. Eventually you make a decision. Deutsch leaves it at that, but Bruce is not satisfied. He wants to formalize this process.

He works up to it by first explaining that we're going to be very careful about where we apply Bayesianism:

> Here's what I think is a very reasonable formalization of Deutsch's account… One key feature I want to keep: we only consider good explanations to begin with. We're not considering every possible explanation. (Ep. 153, 17:03)

We've already run headfirst into two problems.

First, by restricting the set of theories that can be compared with Cox's theorem, Bruce is already conceding that Cox's assumptions don't hold everywhere. How did he decide which theories were the good explanations he wanted to compare in the first place? That process itself involved comparing theories, one to which he's not prepared to apply Cox's logic. We've already come a long way from "Cox's theorem shows that any way of choosing between theories reduces to the probability calculus" (Ep. 154, 1:05:16).

Second, Cox's assumptions require that the negation of a theory also be in the set of theories we're considering (it must also be assigned a plausibility). Bruce only wants to start with good explanations, but the negation of a good explanation is typically not a good explanation. It's not even an explanation. [Deutsch himself has used precisely this observation to criticize Bayesianism](https://www.daviddeutsch.org.uk/2014/08/simple-refutation-of-the-bayesian-philosophy-of-science/).

For example: When you shine X-rays through DNA they scatter into an [X-shaped pattern](https://en.wikipedia.org/wiki/Photo_51). Let $$A$$ = "DNA scatters X-rays into an X-shaped pattern because it is a double helix." Then $$\neg A$$ = "It's not the case that DNA scatters X-rays into an X because it is a double helix." That's not an explanation of anything.

More formally, the negation of one theory is the disjunction of the others. If we're applying Cox's theorem to theories $$A_1, A_2, \dots, A_k$$ we need to assign a plausibility to $$\neg A_1$$ which is $$A_2 \vee A_3 \vee \dots \vee A_k$$ (i.e., $$A_2$$ or $$A_3$$ or $$A_4$$ etc). Such a union of good theories is not itself a good theory.

Bruce deals with the objection in Episode 154. First he says that sometimes $$\neg A$$ is in fact an intelligible theory we want to test. For instance, $$A$$ = "The medicine worked" and $$\neg A$$ = "The medicine didn't work." This might work sometimes, but Bruce himself acknowledges that Deutsch is right for most "explanations of any real complexity" (Ep. 154, 50:31), which is precisely the set of good explanations that he wanted to restrict his theory to above.

To solve this problem, he tries to reinterpret Cox's theorem in terms of criticism instead of support.

## 3.2 Criticism scores

Bruce suggests tweaking how we view Cox's theorem by interpreting the probabilities as scores of how well each theory survives criticism relative to the others:

> [T]he way out is to challenge the idea that Bayesianism gives you … the probability a theory is absolutely correct, and instead interpret it as how well each theory survives criticism from the experimental results relative to the others. This gives you a purely relative plausibility, not an absolute plausible probability. (Ep. 154, 1:06:00)

Ok, let's run with this new interpretation. If we adopt it, we cannot only reinterpret the conclusion of Cox's theorem. We need to reinterpret the assumptions as well. So, back to negation. What does it mean to assign a number to "how well $$\neg A$$ survives criticism relative to the other theories" when $$\neg A$$ is a disjunction of a whole bunch of things?

I'm not sure, but let's follow Bruce a bit further. He gives an example where we start with "criticism scores" for each theory, and wants to show that we recover Cox's conclusion:

> To keep this as unlike probability theory as possible, let's use a scale of 0 to −1 instead of 0 to 1. 0 now means I have no good criticism of this theory. −1 means I have criticism so good that I can tentatively treat this theory as refuted for now… Say you have 3 theories on the table. So Theory A, B, and C… Maybe A is 10% criticized, so that would mean we would give it a value of −0.1. B is 50% criticized, so value −0.5. C is 90% criticized, so value −0.9. (Ep. 153, 18:19)

(I cannot help but comment on the irony that Bruce criticizes others for not formalizing Deutsch's views and then proceeds to ... also not formalize them? Instead of working with either of the two concrete examples in that episode—catching a bus and trying to remember someone's name at a party—he makes up a new example with unnamed theories where the criticism scores conveniently come for free. A true formalization would take Deutsch's example at face value, and say exactly what these criticism scores are and where they're coming from.)

And now it's game over:

> Now let's invoke Cox's theorem, which claims this is secretly just probability theory in disguise. Let's check if that's true. Let's add 1 to each value. That should change nothing relatively, and it now puts us back to a 0 to 1 scale. So A is now 0.9, B is 0.5, and C is 0.1. Those do not sum to 1, so you might think this still isn't probability theory. But now just weight them against each other. In other words, sum them and divide by 3. And you get A equals 0.6, B equals 0.33 and C equals 0.067, and that does sum to 1. At this point, we've entirely recovered the probability calculus. (Ep. 153, 19:32)

(He of course means divide by their sum, not by 3.)

Bruce has not done enough work to show that we can apply Cox's theorem. It's trivially true that by rescaling numbers you can put them on a scale of zero-to-one and have them add up to one. The theorem, as we've seen, has other substantial assumptions about how these numbers must behave.

Do criticism scores obey these assumptions? No. Cox's theorem says we need to assign such a score to $$B \vee C$$ as well. So consider:

- $$B$$ = The Earth is between 147–152 million km from the sun, and
- $$C$$ = The Earth is between 147–152 million km from the sun, except whenever I'm busy reading Sylvia Plath, in which case the sun is instantaneously replaced by a giant flaming flamingo with the same mass and luminosity as the sun for 0.119 nanoseconds.

$$C$$ is, obviously, a terrible theory. So $$B \vee C$$ is also a terrible theory! Adding an "or" to a terrible theory just makes it even more vague and terrible.

Surely then, we want $$B \vee C$$'s criticism score to be worse than $$B$$'s, i.e., closer to $$-1$$ (remember, Bruce is using negative values for criticism scores). But, by containment, it has a higher probability than $$B$$: $$P(B \vee C) \geq P(B)$$. This means it actually has a better criticism score than $$B$$! Put another way, any criticism score that deserves the name does not obey the assumptions of Cox's theorem.

(If your answer here is that $$C$$ is not a "good explanation" then you've missed the point. $$C$$ is a silly example, but the logic of the situation remains. Replace $$C$$ with any ad hoc change to $$B$$ that you'd like.)

We can frame this objection in a way that will appeal especially to Bruce, who is a big fan of what he calls [Popper's ratchet](https://podcasters.spotify.com/pod/show/four-strands/episodes/Episode-82-Poppers-Ratchet-e2h563b): the idea that you may only fix a problem with your theory by making it more testable. This removes the possibility of making ad hoc saves to your theory, something that both Popper and Bruce have railed against (with good reason!).

Probability theory, alas, runs the ratchet backwards.

## 3.3 Probability theory and Popper's ratchet

<img id='img-40' src="/assets/writing_images/uranus-voyager2.jpg" alt="Voyager 2's photo of Uranus">
<p class='caption' id='center' markdown='1'>Voyager 2's 1986 photo of Uranus. I needed a picture ok, this is a lot of text.</p>

In the 1840s, Uranus was not where Newtonian mechanics predicted it would be. Naturally, many people proposed theories to explain the anomaly. In 1846, Le Verrier proposed one which would have made the (yet unborn) Karl Popper smile:

$$A$$ = "Newton's laws hold for everything, and there's an undiscovered planet beyond Uranus, roughly there (points to spot in the sky) pulling it off course."

It was a bold theory that made a risky prediction. Then a Bayesian came along (admittedly this next part is somewhat less historically accurate) with the theory

$$A^*$$ = "Newton's laws hold for everything with the possible exception of Uranus"

Recall from Section 1 how plausibilities must behave under containment. Since $$A$$ entails $$A^*$$ (if Newton's laws hold for everything, they hold for everything with the possible exception of Uranus), this means that, in Bruce's lingo, we must assign $$A^*$$ a higher (more desirable) criticism score than $$A$$. Equivalently, the probability of $$A^*$$ is higher than the probability of $$A$$.

So Bruce faces a dilemma. If we count "your theory is ad hoc!" as a valid criticism, then we want to assign $$A^*$$ a worse score than $$A$$. This breaks the entailment rule, which means that criticism scores don't satisfy the assumptions of Cox's theorem. Otherwise, if "your theory is ad hoc!" doesn't count as criticism, then Bruce's criticism scores can't incorporate one of his most foundational epistemological tenets.

Popper made almost exactly these points about probability throughout his career. He developed the notions of logical and empirical content, which are alternative formalizations of what scientists should be maximizing when they formulate theories.

> [T]he probability of a statement (or set of statements) is always the greater the less the statement says: it is inverse to the content or the deductive power of the statement, and thus to its explanatory power. Accordingly every interesting and powerful statement must have a low probability; and vice versa: a statement with a high probability will be scientifically uninteresting, because it says little and has no explanatory power. Although we seek theories with a high degree of corroboration, as scientists we do not seek highly probable theories but explanations; that is to say, powerful and improbable theories.
>
> \- _Conjectures and Refutations_, Chapter 1

For the masochists among you who are somehow simultaneously (1) still unconvinced by this argument and (2) eager to hear more, Section 4 will present a short argument that any realistic notion of scientific merit cannot obey the containment rule and thus does not obey Cox's theorem. Before that, I have one more complaint to lodge against Bruce's use of criticism scores.

## 3.4 Criticism scores and the critical discussion

Consider again the three theories $$A, B, C$$. Popperians often talk about the state of the "critical discussion," a term used by Popper to refer to the status of various theories—how well criticized each is, what their merits are, whether each has been falsified, and so on.

Criticism scores should, presumably, reflect the state of the critical discussion. Consider two different scenarios:

$$
\begin{aligned}
S_1: \quad f(A) &= -0.1, & f(B) &= -0.5, & f(C) &= -0.9, \\
S_2: \quad f(A) &= -0.82, & f(B) &= -0.9, & f(C) &= -0.98.
\end{aligned}
$$

$$S_1$$ uses the numbers that Bruce considers in the episode, and $$S_2$$ uses my made-up numbers. If we're prepared to grant, as Bruce wants us to, that these scores satisfy assumptions 1-5 of Cox's theorem and we convert them to probabilities, then we have $$P(A) = 0.6$$, $$P(B) = 0.33$$ and $$P(C) = 0.07$$ in both scenarios.

So we get the same probabilities for two very different states of the critical discussion. In $$S_2$$, all three theories are heavily criticized. This should, presumably, tempt us to look for new theories. In $$S_1$$ meanwhile, $$A$$ is looking pretty good! But after converting to probability, all of these distinctions vanish.

You might say that this is fine, probabilities are only relative. They should only be interpreted in light of the other theories on the table. But hold on, surely you're calculating these probabilities for a reason—to help you decide what to believe, or what to do next. If they collapse meaningful epistemological distinctions, then they are not serving a useful purpose and we ought not to rely on them.

When interpreting the probabilities for $$A$$, $$B$$, and $$C$$, Bruce says:

> In other words, given your current model and your current competing theories, **you have a 60% probability** — call it a plausibility instead if you prefer, doesn't matter what you call it — **that Theory A is correct, and that's your best bet.** **And you have a level of confidence on it**, but it's only a bit above 50/50, so you have a weak confidence given the current state of the critical discussion in your head. Now you know what a Bayesian … belief state actually is. It's the weighted strength of criticism across all the currently considered theories. (Ep. 153, 20:14)

Would you still make this claim with the numbers in $$S_2$$? Do we have a confidence above 50/50 that Theory $$A$$ is correct? I don't think so. I think in that case we would assume that all three theories are junk and we should look for better ones.

If you don't think $$-0.82$$ is such a bad criticism score, we can make it worse. In fact, we can make it arbitrarily bad. All of the following give exactly the same probabilities:

$$
\begin{aligned}
f(A) &= -0.82, & f(B) &= -0.9, & f(C) &= -0.98, \\
f(A) &= -0.955, & f(B) &= -0.975, & f(C) &= -0.995, \\
f(A) &= -0.991, & f(B) &= -0.995, & f(C) &= -0.999, \\
f(A) &= -0.9955, & f(B) &= -0.9975, & f(C) &= -0.9995.
\end{aligned}
$$

And so on. At what point do you think the state of the critical discussion is important to keep in mind? At what point is relative probability starting to lose its purpose?

# 4. Scientific merit breaks Cox's assumptions

Popper valued theories with large _empirical content_, the set of all falsifying statements. But he also valued theories that were highly corroborated, meaning theories that had withstood many (stringent) tests.

Let's say you also value such things and that the numerology gods are holding you hostage until you develop a way to quantify the scientific merit of theories. After you've proposed your measure, you are given three good theories $$A, B, C$$. You are then given evidence $$E$$ which tentatively refutes $$A$$ but leaves $$B$$ and $$C$$ unaffected.

I think your measure of merit will behave like this:

- $$\text{merit}(B \wedge C) > \text{merit}(B)$$ because the conjunction of two unrefuted theories says more than either unrefuted theory individually, and thus has more content. (It is harder to vary, in Deutsch's terminology.)
- $$\text{merit}(B \wedge A) < \text{merit}(B)$$ because $$A$$ is falsified, hence $$B \wedge A$$ is falsified, while $$B$$ is not.

Therefore, conjoining two theories can either increase or decrease the merit, based on the state of the evidence. This shows that merit does not satisfy Cox's assumptions, where plausibilities have to be monotonic under conjunction.

Here's a short example from the history of the debate over continental drift.

<img id='img-80' src="/assets/writing_images/continental-drift-fossil-map.png" alt="Map of fossil evidence across the southern continents">
<p class='caption' id='center' markdown='1'>Fossil evidence that the continents were once connected. I swear I did not draw this, [apparently it is a classic picture](https://ucmp.berkeley.edu/science/trackways/trackways3.php) by the US Geological Survey.</p>

Let $$B$$ = "the continents move," $$C$$ = "new seafloor forms at mid-ocean ridges and spreads outward, carrying the continents with it," and $$A$$ = "the continents plough through the ocean floor, pushed by forces from the Earth's spin and the tides." Theory $$A$$ was [Wegener's original mechanism](https://en.wikipedia.org/wiki/Continental_drift#Wegener_and_his_predecessors) and $$C$$ is [seafloor spreading](https://en.wikipedia.org/wiki/Seafloor_spreading), proposed by Harry Hess and Robert Dietz in the early 1960s.

The theory $$B \wedge C$$ is modern plate tectonics which, given the current evidence, is our best theory. In particular, it's better than $$B$$, which is correct but vague. So $$\text{merit}(B \wedge C) > \text{merit}(B)$$. Meanwhile, Wegener's theory was falsified when it turned out the required forces were too weak. So $$B \wedge A$$ has the lowest merit among the three and $$\text{merit}(B \wedge A) < \text{merit}(B)$$, since $$B$$ is at least true. On the probability view of things, meanwhile, $$B$$ is the best of the three.

# 5. Let's not shoehorn probability into epistemology

I've tried to show that Cox's theorem doesn't force us to put probabilities on theories. Our judgements about which theories are good need not obey the probability calculus, nor should we want them to. Those of us who value bold theories which make risky predictions are relying on criteria besides probability to inform our judgements as to what makes a good theory—criteria which are, provably, distinct from the probability calculus.

It might be easy to mistake my position for something more radical, perhaps even as arguing that probability is never useful. Luckily, to disabuse you of this, I can just point you towards how I spend the majority of my intellectual life, which is as a statistician. Much of my day is spent working with, and thinking about, probability.

The difference is that, in statistics, we are very careful about where we apply probability. We do not apply it directly to a theory $$T$$, but instead to the predictions made by a theory. I've written in much more detail about this [here](https://www.stepstophaeacia.com/p/scientific-evidence-vs-statistical), but briefly: A theory $$T$$ makes a prediction that we should observe $$O$$ under certain conditions. We set up an experiment to test this (ideally many times), where we can control as many environmental variables as possible.

Statistics is used to give probabilistic conclusions about whether we in fact observed $$O$$ under conditional assumptions about our instrumentation and our data-generating process.

But we are very careful to not propagate these conclusions backwards onto $$T$$ itself. For one, there is no formally satisfying way to do this. Second, as we've seen, many considerations besides our conclusion about $$O$$ go into what we think about $$T$$. Perhaps $$T$$ has made multiple predictions and we've tested several of them, perhaps we're not satisfied with our experimental setup, perhaps $$T$$ is still the only good explanation we have, or perhaps it's still a worse theory than its competitors even though we observed $$O$$.

The mistake of the Bayesian _epistemologist_, as opposed to the Bayesian _statistician_, is to try and use formal statistical methods outside their scope. The epistemologist wants to apply a probabilistic conclusion to a theory $$T$$ itself, instead of to the question of whether we observed the implication of the theory.

So Bruce is correct when he says

> [T]he epistemology is Popper's. Bayesian reasoning is one of our tools. That's the right way to look at it. (Ep. 154, 1:15:12)

He's just applying the tool the wrong way.
