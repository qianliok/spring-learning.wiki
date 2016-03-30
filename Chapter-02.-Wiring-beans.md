### Tasks

This week, we will be starting to create a basic application for managing bank accounts. The aim of this week's exercises is to set up some basic classes and operations and practice springifying and wiring the classes created.
The “application” at this stage is very simple and is command line based. You can kick off your application by loading a Spring context (that wires your beans explicitly) in a test and that will be enough.
The application consists of a BankService that will manage bank accounts. For now, this will not manage transactions or be connected to a database, but it does lay the foundations for a service tier that we can connect to via a command line Spring application and then a Spring MVC webapp in subsequent weeks.

see image of model: http://twiki.dev.datacash.com/twiki/pub/Datacash/SpringInActionTraining/SpringTraining.png
A user can have many accounts. An account can have many transactions.

1.  Read chapter 2 of Spring in Action (Third Edition); "Wiring beans".
1.  Add Bank of Spring entity classes as per the diagram above; User, Account, AccountTransaction. (Note: in the original course, there was a distinction between "user" and "customer". This was not found to add any benefit, so the list of entities has been simplified to treat them as identical.)
1.  In the classes you write, don't use Spring annotations for now. We will add these in a later week.
1.  Create a BankService interface specifying methods debit and credit acting on accounts. (Note: the original reference branch went a little too far, introducing a "from" account as an optional parameter and creating a transaction. This is an unnecessary complication at this point — we will implement the transfer method as part of Topic 7. For now, just credit or debit a single account.)
1.  Implement BankService. Don't allow an account balance to drop under zero or over the max balance amount.
1.  In your Spring Context file, explicitly wire an instance of User in your Spring Context file as the user of the application. We will change this when we do security in a later week.
1.  Wire that User up with some Account instances.
1. Wire an instance of BankService.
1. Write Junit tests to prove your BankService works with your Spring Context file.

### Review Schedule
Meeting Lead: jmw

| **Targets &rarr; <br/> &darr; Reviewers** | qli | jmw | dxl | sxg | rwd | pxd |   
| ----------------------------------------- |:---:|:---:|:---:|:---:|:----:|:---:|
| qli                                       | --- |     |  X  |  X  |      |     |
| jmw                                       |     | --- |     |  X  |  X   |     |
| dxl                                       |     |     | --- |     |  X   |  X  |     
| sxg                                       |  X  |     |     | --- |      |  X  |     
| rwd                                       |  X  |  X  |     |     | ---  |     |  
| pxd                                       |     |  X  |  X  |     |      | --- |   