## Definition of a param field
A param field is the representation of a TypeDefinition Dictionary Attribute.  
It can define:
 * a default value
 * its requireness
 * data constraints


## Constraints : 
 * Required (any type)
 * Min (numerical types)
 * Max (numerical types)
 * Pattern (string)
 * ...

## Graphical advises
The model conceptor can improve the readability and ergonomy of the editor by specifying graphical advises to the editor in the model.

For example : 
  * TextLines(nbr=N)
  * HighlightedTextEditor (kevscript,java,javascript,groovy...).
  * RichTextEditor (http://quilljs.com/)
  * ...


## Definition by annotations
**@Param** : the field must be considered as a Dictionary Attribute



## Constraints Definition
> This is still subject to discussion


 * Replacing the **@Param** annotation by specific annotations such as:
   * `@IntParam(min=1, max=10)`
   * `@StringParam(multiline=true)`
   * etc
 * Adding contextual independent annotations ([inspired by this](http://beanvalidation.org/1.1/)) to **@Param** such as:
   *  `@Required`
   *  `@IntConstraint(min=10, max=12)`
   *  `@StringConstraint(multiline=true)`
   *  etc
 * Embedding the constraints as parameters of the **@Param** annotation such as:
   *  `@Param(constraints={ @Required, @IntConstraint(min=1, max=100) })`