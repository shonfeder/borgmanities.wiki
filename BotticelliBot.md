[@BotticelliBot](https://twitter.com/BotticelliBot) is a nascent humanist twitter bot.  It is a 95% Haskell-5% Python blend. At the moment its activity is limited to assembling strings reminiscent of academic (humanities) paper titles. It gathers its material from fragments of WordNet definitions (via [WordsApi](https://www.wordsapi.com/)) and the murmuring of Twitter. It Tweets autonomously twice a day.

BotticelliBot ran uncurated and uncorrected between February 11th and March 18th, 2015, at which point it was exceeding its quota of free requests to WordsApi. It is currently paused while we work out a new solution for its database needs. 

## Features:

### Humanities Paper Title Generator ###

#### The basic algorithm:

1. Select a hashtag,`randHashtag`, from a curated list of hashtags.
1. Search Twitter for `randHashtag`.
1. Select a the first noun, `seedNoun`, from the results of (2).
1. Quary WordsApi for `definitions` of the `seedNoun`.
1. If `definitions` contains other multiple usages that are nouns, and those have at least one sub- or super-type relation, then proceed; or else back to (1).
1. Select the first definition, `d1` from, `definitions`.
1. Select a random super- or sub-type, `typeVariant`, from the rest of `definitions`.
1. Select a rand preposition, `randPrep`, form a curated list of prepositions.
1. Search twitter for the exact phrase, `searchTerm` formed by `typeVariant` ++ " " ++ `randPrep`.
1. Select the words following `searchTerm`, up to and including the first noun. This is referred to as the `complement`.
1. Check the `compliment` against a list of racist, misogynistic, or otherwise vile terms. If it is free of all terms on the list, proceed; or else, go back to (1).  
1. Form `title` thus; `d1 ++ ": " ++ typeVariant ++ randPrep ++ complement` (with some cleaning and formating).
1. if the number of characters in `title` < 141, then tweet `title`, or else go back to (1)

#### Initial alogrithm sketch by [@KitLiterate](https://github.com/KitLiterate):

1. pick the first noun (`seedNoun`) that occurs in the most recent tweet in a set of `hashtags` we prepopulate
2. run it through the "has types" of the Words API
3. pick the second noun in that list—that is the anchor noun (`typeVariant`)
4. run the original/ 1st noun through API definitions
5. the first definition prior to any punctuation is the pre-colon phrase (`d1`).
6. the anchor noun is then pluralized / has "the" place in front of it
7. anchor noun is the first word after the colon
8. randomly select a preposition (`randPrep`)
9. place preposition after anchor word
10. search Twitter with search terms: [preposition selected in step 8] + first noun from step 1
11. take first noun (`compliment`)

...

##### Elaboration:

Title schematic:

```
[d1] : [typeVariant] [randPrep] [complement]
```

where

- `d1`          = the first clause prior to any punctuation or disjunction from the first definition of `seedNoun`
- `typeVariant` = a random element from hasType or typeof in the second definition of `seedNoun`
- `randPrep`    = random preposition
- `complement`  = noun phrase following the first tweet returned by
  searching "[randPrep] [seedNoun]"

hard coded resources:

- `hashtags`     = curated list of hashtag terms -> `randHashtag`
- `prepositions` = curated list of prepositions  -> `randPrep`

input resources:

- twitter search of `randHashtag`           -> `seedNoun`
- wordsapi search of `seedNoun`             -> `definitions`
- twitter search of `seedNoun` + `randPrep` -> `complement`


Self-awareness:

- Maintain list of past seed nouns, lest it repeat itself.
- List of censured terms, lest it be an evil POS.

##### Examples:

##### 1

* `seedNoun`    = "brick"
* `typeVariant` = "firebrick"
* `d1`          = "a good fellow"
* `randPrep`    = "in"
* `compliment`  = "the Mail"

result: "A Good Fellow: the Firebrick in the Mail"

##### 2

* `randHashtag` = "#oppression"
* `seedNoun`    = "membership"
* `typeVariant` = "relationship"
* `d1`          = "the body of members of an organization"
* `randPrep`    = "through"
* `compliment`  = "our health care"

result: "The Body of Members of an Organization: Relationships Through
Our Health Care"

---

## Feature Ideas

### Research Topic Generator ###

e.g.: "post-augmentationism", "neo-retrofuturism", "generative humanism"

### Academic Journal Name Generator ###

### Current Research Updates ###

e.g.: 

- "I'm starting to become interested in [generated research topic]", ""
- "[generated title] is being prepped for publication!"

## Resources to keep in mind

- http://developer.wordnik.com/
