## Sentence splitters, tokenizers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc sentence splitter | Java | Uses MorphAdorner  | - | Done: MagyarlancSentenceSplitter, MagyarlancSplitterTokenizer
Magyarlánc tokenizer | Java | Uses MorphAdorner | - | Done: MagyarlancTokenizer, MagyarlancSplitterTokenizer
Huntoken sentence splitter and tokenizer | Flex, C, shell script (Linux) | Latin-2 charset only | JNI via SWIG; will be OS-dependent  | C API in progress; Linux; OS X, Windows???
Qtoken sentence splitter and tokenizer | Quex, C++ | Faster than Huntoken/Flex; Unicode supported | JNI via SWIG | tool still under development

## PoS taggers, morphological analyzers, lemmatizers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc sentence Splitter | Java | Uses MorphAdorner  | - | Done: MagyarlancSentenceSplitter, MagyarlancSplitterTokenizer
## NER taggers, other taggers


## Parsers

Tool | Original Platform | Notes | Integration Detail | Integration Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc dependency parser | Java | Uses Malt Parser?; uses MSD morph. codes; trained on Szeged Treebank 2.0(?) | - | TODO