## Sentence splitters, tokenizers

Tool | Original Platform | Notes | Integration Detail | Status
---- | ----------------- | --------------- | ------------------ | ------
Magyarlánc Sentence Splitter | Java | Uses MorphAdorner  | - | Done: MagyarlancSentenceSplitter
Magyarlánc Tokenizer | Java | Uses MorphAdorner | - | Done: MagyarlancTokenizer
Magyarlánc Sentence Splitter And Tokenizer | Java | - | More efficient than splitter and tokenizer after each other | Done: MagyarlancSplitterTokenizer
Huntoken sentence splitter and tokenizer | Flex, C, shell script (Linux) | Latin-2 charset only | JNI via SWIG; will be OS-dependent  | C API in progress; Linux; OS X, Windows???
Qtoken | Quex, C++ | Faster than Huntoken/Flex; Unicode supported | JNI via SWIG | still under development



## PoS taggers, morphological analyzers, lemmatizers

## Parsers