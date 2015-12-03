# Definition of a param field
A param field is the representation of a TypeDefinition Dictionary Attribute.
A param can define:
 * a default value
 * its requireness
 * data constraints

# Definition by annotations
**@Param** : the field must be considered as a Dictionary Attribute

> This is the only "mandatory" annotation


# Constraints Definition
Big ideas : 
 * Replacing the **Param** annotation by specific annotations e.g. @IntegerParam(min=1,max=10) or @StringParam(default="hello")...
 * Adding contextual independent annotations next to the **Param** e.g. @Required, @Default("12"), @IntegerConstraints(min=10, max=12)... (close to http://beanvalidation.org/1.1/).
 * Embedding the constraints as parameters of the **Param** annotation eg @Param(constraints={@Required, @IntegerConstraints(min=1,max=100))

# Enforced constraints : 
 * Required
 * DefaultValue
 * ...