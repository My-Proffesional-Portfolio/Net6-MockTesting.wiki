# Please read this for a better understanding of the project organization.

### There are 3 entities wich we were working here

* Products
* Employees
* Suppliers

1. In **Products **tests we are working directly with the DbContext object, so we need Moq.EntityFrameworkCore for this approach
2. In **Employees **testing we are using Repository pattern, those methods are synchronous
3. And in **Suppliers **tests we are using also repositories pattern but mostly of the mothods are asynchronous

Please note that this project can be refactored at the core methods and even on the controllers and tests




