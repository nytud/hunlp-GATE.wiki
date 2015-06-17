# Flex notes

* Flex on github: https://github.com/westes/flex
* Flex manual: http://flex.sourceforge.net/manual/
* Making Flex reentrant scanners:
  * http://www.lemoda.net/c/reentrant-parser/
  * http://benlynn.blogspot.hu/2013/12/reentrant-parsers-with-flex-and-bison.html
  * http://stackoverflow.com/questions/2634998/writing-re-entrant-lexer-with-flex
* Using multiple Flex scanners:
  * -P option to flex: http://dinosaur.compilertools.net/flex/flex_17.html
  * using -P: http://www.unix.com/programming/32363-multiple-scanners-same-input-file-using-lex-flex.html
  * using multiple C++ scanners: https://github.com/brendano/flex-for-morpha/tree/master/tests/test-c%2B%2B-multiple-scanners
* Setting output of flex (yyout, yyset_out):
  * http://stackoverflow.com/questions/16995864/how-to-redirect-yyout-to-char-buffer-in-gnu-flex
  * http://stackoverflow.com/questions/7744508/retrieving-the-results-of-a-reentrant-lexing-without-file-i-o
  * Use snprintf() inside the lexer/scanner actions:
    * http://www.cplusplus.com/reference/cstdio/snprintf/
  * Redirect stdout to a buffer using freopen and setbuf
    * http://stackoverflow.com/questions/14428406/redirect-output-from-stdout-to-a-string
    * http://www.cplusplus.com/reference/cstdio/freopen/?kw=freopen
    * http://www.cplusplus.com/reference/cstdio/setbuf/?kw=setbuf
  * Use string stream (only GNU C?) + fprintf() in actions:
    * http://www.delorie.com/gnu/docs/glibc/libc_228.html
    * http://www.gnu.org/software/libc/manual/html_node/String-Streams.html
  * Use a pipe(?)
    * http://stackoverflow.com/questions/955962/how-to-buffer-stdout-in-memory-and-write-it-from-a-dedicated-thread
