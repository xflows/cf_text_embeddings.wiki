# Usage

[[/images/clowdflows_workflow.png |ClowdFlows Text Embeddings Workflow]]

## Document Acquisition

To load a file as an Annotated Document Corpus, each document in a file should be in a new line.
If your goal is classification, each document should have a category marked with an exclamation mark (!) and separated from the text by a tab sign.

Example of two documents and two categories (positive and negative):
```
!positive\tThis is the text of document 1.
!negative\tThis is the text of document 2.
```

Connect the widgets as shown on the image below.

[[/images/document_acquisition.png |Document Acquisition]]

In Load Document Corpus widget mark First words in a line (after optional title) with preceding exclamation (!) present labels. 

[[/images/load_document_corpus.png |Load Document Corpus]]

## Document Tokenization
Documents need to be tokenized to words to calculate word embeddings.

Connect the Simple Tokenizer with Tokenizer Hub as shown below:

[[/images/tokenization.png |Tokenization]]


To split the document to words, select the Space Tokenizer.
[[/images/simple_tokenizer.png | Simple Tokenizer]]

Tokenizer Hub takes the TextBlock and it applies a tokenizer to produce annotations (Token in this example).

[[/images/tokenizer_hub.png |Tokenizer Hub]]

Sentence based text embeddings require sentence annotations. 
Instead of Simple Tokenizer use Punkt Sentence Tokenizer and instead of Token type Sentence in Annotation to be produced.

Document based text embeddings use TextBlock annotation which comes with Annotated Document Corpus by default, 
so tokenization is not necessary.

## Calculate Text Embeddings

## Document Classification
