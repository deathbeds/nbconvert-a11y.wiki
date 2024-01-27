not every notebook document has the same veracity. 
notebook's _MAY_ carry execution state with them that provide information to consumer's about the quality of computational content.

the lowest potential of a notebook has no executed cells. all of the [cell execution counts] are `None`. in this state, effectively the notebook is a markdown document encoded in data structured. unexecuted code blocks default to monospace text representations and may add syntax highlighting (that is ideally accessible).

executed cells indicate that the document is stateful. there are varying states of an executed notebook document. in the context of the notebook as a form, they are:

* ordered execution
* partial execution

  partial execution state means some of the code cells have been executed. in effect, this creates a partially completed composite form.

* out-of-order/unordered execution

it is important to identify the state of notebook or cell. anytime these states can be visually inferred they must be audibly announced. it may take significantly longer for an assistive tech user that they are observing a notebook that may have hidden state.