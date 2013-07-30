## Test description
**Task:** Describe test

**Main parameters:**

- endpoint – where to apply test
- query – what request to provide during test
- distributor – how to combine endpoints and queries
- invoker – how to transfer query to endpoint
- collector – how to collect data

**Details:** Executes some functional test. How to setup - see [[Test description]]
## Test description execution sequence
![Test description execution](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DRW9Bb2pBQ1FXSE0)

Methods can be override by [[Custom component]]
## Test suite
**Task:** Describe how to provide load test

**Main parameters:**

- load – what type of load to apply ([[Load]])
- termination – when to stop applying load ([[Termination]])

**Details:** Executes Test description(s) to generate load for system under test. How to setup - see [[Test-suite]]
## Test suite execution sequence
![Test suite](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DMGNnMllzcWdQSm8)

* Every Kernel starts thread(s) to execute test suite
* Test suite executes set of test descriptions
* After every test description execution data is stored to temporary Kernel storage in binary format
* Master is later collecting data from this storage and saves it to database