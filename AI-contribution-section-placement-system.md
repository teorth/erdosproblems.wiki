We divide [AI contributions](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) into three top-level categories:
* [Section 1](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems#1-solutions-to-erd%C5%91s-problems-where-ai-tools-played-a-primary-role) contains full, partial, or attempted solutions to Erdős problems in which AI tools played a primary role (beyond literature search).
* [Section 2](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems#2-secondary-contributions-by-ai-tools) contains contributions to Erdős problems in which AI tools played a secondary or supporting role in making progress, or which solved the problem through literature review.
* [Section 3](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems#3-pending-assessment) contains recent contributions that are currently undergoing assessment.

Section 2 results are subdivided further depending on whether the secondary assistance of AI came from literature search (Section 2(a)), autoformalization (Section 2(b)), code or image generation (Section 2(c)), rewriting (Section 2(d)), or numerical experiments (Section 2(e)).  

Section 1 results have been subdivided into four subsections 1(a), 1(b), 1(c), 1(d) in order to record additional "metadata" about the solution, including previously known or subsequently discovered literature, as well as input from human collaborators.  But this subsection placement is primarily for administrative data recording purposes and **should not be viewed as an assessment of how significant or impressive the AI-generated proof is**.  Currently, there are new and original AI-generated solutions to Erdős problems in all four subsections; and we have found empirically that problems that could be solved fully by AI without the benefit of prior literature or human interaction tend to be simpler and have shorter proofs than problems that required a combination of AI, human input, and past literature to solve.   For this and other reasons, **one should not treat the tables in this wiki as any sort of leaderboard.**

The precise placement algorithm of the subsections of Section 1 can be described as follows.
* If there was significant human input or guidance involved in the generation of the solution beyond providing an initial prompt, it will be placed in Section 1(d), regardless of the role played by literature.  (This section tends to contain the most interesting and nontrivial solutions, that often involve a complex combination of human insight, past literature, and AI assistance.)
* Otherwise, if there was relevant literature on the problem (or closely related problems) that was discovered *after* the proof was generated, it will be placed in Section 1(b).  (This includes cases where the AI-generated solution is significantly different in nature from the literature that was discovered, and does **not** automatically imply that the AI tool simply regurgitated an argument from the literature.)
* Otherwise, if there was relevant literature on the problem (or closely related problems) that was already recorded on the web page for the problem *before* the proof was generated, or provided directly to the AI tool, it will be placed as Section 1(c).  (This includes cases where the relevant literature was only a partial solution, a solution to a related problem, or not provided explicitly to the tool.  In many cases, the AI-generated solution is superior to past partial or full solutions in one or more aspects.)
* Finally, if no significant human input or guidance was involved beyond the initial prompt, and no relevant literature is known to exist, it is placed in Section 1(a). (But bear in mind that placement in this section may actually be an indication that this problem was both obscure and relatively easy to solve.)  
  * An exception is made for AI solutions that essentially consist of locating a paper solving (or nearly solving) the problem via pure literature review; these will be classified in Section 2(a) instead.  (But if an AI-generated solution involves both a literature review turning up a relevant prior result not previously known to the site, *and* utilizing that result in a nontrivial way to make further progress on the problem, it may be classified under *both* 1(a) and 2(a).)

As per [Disclaimer 10](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats), it is possible that the section placement of an AI-generated proof may be updated shortly after it is first recorded, if new information comes to light that requires a reclassification.

## AI uses not recorded on these pages

There are a number of minor uses of AI relating to an Erdős problem that will *not* be recorded on these pages.  These include using AI to

* make minor writing improvements (such as spelling or grammar fixes), which revise a document rather than completely rewrite it (as per Section 2(d)). 
* explain a relevant concept (without performing a detailed literature review, as per Section 2(a)).
* perform language translation, text extraction, or data reformatting.
* verify or critique the output of other AI-generated text.
* generate a non-scientific image (without performing accurate numerics, as per Section 2(c)).
* summarize a document or a prior discussion (without creating a broadly useful document at or close to professional writing standards, as per Section 2(d)).
* generate incomplete solutions that are still a work in progress.