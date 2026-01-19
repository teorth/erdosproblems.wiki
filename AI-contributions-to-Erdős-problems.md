This page collects the various ways in which AI tools have contributed to the understanding of Erdős problems.  Note that a single problem may appear multiple times in these lists.  For further discussion of these contributions, see [this forum](https://www.erdosproblems.com/forum/thread/AI%20Contributions).

## Legend
* 🟢 : full solution to the problem
* 🟡 : partial solution to the problem
* 🔴 : failure to make progress on the problem

## Disclaimers
One should interpret the contributions listed here with the following caveats in mind.
1. Erdős problems vary widely in difficulty (by several orders of magnitude), with a core of very interesting, but extremely difficult problems at one end of the spectrum, and a "long tail" of under-explored problems at the other, many of which are "low hanging fruit" that are very suitable for being attacked by current AI tools.  Unfortunately, it is hard to tell in advance which category a given problem falls into, short of an expert literature review.  (However, if an Erdős problem is only stated once in the literature, and there is scant record of any followup work on the problem, this suggests that the problem may be of the second category.)  In particular, I would advise against direct comparison of raw counts of problems solved by one methodology or another, as this may not be an apples-to-apples comparison.  In particular, **one should not view this page as representing any sort of finely calibrated benchmark.**
2. **Many of the problems on the site currently lack a thorough literature review**, and in the absence of such a review, any designation of a problem as "open" should be viewed as provisional.  In particular, it has already happened multiple times that an AI tool has managed to solve a problem listed as open on the site, only to find shortly afterwards that the problem was in fact solved in the literature (though sometimes by a slightly different method); see Section 2 below. But this does not automatically imply that the AI somehow utilized the literature results to produce its own solution; it may instead be an indication that the problem was sufficiently low in difficulty that it was within reach of both the human literature and (independently) the AI tools.
3. The reporting of these AI tools on this page is highly incomplete, particularly with regards to negative results.  **One should keep selection bias in mind before drawing any conclusions about the success rate of these tools**.
4. In a few cases Erdős stated the problem incorrectly (or the problem was not stated properly on the web site), allowing for the problem as literally stated to be solved on a technicality, even though this was not the actual question Erdős intended to ask.  Working out what Erdős actually intended in such cases requires a somewhat subjective contextual analysis guided by expertise in the subject.
5. If an Erdős problem was first posed $N$ years ago, and was recently solved by an AI tool, it may be misleading to make announcements such as "this problem resisted all human efforts at proof for $N$ years" in order to imply that the problem is particularly difficult.  Such an announcement may be technically true, especially if a comprehensive literature review turns up no significant prior literature on the problem, but it is also possible that this particular question received very little attention from human mathematicians during this time period, and the **absence of any past progress may therefore be more a reflection of the obscurity of the problem than of its difficulty**.  (If on the other hand there is substantial literature expending significant effort on establishing partial results, without generating a clear path to a full solution, this is more convincing evidence of difficulty than mere absence of literature.) 
6. The mathematical interest in these problems does not stem purely from their solution, but also on what insights and lessons the work on these problems sheds on related topics, and how the problem fits into the broader context of the field.  When a solution is human-generated, such additional connections to the rest of the subject tend to be provided organically through the remarks and comments generated in the writing process (which often includes a literature review step).  However, when a solution is primarily AI-generated, this useful penumbra of additional context may be largely absent, rendering the final product of less mathematical utility even if it does technically solve the stated problem.  Thus, **contributions to Erdős problems should be evaluated holistically**, taking into account the extent to which the results have been integrated into the existing web of knowledge around the problem, in addition to whether the problem itself was solved.
7. For the above reasons, **not every solution to an open Erdős problem would automatically qualify as a publishable paper in a reputable math journal**, especially if the problem has not attracted significant prior literature, and the proof techniques ended up being minor modifications of existing methods.  However, even when the problem solved was obscure and the proof was routine, it is still worth having the solution recorded somewhere in the published literature; the usual solution in such situations is to bundle such solutions as components of a larger paper which makes additional contributions such as a broader literature review, an exploration of the strengths and weaknesses of known methods (using such solutions as examples), and highlighting the open problems that continue to lie out of reach of these methods.
8. For additional guarantees of correctness, **it is considered good practice to formalize AI-generated proofs in a proof assistant language such as Lean**.  However, there are still "exploits" available in such guarantees, for instance if the formal proof introduces additional axioms, or if there is a misformalization of the problem statement that may exploit some quirk of the math library or syntax used in the formalization.  An AI-generated formal proof that is suspiciously short and elementary (or suspiciously verbose and trivial) is particularly subject to this issue, particularly in the hands of a user without extensive experience formalizing proofs by hand.
9. The data in these tables is only a summary of some of the aspects of the AI contribution being recorded, in order to organize such data in a systematic fashion.  However, the nature of each contribution often contains additional nuances and details beyond the information recorded here.  **One should view this wiki as reference to allow one to begin the complex process of assessing the full ramifications of an AI-assisted contribution, rather than a definitive verdict on that assessment**. For a fuller picture of each contribution, I recommend visiting the linked page on the Erdős problem web site, and reading both the status page and the forum comments carefully.
10.  The status of AI contributions as recorded on this wiki is subject to revision as new information comes in, for instance regarding the discovery of relevant past literature, or errors found in the AI-generated argument, the formulation of the Erdős problem, or in previous published or unpublished work on the problem.  This status tends to stabilize within a few days of the result being reported.  However, **if the result was only obtained in the last few days, the information provided on this site should be regarded as fluid and provisional, rather than definitive and final**.  

## I just saw an exciting announcement on social media about AI being used to solve an Erdős problem.  Why can't I find out about it on this page?

If the social media post is very recent, then most likely the claim is undergoing an expedited, but not instantaneous, peer review over at the [Erdős problem web site](https://www.erdosproblems.com/).  The discussion page for the Erdős problem in question is most likely the best place to get the most recent updates, and in particular to perform the due diligence needed to take into account the caveats listed above; until then, the problem may be placed in the "pending assessment" category below.  Once the discussion on that page has reached consensus, this contribution will most likely be moved from "pending assessment" to a different category on this site; but until then, I recommend taking any bold claims about this achievement with a grain of salt, and check back in a couple hours or days for a more accurate update. (See also Disclaimer 10 above.)

It is also worth bearing in mind that social media algorithms, as well as online communities devoted to a single cause, have a tendency to selectively promote news items that are consistent with a single narrative or agenda, while downplaying or not mentioning at all other relevant news items that go against such a narrative.  One should keep the possible effects of [observer bias](https://en.wikipedia.org/wiki/Observer_bias) and [reporting bias](https://en.wikipedia.org/wiki/Reporting_bias) in mind when trying to obtain a complete picture of a situation; when possible, I encourage you to inspect the source material directly (or, failing that, to seek out a diverse set of opinions and interpretations of that situation).

## I think I managed to get my favorite AI tool to solve an open Erdős problem!  What do I do next?

This can be an exciting and exhilarating feeling!  But if you are not a domain expert in this subject, then you may fall victim to one of the caveats listed above (Disclaimers 2, 4, 6, and 8 are particularly relevant), especially given that large language models can make egregiously incorrect statements and arguments.  I would take a deep breath, stay as grounded as possible, and ask oneself the following questions:
1. **Do I understand why this question was asked by Erdős, and why the hypotheses and conclusions were formulated the way they were?**  Carefully reading the original source papers of Erdős, as well as other references mentioned on the Erdős problem page, can provide valuable context (see Disclaimer 6), and possibly a clue that you may have been solving a misformalized version of the problem (see Disclaimer 4).
2. **Have I performed my own literature review on the problem? How does this problem relate to other results and questions in the field?**  Traditional literature review involves careful reading of relevant papers, web search tools such as [Google Scholar](https://scholar.google.com/), or bibliographic search engines such as [MathSciNet](https://mathscinet.ams.org/mathscinet/search.html) or [zbMath](https://zbmath.org/); in particular, doing forward and backward citation searches on the key papers identified on Erdős problem page is an excellent place to start.  Nowadays, AI deep research tools, such as ChatGPT DeepResearch or Gemini DeepResearch, are also worth utilizing (see Disclaimer 2).  If you are not a domain expert, but are in contact with one, running your proposed solution past that expert for comments would also be highly recommended (while staying respectful of their time, of course).
3. **Do I understand what the key ideas of the solution are, and how the hypotheses are utilized to reach the conclusion?** If you cannot communicate the main ideas of the proof to others without consulting the AI-generated solution, this is a significant "red flag" that the solution may be an AI "hallucination", particularly if the proof has not been formally verified.
4. **How does the proof method compare to that in past literature? What was the key new insight that allowed this solution to succeed when previous methods failed?** Being able to answer Question 2 and Question 3 will likely give you the ability to answer this question as well; however, being unable to satisfactorily answer this question is another significant red flag. In particular, **a proof that is suspiciously short, suspiciously elementary, proves significantly more than the problem asks for, or does not fully utilize the given hypotheses, could in fact be solving a misstated or misformalized version of the problem**.
5. **Can I generate a formalized version of the proof?**  Nowadays there are several autoformalization tools available to formalize your solution in a proof assistant language such as Lean; for instance, one can try any of the major LLMs, or specialized tools such as Aristotle.  If an LLM can indeed be coaxed to produce a Lean proof, one should then verify it, for instance by following the [instructions here](https://leanprover-community.github.io/did_you_prove_it.html).  Having a valid Lean certificate available will **significantly** increase the chance that your solution will receive serious expert attention, although (as per Disclaimer 8) there is still the possibility of misformalization or reliance on syntactic "exploits" if you do not have sufficient expertise in Lean to independently verify the AI-generated proof.

Another good practice is to submit your AI-generated proof to a separate AI tool and ask it to critically evaluate the proof for correctness, and whether it is actually solving the Erdős problem in the spirit intended. (But it is important to specify that one is interested in constructive criticism; many AI tools, by default, exhibit excessive "sycophancy" and will aim for pleasing responses rather than critical ones.)

If you believe you have performed enough due diligence to satisfactorily answer these questions, then it would be appropriate to announce your solution, with relevant links and summaries, to the Erdős problem page, where the community there will likely evaluate this submission, for instance by investigating the questions outlined above.  One should bear in mind the <A HREF="https://www.erdosproblems.com/forum/">comment policy</A> of that site when doing so, with the following portions of that policy being particularly relevant for such announcements:
* Comments prepared with the assistance of AI are permitted, provided (a) this is disclosed, (b) the contents (including mathematics, code, numerical data, and the existence of relevant sources) have been carefully checked and verified by the user themselves without the assistance of AI, and (c) the comment is not unreasonably long.
* Low-value comments that [an admin] judge[s] to be written by AI may be not shown and/or deleted at [their] discretion.
* Long detailed formal proofs of problems should not be posted as comments; if you have such a proof (and have checked yourself, as a human, that it is correct), you are encouraged to write it up as a preprint in the traditional fashion and submit it to a journal. 

Finally, it is worth reiterating Disclaimer 6: **the Erdős problems are not a benchmaxxing competition**.  In many ways, many of the problems are only a convenient set of guideposts for deepening our understanding of an area of mathematics; while some of them have turned out to be quite central to the further development of a field, most of them are not really an objective in and of themselves.  (An exception would be for the small number of problems for which Erdős did offer some minor cash prizes; these are currently administered by [Steve Butler](https://sites.google.com/view/stevebutler) at the Combinatorics Foundation.)  Viewing these problems through an overly competitive lens is in fact counter to the collaborative spirit of modern mathematics, and is generally discouraged by the mathematics community.

## I'm not a domain expert, but my AI tool seems to have made some partial progress on an Erdős problem, before getting stuck.  How can I finish the job?

Human domain experts have been able to make progress on difficult open problems by finding non-trivial arguments to reduce the problems to simpler ones, which then needed the assistance of other mathematicians with a different "box of tools" to solve.  AI tools have some capability to also achieve such reductions, for problems below a certain difficulty threshold.  However, when tasked to solve a particularly difficult problem, an AI tool can find ways to compress all the difficulty into one technical claim, and show (either correctly, mostly correctly, or not correctly at all) that the original problem follows from this technical claim; but this claim is often at least as hard to prove as the original problem.  It is much easier to "reduce" a difficult problem to an even more difficult problem, than it is to reduce to a simpler problem!

Human experts, with their [combination of both rigorous and intuitive reasoning](https://terrytao.wordpress.com/career-advice/theres-more-to-mathematics-than-rigour-and-proofs/), eventually develop a sense of how difficult a given claim will be to prove, and if a claimed reduction is obtained organically by human-generated means, they can assess with some degree of accuracy whether that reduction represents real progress towards a problem, or is simply concealing or relocating the main difficulties of a problem.  However, at the current level of technology, for problems that are beyond the reach of standard methods, AI-generated arguments often lack the high-level conceptual overview that facilitates such an assessment.  As such, it can require a significant investment of time and careful attention in order for a human expert to predict whether an AI-generated partial solution is at all viable.

Because of this, it is unlikely that one will be able to entice many domain experts to look at a raw AI-generated partial solution to a problem.  But there are some ways to augment such an AI-generated solution with additional context that *might* increase the probability of getting useful expert feedback:

1. Identify a clear, stand-alone statement that one has reduced the problem to.  Ideally, this statement should be describable without a lot of bespoke notation that was generated by the AI; if possible, notation should be aligned to that in existing literature.
2. Explain at a conceptual level what this statement is saying, and how it compares to other statements, conjectures, or heuristics of a similar nature in the literature.
3. Describe, at a high level, and preferably in human-generated text, how the original problem will follow from this statement.  
4. Supply a formalized proof (e.g., in Lean) of this reduction.

(Many of the questions that were suggested to ask in the previous section are also worth asking, with appropriate modifications, for this current situation.)

If you have achieved these tasks, you might try discussing this partial solution on the Erdős problem web site, where you may be able to recieve an expert assessment on whether the AI tool has reduced the problem that is genuinely simpler to solve than the original problem, or instead looks at least as difficult to resolve as the original problem.


## External sources

- [This webpage](https://mehmetmars7.github.io/Erdosproblems-llm-hunter/erdos.html) collects some attempts using AI to solve Erdős problems.
- [This blog post "Is AI solving open Erdős problems?"](https://zeyu-zheng.github.io/blog/erd%C5%91sConjectures.html) discusses some of the AI-generated solutions to Erdős problems (last updated, Jan 7, 2026).

# 1. Fully AI-generated solutions, partial solutions, or negative results for previously open problems, for which subsequent literature review did not reveal any further relevant prior partial or full solutions.

| Problem | AI tools used | Date | Outcome | 
| ------- | -------- | -------------- | ----| 
| [[36]](https://www.erdosproblems.com/36) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🟡 Slight improvement to past construction |
| [[42]](https://www.erdosproblems.com/42) | GPT-5.2 Pro, ChatGPT DeepResearch, Manus' Wide Research, Codex, Aristotle | 19 Jan, 2026 | 🟡 Partial result (Lean)
| [[51]](https://www.erdosproblems.com/51) | ChatGPT (free version) | 11 Jan, 2026 | 🔴 Incorrect proof found |
| [[52]](https://www.erdosproblems.com/52) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🔴 Did not match past constructions |
| [[64]](https://www.erdosproblems.com/64) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | No counterexample found |
| [[67]](https://www.erdosproblems.com/67) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🔴 Did not match past constructions |
| [[106]](https://www.erdosproblems.com/106) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | Matched past construction |
| [[124]](https://www.erdosproblems.com/124) | Aristotle | 29 Nov, 2025 | 🟡 Partial result (Lean) |
| [[205]](https://www.erdosproblems.com/205) | Aristotle, ChatGPT 5.2 Thinking | 10 Jan, 2026 | 🟢 Full solution (Lean) |
| [[233]](https://www.erdosproblems.com/233) | ChatGPT 5.2 Pro | 18 Jan, 2026 | 🔴 Incorrect (conditional) proof found  |
| [[391]](https://www.erdosproblems.com/391) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🔴 Did not match past constructions |
| [[460]](https://www.erdosproblems.com/460) | ChatGPT 5.2 Extended Thinking | 14 Jan, 2026 | 🟡 Cheap solution to previous formulation of the problem |
| [[477]](https://www.erdosproblems.com/477) | AlphaProof | 7 Jan, 2026 | 🟡 Proof of variant problem (Lean) |
| [[486]](https://www.erdosproblems.com/486) | ChatGPT 5.2 | 11 Jan, 2026 | 🟡 Cheap counterexample to previous formulation of the problem |
| [[493]](https://www.erdosproblems.com/493) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | No counterexample found |
| [[507]](https://www.erdosproblems.com/507) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🟡 Surpassed some past constructions |
| [[514]](https://www.erdosproblems.com/514) | ChatGPT 5.2 Pro | 17 Jan, 2026 | 🟡 Cheap counterexample to previous formulation of problem |
| [[563]](https://www.erdosproblems.com/563) | ChatGPT 5.2 Pro | 17 Jan, 2026 | 🟡 Cheap counterexample to previous formulation of problem |
| [[616]](https://www.erdosproblems.com/616) | ChatGPT 5.2 Pro, Gemini 3 Pro, Claude 4.5 Sonnet| 18 Jan, 2026 | 🔴 Incorrect proof found |
| [[652]](https://www.erdosproblems.com/652) | GPT 5.2 Pro | 17 Jan, 2026 | 🟢 Full solution (by applying an existing theorem) |
| [[665]](https://www.erdosproblems.com/665) | ChatGPT 5.2 Pro | 17 Jan, 2026 | 🟡 Cheap counterexample to previous formulation of problem |
| [[684]](https://www.erdosproblems.com/684) | ChatGPT 5.2 Thinking | 19 Jan, 2026 | 🟡 New partial result |
| [[850]](https://www.erdosproblems.com/850) | ChatGPT 5.2 Pro | 19 Jan, 2026 | 🟡 Cheap counterexample to previous formulation of problem |
| [[868]](https://www.erdosproblems.com/868) | ChatGPT 5.2 multi-agent system | 13 Jan, 2026 | 🔴 Did not find viable approach |
| [[888]](https://www.erdosproblems.com/888) | GPT 5.2 Thinking, Opus 4.5,  Gemini 3 Pro| 18 Jan, 2026 | 🔴 Incorrect proof found |
| [[949]](https://www.erdosproblems.com/949) | AlphaProof | 7 Jan, 2026 | 🟡 Proof of variant problem (Lean) |
| [[1097]](https://www.erdosproblems.com/1097) | [AlphaEvolve](https://arxiv.org/abs/2511.02864) | 3 Nov, 2025 | 🟡 Slight improvement to past construction |

**IMPORTANT NOTE #1:** Some new AI-generated solutions to open problems are categorized under Sections 2, 3 or 4, due to prior or subsequent literature review revealing partial solutions or alternate full solutions, or significant interactions with human contributors. I would caution against blindly using the section placement of an AI contribution (which is primarily for the organizational purposes of the wiki) as a rating of the significance of the contribution; this needs to be evaluated holistically, bearing in mind all the caveats mentioned previously.  For instance, we have found empirically that problems that could be solved fully by AI without the benefit of prior literature or human interaction tend to be simpler and have shorter proofs than problems that required a combination of AI, human input, and past literature to solve.   For this and other reasons, **one should not treat the tables in this wiki as any sort of leaderboard.**

**IMPORTANT NOTE #2:** The results in this section in particular are particularly prone to a strong reporting bias: an application of an autonomous AI tool to an open Erdős problem that does not result in significant progress will most likely fail to be reported on the site.  As such, there are a large number of 🔴 failures to solve such problems that are absent from the above table; indeed, it may be safe to assume that for any widely available AI tool capable of mathematical reasoning, that the tool has already been quietly applied at least once to a significant fraction of the currently open Erdős problems, without notable success.  **One should keep this reporting bias in mind when trying to assess the success rates of these tools**. (See [this web page](https://mehmetmars7.github.io/Erdosproblems-llm-hunter/erdos.html) for one example of a more comprehensive reporting of AI-generated solutions to Erdos problems, that has a more complete reporting of negative results.)

# 2. Fully AI-generated solutions to problems, for which subsequent literature review found full or partial solutions

| Problem | AI tools used | Date | Outcome | Literature result | Literature result found on | Similar proofs? |
| ------- | -------- | -------------- | ----| ----------------- | ----------------------- | --- |
| [[281]](https://www.erdosproblems.com/281) | GPT 5.2 Pro | 17 Jan, 2026 | 🟢 Full solution | 🟢 Davenport and Erdős (1936) + Rogers (in Halberstam-Roth (1966)) | 18 Jan, 2026 | No
| [[333]](https://www.erdosproblems.com/333) | ChatGPT 5.2 Pro, Claude Opus 4.5 | 25 Dec, 2025 | 🟢 Full solution (Lean) | 🟢 Erdős and Newman (1977) | 25 Dec, 2025 | Yes
| [[397]](https://www.erdosproblems.com/397) | Aristotle, ChatGPT 5.2 Pro | 10 Jan, 2026 | 🟢 Full solution (Lean) | 🟡 Elkies (2013); 🟢 China TST competition (2012) | 10 Jan, 2026; 14 Jan, 2026 | No (Elkies); Yes (TST)
| [[728]](https://www.erdosproblems.com/728) | Aristotle, ChatGPT 5.2 Pro | 6 Jan, 2026 | 🟢 Full solution (Lean) | 🟡 Pomerance (2014) | 5-6 Jan, 2026 | Yes
| [[897]](https://www.erdosproblems.com/897) |  Aristotle, Archivara | 26 Dec, 2025 | 🟢 Full solution (Lean) | 🟢 Wirsing (1981) | 26 Dec, 2025 | Yes
| [[1026]](https://www.erdosproblems.com/1026)  | Aristotle | 7 Dec, 2025  | 🟢 Full solution (Lean) | 🟢 Tidor, Wang, and Yang (2016) | 8 Dec, 2025 | Only after applying an argument from Seidenberg (1959) 
| [[1077]](https://www.erdosproblems.com/1077) | Aristotle | 24 Dec, 2025 | 🟡 Trivial counterexample to previous formulation of problem (Lean) | 🟢 Jiang and Longbrake (2025) | 28 Dec, 2025 | No

**NOTE**: The process by which an AI arrives at an output text is a convoluted and opaque one.  In the situations listed in the above table, the prior literature on the problem was likely used as a (tiny) portion of the data set used to train the AI tool.  However, it is difficult to say with any degree of certainty whether the solution produced by the AI was genuinely influenced, either directly or indirectly, by this prior literature; in some cases the AI tool may well have "independently" arrived at a comparable (or superior) solution to that in the literature, despite the presence of that literature in the AI's training data.  Readers are invited to compare the AI-generated solution with the prior literature and draw their own tentative conclusions. 

# 3. AI-generated tools applied to problems with previously known full or partial solutions

| Problem | AI tools used | Date | Literature result | Outcome |  
| ------- | -------- | -------------- | ----------------- | ---- |
| [[43]](https://www.erdosproblems.com/43) | Aristotle | 4 Dec, 2025 |  🟡 Barreto (2025) | 🟡 New proof of partial result (Lean)
| [[124]](https://www.erdosproblems.com/124) | Gemini DeepThink | 30 Nov, 2025 | 🟡 Aristotle (2025) | 🔴 Did not reproduce a known partial result despite hints 
| [[198]](https://www.erdosproblems.com/198)  | AlphaProof | 2025 |  🟢 Baumgartner (1975) | 🟢 New proof found
| [[224]](https://www.erdosproblems.com/224) | GPT 5.2 Thinking, Codex | 14 Jan, 2026 | 🟢 Danzer and Grünbaum (1962) | 🟢 New proof found (Lean)
| [[264]](https://www.erdosproblems.com/264) | Aristotle | 18 Dec, 2025 | 🟡 Kovač and Tao (2024) | 🟡 New proof of partial result (Lean); 🔴 no progress on remaining open problems
| [[379]](https://www.erdosproblems.com/379) | Seed-Prover 1.5 | 21 Dec, 2025 |  🟢 Cambie, Kovač and Tao (2025) | 🟢 New proof found
| [[392]](https://www.erdosproblems.com/392) | GPT-5.2 Pro, Aristotle | 31 Dec, 2025 |  🟢 Erdős and Graham (unpublished, 1980), Cambie (2025) | Unable to reconstruct unpublished proof (which is now believed to be incomplete)
| [[488]](https://www.erdosproblems.com/488) | Aristotle | 27 Nov, 2025 | 🟡 Cambie (2025) | 🟡 New disproof of alternate version (Lean)
| [[493]](https://www.erdosproblems.com/493) | SeedProver, Aristotle, ChatGPT | 2025 | 🟢 Seamans (2025) | 🟢 New or existing proof found (Lean)
| [[679]](https://www.erdosproblems.com/679) | Aristotle| 12 Jan, 2026 | 🟡 DottedCalculator (2025) | 🟡 Improved proof by reducing dependence on prime number theorem
| [[729]](https://www.erdosproblems.com/729) | Aristotle, ChatGPT 5.2 Pro | 8-10 Jan, 2026 | 🟡 Barreto, GPT 5.2-Pro, Aristotle (2026) [full solution to #728]| 🟢 Full solution (Lean)
| [[868]](https://www.erdosproblems.com/868) | ChatGPT 5.2 multi-agent system | 13 Jan, 2026 | 🟡 Erdős and Nathanson (1989) | 🟡 New partial solution |
| [[871]](https://www.erdosproblems.com/871) | Claude Opus 4.5, Gemini 3 Pro | 5 Jan, 2026 | 🟡 Erdős and Nathanson (1989) | 🟢 Existing partial result upgraded to full solution (Lean)
| [[942]](https://www.erdosproblems.com/942) | Gemini | 23 Nov, 2025 | 🟡 Erdős (unpublished, 1976) | 🟡 New proof found
| [[958]](https://www.erdosproblems.com/958) | Aristotle | 27 Dec, 2025 |  🟢 Clemen, Dumitrescu, and Liu (2025) | 🟢 New proof found (Lean)
| [[1007]](https://www.erdosproblems.com/1007) | Aristotle | Jan 19, 2026 |  🟢 House (2013), 🟢 Chaffee and Noble (2016) | 🟢 New proof found (Lean)
| [[1043]](https://www.erdosproblems.com/1043) | Aristotle | 28 Dec, 2025 |  🟢 Pommerenke (1961) | 🟢 New proof found (Lean)
| [[1043]](https://www.erdosproblems.com/1043) | ChatGPT | 30 Dec, 2025 |  🟢 Pommerenke (1961), Aristotle | 🟢 New proof found
| [[1095]](https://www.erdosproblems.com/1095) | Aristotle | 30 Dec, 2025 |  🟡 Ecklund, Erdős, and Selfridge (1975) | 🟡 New proof of (slightly weaker) partial result found (Lean); 🔴 no progress on remaining open problems

**NOTE**: For the problems in this section, an existing result in the literature may have been provided as input to an autonomous AI tool, which in some (though not all) cases was able to obtain alternate proofs or improved results.  As indicated in the table, the existing result that was inputted could be either human-generated, AI-generated, or some combination of both.  In some cases, the prior literature was not explicitly given to the tool, but (as in Section 2) it is possible that this literature was included its training data. The exact nature of the interaction with the prior literature varies from problem to problem, and readers are encouraged to visit the problem page on the Erdős problem web site to find out more details about each such instance.

# 4. Solutions generated by humans in collaboration with AI

| Problem | Human collaborators | AI tools used | Date | Outcome | 
| ------- | -------- | --- | -------------- | --- |
| [[367]](https://www.erdosproblems.com/367) | Boris Alexeev, Wouter van Doorn, Terence Tao | Gemini Deepthink, Aristotle | 20-22 Nov, 2025 | 🟡 Partial result
| [[401]](https://www.erdosproblems.com/401) | Boris Alexeev, Kevin Barreto, Leeham, Nat Sothanaphan | Aristotle, ChatGPT-5.2 Pro | 10-11 Jan, 2026 | 🟢 Counterexample to alternate formulation; full solution to revised formulation (Lean)
| [[460]](https://www.erdosproblems.com/460) | Przemek Chojecki | GPT 5.2 | In progress | 🟡 Reduction to a simpler problem
| [[659]](https://www.erdosproblems.com/659) | Benjamin Grayzel | Gemini 3.0 | 13 Jan, 2026 | 🟢 Full solution (Lean)
| [[848]](https://www.erdosproblems.com/848) | Mehtaab Sawhney, Mark Sellke | GPT-5 | 12 Oct-20 Nov, 2025 | 🟢 Full solution 
| [[1026]](https://www.erdosproblems.com/1026)  | Boris Alexeev, Stijn Cambie, Terence Tao, Lawrence Wu | ChatGPT, Aristotle, AlphaEvolve, Gemini | 8 Dec, 2025  | 🟢 Full solution (Lean)
| [[1038]](https://www.erdosproblems.com/1038) | Junnosuke Koizumi, jspier, Nat Sothanaphan, Terence Tao| ChatGPT, AlphaEvolve | In progress | 🟡 Partial result 

**NOTE**: It is expected that research projects involving significant human input will likely rely upon, or be directly or indirectly inspired by, previous literature on this or related problems; and during the course of literature review (or the refereeing process), it is also not uncommon that other relevant existing literature is brought to light.  In contrast to Sections 2 and 3, we do not report these (routine) linkages to the literature here, but refer the reader to the discussion pages for the indicated Erdős problem, as well as the writeup of these results, for such connections to the literature.

# 5. Problems with an AI-powered literature review

| Problem | AI tools used | Review performed on | Outcome |
| ------- | -------- | ------------------- | ------- |
| [[35]](https://www.erdosproblems.com/35) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[66]](https://www.erdosproblems.com/66) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[94]](https://www.erdosproblems.com/94) | GPT-5 | 2 Nov, 2025 | 🟢 Full solution found |
| [[96]](https://www.erdosproblems.com/96) | ChatGPT DeepResearch | 12 Jan, 2026 | No new results found |
| [[124]](https://www.erdosproblems.com/124) | ChatGPT DeepResearch, Gemini DeepResearch | 30 Nov, 2025 | No significant results found |
| [[167]](https://www.erdosproblems.com/167) | GPT-5 | 12 Oct, 2025 | 🟡 Partial results found |
| [[188]](https://www.erdosproblems.com/188) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[203]](https://www.erdosproblems.com/203) | ChatGPT DeepResearch, Gemini DeepResearch | 19 Oct, 2025 | No significant results found |
| [[205]](https://www.erdosproblems.com/205) | ChatGPT DeepResearch | 10 Jan, 2026 | No significant results found |
| [[223]](https://www.erdosproblems.com/223) | GPT-5 | 13 Oct, 2025 | 🟢 Full solution found |
| [[248]](https://www.erdosproblems.com/248) | Gemini DeepResearch | 19 Oct, 2025 | No significant results found |
| [[281]](https://www.erdosproblems.com/281) | ChatGPT DeepResearch, Gemini DeepResearch, Claude | 17 Jan, 2026 | 🔴 Failed to find the two literature results which, when combined, solve the problem |
| [[330]](https://www.erdosproblems.com/330) | ChatGPT DeepResearch, Gemini DeepResearch, Claude | 19 Dec, 2025 | 🔴 Partial results found (with inaccuracies); did not find literature proof |
| [[333]](https://www.erdosproblems.com/333) | ChatGPT 5.2 Pro | 25 Dec, 2025 | 🔴 Incorrect proof claimed; did not find literature proof |
| [[334]](https://www.erdosproblems.com/334) | Gemini DeepResearch | 19 Nov, 2025 | No significant results found |
| [[339]](https://www.erdosproblems.com/339) | GPT-5 | 11 Oct, 2025 | 🟢 Full solution found |
| [[347]](https://www.erdosproblems.com/347) | ChatGPT DeepResearch | 25 Oct, 2025 | 🟢 Full solution found |
| [[354]](https://www.erdosproblems.com/354) | ChatGPT DeepResearch | 19 Oct, 2025 | 🟡 Partial results found |
| [[367]](https://www.erdosproblems.com/367) | ChatGPT DeepResearch, Gemini DeepResearch | 22 Nov, 2025 | 🔴 No significant results found; did not find Erdős problems community proof |
| [[370]](https://www.erdosproblems.com/370) | ChatGPT DeepReseach, Gemini, Gemini DeepResearch | 17 Oct, 2025 | 🟡 Problem found to be misstated; solutions to variants found |
| [[387]](https://www.erdosproblems.com/387) | ChatGPT DeepResearch | 1 Nov, 2025 | 🟡 Partial results found |
| [[397]](https://www.erdosproblems.com/397) | ChatGPT DeepResearch | 10 Jan, 2026 | 🟢 Full solution found  |
| [[401]](https://www.erdosproblems.com/401) | Claude | Jan 10, 2026 | No significant results found |
| [[421]](https://www.erdosproblems.com/421) | ChatGPT DeepResearch, Gemini DeepResearch | 18 Oct, 2025 | No significant results found |
| [[434]](https://www.erdosproblems.com/434) | GPT-5 | 29 Oct, 2025 | 🔴 Literature proof not found |
| [[481]](https://www.erdosproblems.com/481) | ChatGPT DeepResearch, Gemini DeepResearch | 1 Dec, 2025 | 🟡 Unwittingly reproduced existing proof |
| [[481]](https://www.erdosproblems.com/481) | ChatGPT | 3 Dec, 2025 | 🟢 Full solution found |
| [[494]](https://www.erdosproblems.com/494) | GPT-5 | 13 Oct, 2025 | 🟢 Full solution found |
| [[515]](https://www.erdosproblems.com/515) | GPT-5 | 15 Oct, 2025 | 🟢 Full solution found |
| [[516]](https://www.erdosproblems.com/516) | ChatGPT DeepResearch, Claude, Gemini DeepResearch | 28 Dec, 2025 | 🟢 Problem found to be misstated; full solution to actual problem found  |
| [[524]](https://www.erdosproblems.com/524) | ChatGPT 5.2 Pro | 27 Dec, 2025 | 🟡 Partial results found  |
| [[559]](https://www.erdosproblems.com/559) | ChatGPT DeepResearch, Gemini DeepResearch | 26 Oct, 2025 | 🟡 Partial results found |
| [[575]](https://www.erdosproblems.com/575) | ChatGPT | 14 Jan, 2026 | 🟡 Paper identifying a misstatement to the problem found |
| [[591]](https://www.erdosproblems.com/591) | ChatGPT DeepResearch | 17 Jan, 2026 | 🟢 Full solution found |
| [[621]](https://www.erdosproblems.com/621) | GPT-5 | 13 Oct, 2025 | 🟢 Full solution found |
| [[645]](https://www.erdosproblems.com/645) | GPT-5 | 20 Oct, 2025 | 🟢 Full solution found |
| [[652]](https://www.erdosproblems.com/652) | ChatGPT DeepResearch | 17 Jan, 2026 | 🔴 Failed to find the literature result that essentially solves the problem |
| [[659]](https://www.erdosproblems.com/659) | Gemini DeepResearch | 13 Jan, 2026 | 🟡 Partial solution (upgradeable to full solution) found |
| [[686]](https://www.erdosproblems.com/686) | ChatGPT, Gemini DeepThink, Gemini DeepResearch | 18 Oct, 2025 | No significant results found  |
| [[689]](https://www.erdosproblems.com/689) | ChatGPT DeepResearch, Gemini DeepResearch | 29 Oct, 2025 | No significant results found |
| [[672]](https://www.erdosproblems.com/672) | ChatGPT | 7 Jan, 2025 | 🟡 Partial results found |
| [[700]](https://www.erdosproblems.com/700) | ChatGPT DeepResearch | 17 Dec, 2025 | No significant results found |
| [[707]](https://www.erdosproblems.com/707) | ChatGPT | 22 Oct, 2025 | 🔴 Literature proof not found |
| [[728]](https://www.erdosproblems.com/728) | ChatGPT DeepResearch | 15 Dec, 2025 | No significant results found |
| [[729]](https://www.erdosproblems.com/729) | ChatGPT DeepResearch | Jan 10, 2026 | 🟡 Related results found |
| [[737]](https://www.erdosproblems.com/737) | GPT-5 | 30 Sep, 2025 | 🟢 Full solution found |
| [[750]](https://www.erdosproblems.com/750) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[786]](https://www.erdosproblems.com/786) | ChatGPT DeepResearch, Gemini DeepResearch | 18 Oct, 2025 | No significant results found |
| [[788]](https://www.erdosproblems.com/788) | GPT-5 | 14 Oct, 2025 | 🟡 Partial results found |
| [[793]](https://www.erdosproblems.com/793) | ChatGPT DeepResearch | 30 Nov, 2025 | 🟡 Partial results found |
| [[811]](https://www.erdosproblems.com/811) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[822]](https://www.erdosproblems.com/822) | GPT-5 | 13 Oct, 2025 | 🟢 Full solution found |
| [[827]](https://www.erdosproblems.com/827) | GPT-5 | 14 Oct, 2025 | 🟡 Partial results found |
| [[829]](https://www.erdosproblems.com/829) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[847]](https://www.erdosproblems.com/847) | GPT-5.2 Pro | 19 Jan, 2026 | 🟢 Full solution found |
| [[871]](https://www.erdosproblems.com/871) | ChatGPT DeepResearch | 6 Dec, 2025 | 🟡 Partial results found |
| [[903]](https://www.erdosproblems.com/903) | GPT-5 | 14 Oct, 2025 | 🟢 Full solution found |
| [[906]](https://www.erdosproblems.com/906) | ChatGPT DeepReseach, Gemini DeepResearch | 17 Oct, 2025 | No significant results found |
| [[915]](https://www.erdosproblems.com/915) | ChatGPT DeepResearch | 26 Oct, 2025 | 🟡 Partial results found |
| [[940]](https://www.erdosproblems.com/940) | ChatGPT DeepResearch | 24 Oct, 2025 | No significant results found |
| [[942]](https://www.erdosproblems.com/942) | ChatGPT DeepResearch | 23 Nov, 2025 | 🟡 Partial results found |
| [[965]](https://www.erdosproblems.com/965) | ChatGPT | 2 Jan, 2026 | 🟢 Full solution found |
| [[967]](https://www.erdosproblems.com/967) | GPT-5 | 29 Oct, 2025 | No significant results found |
| [[990]](https://www.erdosproblems.com/990) | ChatGPT DeepResearch, Gemini DeepResearch | 20 Oct, 2025 | 🟡 Partial results found |
| [[1002]](https://www.erdosproblems.com/1002) | ChatGPT DeepResearch, Gemini DeepResearch | 3 Nov, 2025 | No significant results found |
| [[1008]](https://www.erdosproblems.com/1008) | GPT-5 | 29 Sep, 2025 | 🟢 Full solution found |
| [[1011]](https://www.erdosproblems.com/1011) | GPT-5 | 13 Oct, 2025 | 🟡 Partial results found |
| [[1016]](https://www.erdosproblems.com/1016) | ChatGPT DeepResearch, Gemini DeepResearch | 18 Oct, 2025 | 🟡 Partial results found |
| [[1019]](https://www.erdosproblems.com/1019) | ChatGPT DeepResearch, Gemini DeepResearch | 18 Oct, 2025 | 🟡 Solution claim found, but precise citation not found |
| [[1022]](https://www.erdosproblems.com/1028) | ChatGPT DeepResearch, Gemini DeepResearch | 4 Dec, 2025 | No significant results found |
| [[1038]](https://www.erdosproblems.com/1038) | Gemini DeepResearch | 16 Nov, 2025 | No significant results found |
| [[1041]](https://www.erdosproblems.com/1041) | GPT-5 | 16 Nov, 2025 | No significant results found |
| [[1043]](https://www.erdosproblems.com/1043) | GPT-5 | 12 Oct, 2025 | 🟢 Full solution found |
| [[1044]](https://www.erdosproblems.com/1044) | ChatGPT DeepResearch | 14 Jan, 2026 | No new significant results found |
| [[1079]](https://www.erdosproblems.com/1079) | GPT-5 | 13 Oct, 2025 | 🟢 Full solution found |
| [[1099]](https://www.erdosproblems.com/1099) | ChatGPT DeepResearch, Gemini, Gemini DeepResearch | 19 Oct, 2025 | 🟢 Full solution found |
| [[1105]](https://www.erdosproblems.com/1105) | ChatGPT DeepResearch | 19 Jan, 2026 | 🟡 Partial results found |
| [[1124]](https://www.erdosproblems.com/1124) | ChatGPT | 31 Dec, 2025 | 🟢 Full solution to proposed variant found |
| [[1129]](https://www.erdosproblems.com/1129) | GPT-5.2 Pro | 17 Jan, 2026 | 🟢 Full solution found |
| [[1130]](https://www.erdosproblems.com/1130) | GPT-5.2 Pro | 17 Jan, 2026 | 🟢 Full solution found |

# 6. Proofs that were formalized by AI

| Problem | Proof to be formalized by | AI tools used to formalize | Formalized on | Other known proofs |
| ------- | -------------- | ------- | -----------| -------- |
| [[26]](https://www.erdosproblems.com/26) | 🟢 Ruzsa | Aristotle | 28 Dec, 2025 |
| [[31]](https://www.erdosproblems.com/31) | 🟢 Lorentz (1954), Wouter van Doorn (2025) | ChatGPT, Aristotle | 24 Nov, 2025 |
| [[43]](https://www.erdosproblems.com/43) | 🟡 Barreto (2025) | Claude, Aristotle | 21 Dec, 2025 |  |🟢 Ahlswede and Khachatrian (1995) |
| [[56]](https://www.erdosproblems.com/56) | 🟢 Ahlswede-Khachatrian (1995) | ChatGPT, Aristotle | 25 Nov, 2025 |
| [[94]](https://www.erdosproblems.com/94) |  🟢 Lefmann and Thiele (1995) | ChatGPT 5.2 Thinking, Codex; SeedProver | 15 Jan, 2026 |
| [[105]](https://www.erdosproblems.com/105) |  🟢 Xichuan (2025) | ChatGPT Pro, Aristotle | 17 Nov, 2025 |
| [[106]](https://www.erdosproblems.com/106) | 🟡 Baek, Koizumi, and Ueoro (2024) | Aristotle | 10 Dec, 2025 |
| [[189]](https://www.erdosproblems.com/189) |  🟢 Kovač (2023) | Gemini 3 Pro, Aristotle | 17 Dec, 2025 |
| [[198]](https://www.erdosproblems.com/198) |  🟢 Baumgartner (1975) | ChatGPT, Aristotle | 24 Nov, 2025 |
| [[226]](https://www.erdosproblems.com/226) |  🟢 Sato and Rankin (1974) | Aristotle | 29 Dec, 2025 | 🟢 Barth and Schneider (1970)
| [[229]](https://www.erdosproblems.com/229) |  🟢 Barth and Schneider (1972) | Aristotle | 28 Dec, 2025 |
| [[246]](https://www.erdosproblems.com/246) |  🟢 Birch (1959) | Aristotle | 28 Dec, 2025 |
| [[281]](https://www.erdosproblems.com/281) |  🟢 GPT-5.2 Pro (2026) | Aristotle, Gemini 3 Flash | 19 Jan, 2026 |
| [[290]](https://www.erdosproblems.com/290) |  🟢 van Doorn (2026) | Aristotle | 14 Jan, 2026 |
| [[303]](https://www.erdosproblems.com/303) |  🟢 Brown and Rödl (1991) | SeedProver | 21 Dec, 2025 |
| [[337]](https://www.erdosproblems.com/337) | 🟢 Ruzsa and Turjányi (1985) | Aristotle | 10 Dec, 2025 | 
| [[350]](https://www.erdosproblems.com/350) | 🟢 Ryavec (1974) | ChatGPT, Aristotle | 25 Nov, 2025 | 
| [[367]](https://www.erdosproblems.com/367) | 🟡 Erdős problems community (2025) | Aristotle | 22 Nov, 2025 |
| [[370]](https://www.erdosproblems.com/370) | 🟢 Steinerberger (2025) | ChatGPT, Aristotle | 24 Nov, 2025 | 
| [[418]](https://www.erdosproblems.com/418) | 🟢 Browkin and Schinzel (1995) | ChatGPT, Aristotle | 22 Nov, 2025 | 
| [[480]](https://www.erdosproblems.com/480) | 🟢 Chung and Graham (1984) | Aristotle | 28 Nov, 2025 | 
| [[481]](https://www.erdosproblems.com/481) | 🟢 Barreto (2025) | Claude, Aristotle | 1 Dec, 2025 | 🟢 Klarner (1982) 
| [[499]](https://www.erdosproblems.com/499) | 🟢 Marcus and Minc (1962) | Aristotle | 29 Nov, 2025 | 
| [[541]](https://www.erdosproblems.com/541) | 🟢 Grynkiewicz (2011) | ChatGPT, Aristotle | 30 Dec, 2025 | 🟢 Gao, Hamidoune, and Wang (2010) 
| [[613]](https://www.erdosproblems.com/613) | 🟢 Pikhurko (2001) | ChatGPT Pro | 4 Nov, 2025 | 
| [[645]](https://www.erdosproblems.com/645) | 🟢 Brown and Landman (1999) | ChatGPT, Aristotle| 23 Nov, 2025 | 
| [[659]](https://www.erdosproblems.com/659) | 🟢 Grayzel, Gemini (2026) | Aristotle| 14 Jan, 2025 | 
| [[678]](https://www.erdosproblems.com/678) | 🟢 Cambie (2025) | Aristotle| 7 Jan, 2026 | 
| [[698]](https://www.erdosproblems.com/698) | 🟢 Bergman (2011) | Aristotle| 16 Jan, 2026 | 
| [[707]](https://www.erdosproblems.com/707) | 🟢 Hall (1947) | ChatGPT | 23 Nov, 2025 | 🟢 Alexeev and Mixon (2025)
| [[845]](https://www.erdosproblems.com/845) | 🟢 van Doorn and Everts (2025) | Aristotle | 8 Jan, 2026 |
| [[897]](https://www.erdosproblems.com/897) | 🟢 Erdős and Wirsing (1975) | Aristotle| 27 Nov, 2025 | 
| [[958]](https://www.erdosproblems.com/958) | 🟢 Clemen, Dumitrescu, and Liu (2025) | Bytedance Seed AI4Math | 2025 | 
| [[967]](https://www.erdosproblems.com/967) | 🟢 Yip (2025) | Aristotle | 19 Dec, 2025 | 
| [[1000]](https://www.erdosproblems.com/1000) | 🟢 Haight | ChatGPT, Aristotle | 28 Dec, 2025 | 
| [[1007]](https://www.erdosproblems.com/1007) | 🟢 House (2013) | Aristotle | 19 Jan, 2026 | 
| [[1008]](https://www.erdosproblems.com/1008) | 🟢 Conlon, Fox and Sudakov (2014) | Aristotle | 17 Jan, 2026 | 
| [[1028]](https://www.erdosproblems.com/1028) | 🟢 Erdős (1963); Erdős and Spencer (1971) | Aristotle | 19 Jan, 2026 | 
| [[1034]](https://www.erdosproblems.com/1034) | 🟢 Ma-Tang (2025) | Aristotle | 4 Dec, 2025 | 
| [[1037]](https://www.erdosproblems.com/1037) | 🟢 Cambie, Chan, and Hunter (2025) | Aristotle | 19 Jan, 2026 | 
| [[1080]](https://www.erdosproblems.com/1080) | 🟢 De Caen and Székely (1992) | Aristotle | 28 Dec, 2025 |

For a general discussion of how such problems have been formalized by AI tools, see [this blog post of Boris Alexeev](https://xenaproject.wordpress.com/2025/12/05/formalization-of-erdos-problems/) from 5 December, 2025.

# 7. Human solutions with some secondary AI tool use

| Problem | Result | Date | AI tools used | Nature of tool use| 
| ------- | -------- | --- | -------------- | --- |
| [[69]](https://www.erdosproblems.com/69), [[248]](https://www.erdosproblems.com/248), [[946]](https://www.erdosproblems.com/946) | 🟢🟢🟡 Tao and Teravainen | 1 Dec, 2025 | ChatGPT | Numerics and image generation
| [[114]](https://www.erdosproblems.com/114) | 🟡 Tao | 13 Dec, 2025 | Gemini, AlphaEvolve | Initial numerics, code and image generation
| [[682]](https://www.erdosproblems.com/682) | 🟢 Gafni and Tao | 8 Aug, 2025 | ChatGPT | Initial code generation

# 8.  AI tools used to rewrite or confirm an existing argument
| Problem | AI tools used | Date | Previous argument |
| ------- | ------------- | ---- | ------ |
| [[281]](https://www.erdosproblems.com/281) | Gemini 3 Pro, ChatGPT 5.2 Pro| 17 Jan, 2026 | 🟢 Somani / GPT 5.2 Pro (2026)
| [[728]](https://www.erdosproblems.com/728) | Aristotle, ChatGPT | 5-7 Jan, 2026 | 🟢 Barreto / ChatGPT / Aristotle (2026)

# 9.  AI tools used to perform numerical exploration

| Problem | Date | AI tools used | Nature of tool use| 
| ------- | --- | -------------- | --- |
| [[271]](https://www.erdosproblems.com/271) | 11 Jan, 2026 | Unspecified | OEIS sequence generation
| [[860]](https://www.erdosproblems.com/860) | 16 Jan, 2026 | Claude Opus 4.5 | OEIS sequence location
| [[872]](https://www.erdosproblems.com/872) | 11 Jan, 2026 | ChatGPT | OEIS sequence generation


# 10. Pending assessment

| Problem | AI tools used | Date | Status |
| ------- | ------------- | ---- | ------ |
| None currently
