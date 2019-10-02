Tokenizer can match text against multiple templates, and use the template that is the best match to extract content.  The best matching template is chosen using the following parameters:

* Template Tags
* Template Hints
* Number of tokens extracted from the text

## Template Tags

Template tags are defined in the template.  A template can contain one or more tags.  Code calling the TokenMatcher object can supply a list of tags that any matching template must contain before a match can be considered.

## Template Hints

Template hints are defined in the template.  A template can contain on or more hints, and these can be defined as either being optional or required.


## Tokens Extracted