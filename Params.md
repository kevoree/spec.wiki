# Definition of a param field
A param field is a which accept the injection of a model defined value during deploy unit instanciation time.

It could defined a default value, if this value is required and a set of data constraints.

# Definition by annotations
**Param** : The field is a component's parameter.

Shoud be enougth to define that presence of a parameter.


# Constraints Definition
Big ideas : 
 * Replacing the **Param** annotation by specific annotations e.g. @IntegerParam(min=1,max=10) or @StringParam(default="hello")...
 * Adding contextual independent annotations next to the **Param** e.g. @Required, @Default("12"), @IntegerConstraints(min=10, max=12)... (close to http://beanvalidation.org/1.1/).
 * Embedding the constraints as parameters of the **Param** annotation eg @Param(constraints={@Required, @IntegerConstraints(min=1,max=100))

# Enforced constraints : 
 * Required
 * DefaultValue
 * ...