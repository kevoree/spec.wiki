We should be able to check statically if connected Input and Output ports are communicating using the same format.

# Proposal
Jsons schema can be embeded in the model and used to validate the ports compatibility statically.

At runtime those information are ignored and if to incompatible ports are linked together the input ports are in charge to handle and discared the invalid datas.