One should interpret the contributions listed on the [AI contributions page](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) with the following caveats in mind.

## 1. One should not view this page as representing any sort of finely calibrated benchmark.  

Erdős problems vary widely in difficulty (by several orders of magnitude), with a core of very interesting, but extremely difficult problems at one end of the spectrum, and a "long tail" of under-explored problems at the other, many of which are "low hanging fruit" that are very suitable for being attacked by current AI tools.  Unfortunately, it is hard to tell in advance which category a given problem falls into, short of an expert literature review.  (However, if an Erdős problem is only stated once in the liOne should interpret the contributions listed on the [AI contributions page](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) with the following caveats in mind.

<a id="disclaimer-1"></a>
## 1. One should not view this page as representing any sort of finely calibrated benchmark.  

Erdős problems vary widely in difficulty (by several orders of magnitude), with a core of very interesting, but extremely difficult problems at one end of the spectrum, and a "long tail" of under-explored problems at the other, many of which are "low hanging fruit" that are very suitable for being attacked by current AI tools.  Unfortunately, it is hard to tell in advance which category a given problem falls into, short of an expert literature review.  (However, if an Erdős problem is only stated once in the literature, and there is scant record of any followup work on the problem, this suggests that the problem may be of the second category.)  In particular, I would advise against direct comparison of raw counts of problems solved by one methodology or another, as this may not be an apples-to-apples comparison.   

<a id="disclaimer-2"></a>
## 2. Many of the problems on the site currently lack a thorough literature review. 

In the absence of such a review, any designation of a problem as "open" should be viewed as provisional.  In particular, it has already happened multiple times that an AI tool has managed to solve a problem listed as open on the site, only to find shortly afterwards that the problem was in fact solved in the literature (though sometimes by a slightly different method); see Section 1(b) below. But this does not automatically imply that the AI somehow utilized the literature results to produce its own solution; it may instead be an indication that the problem was sufficiently low in difficulty that it was within reach of both the human literature and (independently) the AI tools.

<a id="disclaimer-3"></a>
## 3. One should keep selection bias in mind before drawing any conclusions about the success rate of these tools.  

The reporting of these AI tools on this page is highly incomplete, particularly with regards to negative results.  

<a id="disclaimer-4"></a>
## 4. In a few cases, Erdős (or the problem web site) stated the problem incorrectly.  

In such cases, the problem as literally stated might be solvable on a technicality, even though this was not the actual question Erdős intended to ask.  Working out what Erdős actually intended in such cases requires a somewhat subjective contextual analysis guided by expertise in the subject.

<a id="disclaimer-5"></a>
## 5. Absence of any past progress may be a reflection of the obscurity of the problem rather than of its difficulty.

If an Erdős problem was first posed $N$ years ago, and was recently solved by an AI tool, it may be misleading to make announcements such as "this problem resisted all human efforts at proof for $N$ years" in order to imply that the problem is particularly difficult.  Such an announcement may be technically true, especially if a comprehensive literature review turns up no significant prior literature on the problem, but it is also possible that this particular question received very little attention from human mathematicians during this time period.  (If on the other hand there is substantial literature expending significant effort on establishing partial results, without generating a clear path to a full solution, this is more convincing evidence of difficulty than mere absence of literature.) 

<a id="disclaimer-six"></a>
## 6. Contributions to Erdős problems should be evaluated holistically.  

The mathematical interest in these problems does not stem purely from their solution, but also on what insights and lessons the work on these problems sheds on related topics, and how the problem fits into the broader context of the field.  When a solution is human-generated, such additional connections to the rest of the subject tend to be provided organically through the remarks and comments generated in the writing process (which often includes a literature review step).  However, when a solution is primarily AI-generated, this useful penumbra of additional context may be largely absent, rendering the final product of less mathematical utility even if it does technically solve the stated problem.  Thus, one should take into account the extent to which the results have been integrated into the existing web of knowledge around the problem, in addition to whether the problem itself was solved.

<a id="disclaimer-7"></a>
## 7. Not every solution to an open Erdős problem would automatically qualify as a publishable paper in a reputable math journal.  

This is especially the case if the problem has not attracted significant prior literature, and the proof techniques ended up being minor modifications of existing methods.  However, even when the problem solved was obscure and the proof was routine, it is still worth having the solution recorded somewhere in the published literature; the usual solution in such situations is to bundle such solutions as components of a larger paper which makes additional contributions such as a broader literature review, an exploration of the strengths and weaknesses of known methods (using such solutions as examples), and highlighting the open problems that continue to lie out of reach of these methods.

<a id="disclaimer-8"></a>
## 8. It is considered good practice to formalize AI-generated proofs in a proof assistant language such as Lean.  

This significantly increases confidence in the argument and can encourage more experts to invest time into reading the proof. However, there are still "exploits" available in such guarantees, for instance if the formal proof introduces additional axioms, or if there is a misformalization of the problem statement that may exploit some quirk of the math library or syntax used in the formalization.  An AI-generated formal proof that is suspiciously short and elementary (or suspiciously verbose and trivial) is particularly subject to this issue, particularly in the hands of a user without extensive experience formalizing proofs by hand.

<a id="disclaimer-9"></a>
## 9. One should view this wiki as reference to allow one to begin the complex process of assessing the full ramifications of an AI-assisted contribution, rather than a definitive verdict on that assessment.

The data in these tables is only a summary of some of the aspects of the AI contribution being recorded, in order to organize such data in a systematic fashion.  However, the nature of each contribution often contains additional nuances and details beyond the information recorded here.  For a fuller picture of each contribution, I recommend visiting the linked page on the Erdős problem web site, and reading both the status page and the forum comments carefully.

<a id="disclaimer-10"></a>
## 10. If the result was only obtained in the last few days, the information provided on this site should be regarded as fluid and provisional, rather than definitive and final.   

The status of AI contributions as recorded on this wiki is subject to revision as new information comes in, for instance regarding the discovery of relevant past literature, or errors found in the AI-generated argument, the formulation of the Erdős problem, or in previous published or unpublished work on the problem.  This status tends to stabilize, but only after a few days of the result being reported.  
terature, and there is scant record of any followup work on the problem, this suggests that the problem may be of the second category.)  In particular, I would advise against direct comparison of raw counts of problems solved by one methodology or another, as this may not be an apples-to-apples comparison.   

## 2. Many of the problems on the site currently lack a thorough literature review. 

In the absence of such a review, any designation of a problem as "open" should be viewed as provisional.  In particular, it has already happened multiple times that an AI tool has managed to solve a problem listed as open on the site, only to find shortly afterwards that the problem was in fact solved in the literature (though sometimes by a slightly different method); see Section 1(b) below. But this does not automatically imply that the AI somehow utilized the literature results to produce its own solution; it may instead be an indication that the problem was sufficiently low in difficulty that it was within reach of both the human literature and (independently) the AI tools.

## 3. One should keep selection bias in mind before drawing any conclusions about the success rate of these tools.  

The reporting of these AI tools on this page is highly incomplete, particularly with regards to negative results.  

## 4. In a few cases, Erdős (or the problem web site) stated the problem incorrectly.  

In such cases, the problem as literally stated might be solvable on a technicality, even though this was not the actual question Erdős intended to ask.  Working out what Erdős actually intended in such cases requires a somewhat subjective contextual analysis guided by expertise in the subject.

## 5. Absence of any past progress may be a reflection of the obscurity of the problem rather than of its difficulty.

If an Erdős problem was first posed $N$ years ago, and was recently solved by an AI tool, it may be misleading to make announcements such as "this problem resisted all human efforts at proof for $N$ years" in order to imply that the problem is particularly difficult.  Such an announcement may be technically true, especially if a comprehensive literature review turns up no significant prior literature on the problem, but it is also possible that this particular question received very little attention from human mathematicians during this time period.  (If on the other hand there is substantial literature expending significant effort on establishing partial results, without generating a clear path to a full solution, this is more convincing evidence of difficulty than mere absence of literature.) 

## 6. Contributions to Erdős problems should be evaluated holistically.  

The mathematical interest in these problems does not stem purely from their solution, but also on what insights and lessons the work on these problems sheds on related topics, and how the problem fits into the broader context of the field.  When a solution is human-generated, such additional connections to the rest of the subject tend to be provided organically through the remarks and comments generated in the writing process (which often includes a literature review step).  However, when a solution is primarily AI-generated, this useful penumbra of additional context may be largely absent, rendering the final product of less mathematical utility even if it does technically solve the stated problem.  Thus, one should take into account the extent to which the results have been integrated into the existing web of knowledge around the problem, in addition to whether the problem itself was solved.

## 7. Not every solution to an open Erdős problem would automatically qualify as a publishable paper in a reputable math journal.  

This is especially the case if the problem has not attracted significant prior literature, and the proof techniques ended up being minor modifications of existing methods.  However, even when the problem solved was obscure and the proof was routine, it is still worth having the solution recorded somewhere in the published literature; the usual solution in such situations is to bundle such solutions as components of a larger paper which makes additional contributions such as a broader literature review, an exploration of the strengths and weaknesses of known methods (using such solutions as examples), and highlighting the open problems that continue to lie out of reach of these methods.

## 8. It is considered good practice to formalize AI-generated proofs in a proof assistant language such as Lean.  

This significantly increases confidence in the argument and can encourage more experts to invest time into reading the proof. However, there are still "exploits" available in such guarantees, for instance if the formal proof introduces additional axioms, or if there is a misformalization of the problem statement that may exploit some quirk of the math library or syntax used in the formalization.  An AI-generated formal proof that is suspiciously short and elementary (or suspiciously verbose and trivial) is particularly subject to this issue, particularly in the hands of a user without extensive experience formalizing proofs by hand.

## 9. One should view this wiki as reference to allow one to begin the complex process of assessing the full ramifications of an AI-assisted contribution, rather than a definitive verdict on that assessment.

The data in these tables is only a summary of some of the aspects of the AI contribution being recorded, in order to organize such data in a systematic fashion.  However, the nature of each contribution often contains additional nuances and details beyond the information recorded here.  For a fuller picture of each contribution, I recommend visiting the linked page on the Erdős problem web site, and reading both the status page and the forum comments carefully.

## 10. If the result was only obtained in the last few days, the information provided on this site should be regarded as fluid and provisional, rather than definitive and final.   

The status of AI contributions as recorded on this wiki is subject to revision as new information comes in, for instance regarding the discovery of relevant past literature, or errors found in the AI-generated argument, the formulation of the Erdős problem, or in previous published or unpublished work on the problem.  This status tends to stabilize, but only after a few days of the result being reported.  
