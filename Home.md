## General Remarks

* You must choose a homework assignment from the options found [here](Assignments-2025)
* You are **not** required to create a complete _dApp_ (an entire distributed application 
with a client front-end implementation) – the homework focuses on the smart contract 
layer
* You are **not** required to deploy your solution ‘in production;’ the expected style of execution for testing is within your own local developer environment
* Naturally, you can submit your homework in Hungarian, but we do accept English, too. 


## Assignment Requirements

> [!IMPORTANT]
> You are required to submit the following in your assignment:
>
> 1. Your smart contract / chaincode implementation
> 2. Detailed documentation of your solution
>    * In the repository-level `README.md` file
>    * Describe how you implemented the business logic functions
>    * If meaningful, add diagrams of state machines, class diagrams, etc
>    * Document how you designed your test suite
>    * If there are any design choices you were required to make in the assignment, document what you did and why
> 3. Test suite (unit tests) for your implementation
>    * In Hardhat, use mocha, chai (see Hardhat’s docs)
>    * With Fabric, write unit tests with a mocked stub


## Solidity Specifics

For Solidity-based projects, we require students to use the [Hardhat](https://hardhat.org) framework to develop and test their smart contracts.
The Hardhat-based project should include the contract(s) and  the corresponding test cases, making it easy to execute and evaluate.


## Hyperledger Fabric Specifics

For Fabric chaincode, we recommend using the [Visual Studio Code](https://code.visualstudio.com) environment.
**Unit testing (using mocks) is the preferred way of testing.**
Transaction-data-based end-to-end ‘integration tests’ should only be used to demonstrate more complex features/interactions.
If you have trouble installing the environment, contact the HF support channel (**preferred**) or Bertalan Zoltán Péter `<bpeter@edu.bme.hu>` directly.
