# Somali Corpus Tag Specification
## Namespace Lexicon - 1 December 2022 - First beta release
Class: somcorpus:lexicon
[Document](http://localhost/corpus/somcorpus/0.1/Document) - a document for transfer of subset of Somali Corpus Lexicon
>→[word](http://localhost/corpus/somcorpus/0.1/word) - a single word lexical entry to the corpus dictionary - 1:n
>>→[lexicalEntry](http://localhost/corpus/somcorpus/0.1/lexicalEntry) - an entry to the corpus dictionary - 1:n
>>>→[canonicalForm](http://localhost/corpus/somcorpus/0.1/canonicalForm) - the official writing form in Somali - 1:1<br/>
>>>→[partOfSpeech](http://localhost/corpus/somcorpus/0.1/partOfSpeech) - parts of speech typology - 1:1<br/>
>>>→[defintions](http://localhost/corpus/somcorpus/0.1/defintions) - block of dictionary meanings for the entry - 1:n<br/>
>>>>→[defintion](http://localhost/corpus/somcorpus/0.1/defintion) - traditional monolingual dictionary definition that explain the meaning of the entry - 1:1

>>>→[lexicalForm](http://localhost/corpus/somcorpus/0.1/lexicalForm) - 1:n<br/>
>>>→[writtenForm](http://localhost/corpus/somcorpus/0.1/writtenForm) - 0:n<br/>
>>>→[isSenseOf](http://localhost/corpus/somcorpus/0.1/isSenseOf) - 0:n<br/>
>>>→[isLexicalizedSenseOf](http://localhost/corpus/somcorpus/0.1/isLexicalizedSenseOf) - 0:n<br/>
>>>→[multiwordExpression](http://localhost/corpus/somcorpus/0.1/multiwordExpression) - in case the word forms multiword expression - 0:n<br/>
>>>→[isLoan](http://localhost/corpus/somcorpus/0.1/isLoan%3E) - T or F - in case the word is loaned from other language<br/>
>>>>→[loanedFrom](http://localhost/corpus/somcorpus/0.1/loanedFrom) - language from which the word is loaned - 1:1<br/>
>>>>→[loanedWord](http://localhost/corpus/somcorpus/0.1/loanedWord) - the original word in the from language - 1:1<br/>

>>>→[etymology](http://localhost/corpus/somcorpus/0.1/etymology) - word etymology - 0:1<br/>
>>>→[synonym](http://localhost/corpus/somcorpus/0.1/synonym) - word synonymous 0:n<br/>
>>>→[otherForm](http://localhost/corpus/somcorpus/0.1/otherForm) - other form of writing the word 0:n<br/>
>>>→[isTypeOf](http://localhost/corpus/somcorpus/0.1/isTypeOf) - if it is part of bigger class - 0:n<br/>
>>>→[modifiedBy](http://localhost/corpus/somcorpus/0.1/modifiedBy) - used for collocations 0:n<br/>
>>>→[modifies](http://localhost/corpus/somcorpus/0.1/modifies) - used for collocations - 0:n<br/>
>>>→[evokes](http://localhost/corpus/somcorpus/0.1/evokes) - used for concordance - 0:n<br/>
>>>→[isEvokedBy](http://localhost/corpus/somcorpus/0.1/isEvokedBy) - used for concordance - 0:n<br/>
>>>→[corpusFreq](http://localhost/corpus/somcorpus/0.1/corpusFreq) - corpus use frequency rank - 1:0<br/>
>>>→[translations](http://localhost/corpus/somcorpus/0.1/translationForm) - the lexical entry in other languages - 0:n<br/>
>>>>→[translationForm](http://localhost/corpus/somcorpus/0.1/translationForm) - translation to specific language - 1:1<br/>

