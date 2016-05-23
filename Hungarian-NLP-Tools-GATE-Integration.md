## Sentence splitters, tokenizers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc sentence splitter (HunSplitter) | Java | Uses MorphAdorner  | - | **Done** (MagyarlancSentenceSplitter, MagyarlancSplitterTokenizer)
Magyarlánc tokenizer (HunSplitter) | Java | Uses MorphAdorner | - | **Done** (MagyarlancTokenizer, MagyarlancSplitterTokenizer -- _this is more efficient if both sentence splitting and tokenization are needed compared to using MagyarlancSentenceSplitter + MagyarlancTokenizer in a pipeline_)
Huntoken sentence splitter and tokenizer | Flex, C, shell script (Linux) | Latin-2 charset only | JNI via SWIG; will be OS-dependent  | C API in progress; Linux; OS X, Windows???
Qtoken sentence splitter and tokenizer | Quex, C++ | Faster than Huntoken/Flex; Unicode supported | JNI via SWIG | **Done** (QunTokenCommandLine) - **TODO**: update quntoken binary as new versions become available!

## PoS taggers, morphological analyzers, lemmatizers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
HFST morphological analyzer | Java | - | - | **Done** (HFSTMorphJava)
Magyarlánc PoS tagger and lemmatizer (SzteMaxentTagger) | Java | Uses Stanford POS tagger, uses all possible tags from morph. analyzer for unknown words; outputs MSD codes (converted from KR codes) | - | **Done** (MagyarlancPOSTaggerLemmatizer)
Magyarlánc morphological analyzer and guesser | Java | produces list of "lemma@msd" strings | - | **Done** (MagyarlancMSDMorphAnalyzer)
Magyarlánc morphological analyzer (KR) | Java | produces list of "$lemma/KR" strings | - | **Done** (MagyarlancKRMorphAnalyzer)
Hunmorph morphological analyzer | OCaML, C | uses KR morph. codes | JNI, API ready? | **Done** (command-line)
Hunpos PoS tagger | OCaML, C | uses KR morph. codes | JNI, API ready? | **Done** (command-line)
PurePos for Java PoS tagger | Java | uses Humor codes?; includes guesser? | - | TODO
PurePos for Python3 PoS tagger | Python3 | uses Humor codes?; includes guesser? | Jython? | TODO
Choosana lemma/analysis disambiguator | Python3 | Selects lemma & ana from Hunpos + Hunmorph output | Jyhton?; Reimplement in Java/Scala? | TODO

## Other taggers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Huntag | Python2 | Uses SVMlib?; models for NER, NP-chunking (Latin-2 charset!) | Jython or command line | ?
Huntag3 | Python3 | Uses ? | Jython or command line | **Done** (command-line) w/ NER and NP chunking models

## Parsers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc dependency parser | Java | Uses Bohnet Parser; uses MSD morph. codes; trained on Szeged Treebank 2.0(?) | - | **Done** (MagyarlancDependencyParser)
