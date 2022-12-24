# What are Sagas? 

A **saga** , or **saga interaction pattern**, is a long-running transaction. The term was coined by Garcia-Molina, Hector; Salem, Kenneth (7 January 1987) in their paper ["SAGAS"](ftp://ftp.cs.princeton.edu/reports/1987/070.pdf) (PDF). published by the Department of Computer Science Princeton University.

Although the original paper focuses on long-running-transactions within a single database, we are shifting the focus on distributed architectures and use this interaction pattern with microservices.

Key characteristics of Sagas:
* Sagas are simply a series of steps to complete a business process
* Sagas coordinate the invocation of microservices via messages or requests
* Sagas become the transactional model
* Each step of the Saga can be considered a request
* Every step of the Saga has a compensating transaction (request), which:
  * Semantically undoes the effect of the request
  * Might not restore to the exact previous state - but is effectively the same
