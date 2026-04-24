This can be exciting. But if you are not a domain expert, you may easily get misled since AI systems can give incorrect statements and arguments. In particular, [disclaimers](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats) 2, 4, 6, 8, and 10 are relevant.

## Questions to ask yourself

* **Do I understand key ideas of the solution and how hypotheses are utilized to reach conclusions?** If you cannot communicate the main ideas of the proof to others without consulting the AI solution, this is a *red flag* that the solution may be incorrect.

* **Do I understand why this question was asked and the way hypotheses and conclusions were formulated?** Reading the original source papers of Erdős and other references mentioned on the Erdős problem page can provide context. Be aware that you could be solving a wrong version of the problem (see [disclaimer 4](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats#disclaimer-4)).

* **Have I performed literature review? How does this problem relate to other results and questions?** Lliterature review involves reading relevant papers, using web search tools such as [Google Scholar](https://scholar.google.com/) or bibliographic search engines such as [MathSciNet](https://mathscinet.ams.org/mathscinet/search.html) or [zbMath](https://zbmath.org/); doing forward and backward citation searches on key papers identified on Erdős problem page is an excellent place to start (see [disclaimer 2](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats#disclaimer-2)). Nowadays, AI deep research products, such as in ChatGPT or Gemini, are also worth using. If you are in contact with a domain expert, running your proposed solution past them for comments is highly recommended, provided you stay respectful of their time.

* **How does the solution method compare to the literature? What insights allowed this solution to succeed where previous methods failed?** Answers to previous questions will help you here; in contrast, being unable to answer this question is another *red flag*. Concretely, a proof that is suspiciously short, is suspiciously elementary, proves significantly more than the problem asks for, or does not fully utilize the hypotheses, could be solving a misstated or misformalized version of the problem.

## Best practices

* **Ask an AI system to critically evaluate your proof for correctness and whether it solves the problem in the spirit intended**. Note that it is important to ask for constructive criticism; current AI systems tend to exhibit *sycophancy*, aiming for flattering responses rather than critical ones.

* **Proposed solutions will be taken more seriously if written to professional standards**. You may find this [writing advice](https://terrytao.wordpress.com/advice-on-writing-papers/) useful. However, do note that writing produced with AI could be of less utility than comparable human writing (see [disclaimer 6](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats#disclaimer-6)).

* **If possible, try to generate a formal proof**. There are several systems available to formalize your solution in a language such as Lean; one can try the major LLMs or specialized systems such as Aristotle. Afterwards, one should verify the formal proof by following these [instructions](https://leanprover-community.github.io/did_you_prove_it.html) and these further [instructions](https://lean-lang.org/doc/reference/latest/ValidatingProofs/). Keep in mind there is still the possibility of exploits (see [disclaimer 8](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats#disclaimer-8)). Nevertheless, a valid Lean certificate will *significantly* increase the chance that your solution receives expert attention. Also, it is best if the *statement* of the result is formalized by a human or a third party rather than by the AI doing the proof, as the latter can lead to misformalization.

Once you have performed due diligence, you can announce your solution with relevant links and summaries to the Erdős problem page, where the community will evaluate the submission. Bear in mind the <a href="https://www.erdosproblems.com/forum/">comment policy</a> of the site when doing so.

## Additional tips

* **Erdős problems are not a competition**. The problems are simply a set of guideposts for deepening our understanding of mathematics; while some of them have turned out to be central to development of a field, they are not an objective in and of themselves. (Note that Erdős did offer cash prizes for a small number of problems; these are currently administered by [Steve Butler](https://sites.google.com/view/stevebutler) at the Combinatorics Foundation.) An overly competitive lens is detrimental to the collaborative spirit of modern mathematics and is generally discouraged.

* **Avoid rushing to announce your results**. It has happened many times that an AI proof of an Erdős problem was announced on social media once it received preliminary positive comments from the community, only to find a few days later that there was additional context that required a correction to the post. We recommend waiting a little for community assessment (see [disclaimer 10](https://github.com/teorth/erdosproblems/wiki/Disclaimers-and-caveats#disclaimer-10)).
