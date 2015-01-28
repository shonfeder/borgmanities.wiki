## "Conceptualizer" | "Unequivocator" | Something better:

- Simple library of definitions for key terms.
- When a term word — or one of its morphological variants, or declared synonyms — is used used, the software will present the definitions in a side bar or pop-up.
- You can toggle the word with its definition or synonyms, so that you can verify that you are keeping the usage of the term consistent.
- It can test your working definition against dictionary definitions, so that you'll know precisely when the term should be qualified as custom jargon.
- Excerpts from the excerpt database can (of course) be cited as sources for the definition

## Detourned plagiarism checker

Repurposed to help with citation and to provide an "automated originality assistant" (that name should be read tongue in cheek, even though it's written with tongue firmly locked behind teeth...).

- For any sequence of words, `s`, and a given number, `n`, where `length of s >= n` and `r` such that `r = verbatimGoogleSearch s` where `r` is non-empty and `m >= n`
      - if `length s > m` then default to inserting a citation referencing the "oldest" match in `r`.  
      - If `length s =< m`, then prompt for choice between rewrite or citation.