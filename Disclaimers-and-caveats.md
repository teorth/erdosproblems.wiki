One should interpret contributions listed on the [AI contributions page](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) with the following disclaimers in mind.

<a id="disclaimer-1"></a>
### 1. This page is not a benchmark.  

Erdős problems vary widely in difficulty, by several orders of magnitude, ranging from extremely difficult problems to low-hanging fruits. It is hard to tell in advance which category a given problem falls into. Moreover, a thorough literature review is not always available; see disclaimer 2. However, a problem only stated once in the literature with scant record of followup work may very well be of the second category. In particular, we advise against direct comparison of raw counts of problems solved by different methodologies, as this could be comparing apples to oranges.

<a id="disclaimer-2"></a>
### 2. Many problems on the site lack a thorough literature review. 

A designation of a problem as "open" is always provisional. It has happened many times that an AI system solved a problem listed as open, only to find that the problem was already solved in the literature; see section 1(b) of the [AI contributions page](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems). Note this does not automatically imply that the AI utilized the literature results to produce its solution.

On the other hand, AI systems, particularly deep research products, have been helpful in bridging the literature gap. These are recorded in section 2(a) of the [AI contributions page](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems).

<a id="disclaimer-3"></a>
### 3. Keep selection bias in mind when drawing conclusions about success rates of AI systems.  

The reporting of AI contributions on this page is most likely incomplete, in particular with regards to negative results.

<a id="disclaimer-4"></a>
### 4. In some cases, Erdős himself or the problem site stated the problem incorrectly.  

In these cases, the problem as literally stated might be easily solvable, perhaps on a technicality, but this likely was not the actual question Erdős intended.  Working out what Erdős intended may require some expertise in the subject.

Also bear in mind that the Erdős problems are not meant to be a precise test, benchmark, or competition; see disclaimer 1. Moreover, their interest is not in the literal solvability but rather in how they advance our understanding of mathematics; see disclaimer 6.

<a id="disclaimer-5"></a>
### 5. Absence of past progress may reflect obscurity rather than difficulty.

If an Erdős problem was posed $N$ years ago and was recently solved by an AI system, it may be tempting to read this as: "the problem resisted all human attempts at solution for $N$ years" in order to imply that the problem is difficult. Instead, it could very well be that the problem has received little attention from or is relatively unknown to mathematicians.

On the contrary, if there is substantial literature expending effort on partial results, without getting a clear path to a full solution, this is much stronger evidence of the problem's difficulty.

<a id="disclaimer-6"></a>
### 6. Contributions should be evaluated holistically.

Interest in a mathematical problem does not stem purely from their solution but also from lessons and insights that the work on these problems shed on related topics and how the problem fits into the broader context of its field.

Usually, connections to the rest of the subject are provided through remarks and comments as part of the writing process, which includes literature review. Nevertheless, a solution that is primarily discovered by AI may lack this penumbra of additional context. The final product may thus have less utility than usual even though it solves the problem. One should keep this in mind when evaluating AI contributions. See also disclaimer 11.

<a id="disclaimer-7"></a>
### 7. A solution to an Erdős problem does not automatically qualify as a publishable paper in a journal.

This is especially the case if the problem has no significant prior literature and the proof methods are minor modifications of existing techniques.

However, it sometimes is worth recording such a solution somewhere in literature. One way is to bundle many solutions as components of a larger paper which also makes other contributions such as a broader literature review, an exploration of strengths and weaknesses of known methods using such solutions as examples, and highlighting open problems that cannot be solved by these methods.

<a id="disclaimer-8"></a>
### 8. We encourage formalizations of AI proofs in a formal language such as Lean.

This increases confidence in the argument and can incentivize experts to invest time into examining the argument. But note that there are still possible exploits here. See <a href="https://leanprover-community.github.io/did_you_prove_it.html">this Lean guide</a> as a starting point.

Some common risks are: 1) introduction of unproved axioms; 2) misformalization of the problem statement. If the formal proof is suspiciously short, is suspiciously long, or looks suspiciously trivial, there may be reason to look into it further.

<a id="disclaimer-9"></a>
### 9. This wiki is only a superficial reference and is not a definitive verdict or assessment.

The data in these tables is only a summary of some aspects of the AI contributions being recorded, organized in a systematic fashion. The nature of each contribution itself contains additional nuances and details. For a fuller picture if desired, we recommend visiting the linked page on the Erdős problem site.

<a id="disclaimer-10"></a>
### 10. The information provided on this page is provisional rather than final.

The status of AI contributions is always subject to revision as new information comes in. This could be, for instance, discovery of relevant literature, error found in the argument, or change in problem formulation.

<a id="disclaimer-11"></a>
### 11. Problem solving is only one component of mathematical research.

The Erdős problem site and this wiki are focused on the problems of Erdős. The solving of mathematical problems is an important component of mathematical research, and it is one which is relatively easy to quantify: as long as problems and arguments are unambiguous and clear, one can check whether a proposed argument solves a problem. This makes problem solving an attractive goal for experimentation with AI systems, as it provides objective criteria for improvements.

Such focus on problem solving may give the impression that this is the *only*, or at least primary, activity that mathematicians consider important in research. This is not the case. The complementary activity of *theory building* - construction of frameworks that naturally encapsulate mathematical phenomena - is no less essential but could be harder to quantify. In this regard, we recommend reading Thurston's "[On proof and progress in mathematics](https://arxiv.org/abs/math/9404236)" and Timothy Gowers' "[The two cultures of mathematics](https://www.dpmms.cam.ac.uk/~wtg10/2cultures.pdf)". Other activities include exposition, teaching, curating literature, building communities, developing software and databases, and administration such as in journals, conferences, departments, and institutes.

Therefore one should refrain from drawing conclusions about the mathematical community as a whole just from a site devoted to a small subset of mathematical problems.