Welcome to the angular2-flux-example wiki!

Testing in angular2

The obvious tool of choice here is karma js with jasmine (enforced by the angular2/testing module, and also angular2 internal tests.

The key concept which we apply in all test is to stub / spy on all external dependencies and the methods called within the unit itself. 

A small exception would be static methods from generic libraries e.g. Array.forEach, underscorejs etc, which do not hold state. 

In such cases they could be either stubbed e.g. to simplify the result or mock the behaviour of them.
Angular provides a great way to do so easily with the dependency injection in the core of its framework.


