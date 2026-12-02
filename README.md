# Markov Text Generator

## Summary
Implemented an n-gram language model in Python that extends a seed sentence using corpus-derived next-token frequencies, backoff, and optional stochastic sampling.

## Methodology
- Match the most recent n−1 tokens against the tokenized corpus and count candidate next tokens.
- Back off to shorter contexts when no matches exist, ultimately using unigram frequencies.
- Choose the most frequent candidate with alphabetical tie-breaking, or sample using frequency-based weights.
- Stop after sentence-ending punctuation or at a total length of 10 tokens.

The backoff factor is 0.4. Within a single selected context order, multiplying every sampling weight by the same factor does not change the normalized distribution.

## Example
The documented trigram example using Jane Austen's *Sense and Sensibility* extends `she was not` to `she was not in the world , and the two`.

## Repository structure
- `mtg.py`: generator implementation
- `test_mtg.py`: tests
- `test_examples.csv`: example cases
- `requirements.txt`, `Makefile`: dependencies and development utilities

## Limitations
The generator uses local context rather than semantic understanding. It may produce awkward punctuation or incomplete sentences, and does not implement advanced smoothing.

## Technologies
Python, NLTK, n-gram language modeling.
