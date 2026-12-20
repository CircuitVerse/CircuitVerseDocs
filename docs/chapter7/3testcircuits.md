# Testing CircuitVerse circuits

The Testbench helps you test your circuits in the simulator itself

### It's here in this corner

![drawing](../images/img_chapter7/location.jpg)

### Attach a test to a circuit
Each circuit in a project can be attached a test, this test is saved along with your circuits. So the next time you load your circuit, the test loads with it.

![drawing](../images/img_chapter7/click_attach.png)

### Create the test using the test creator
The test creator provides an intuitive UI to create tests.
 - Select the type of test - `Sequential` or `Combinational`
 - Add inputs / outputs by clicking the `+` icon next to `INPUTS` / `OUTPUTS` label.
 - Add another test to the group by clicking `+` icon below
 - Add another group by clicking `New Group`

For sequential tests, clock is ticked between each Group. For combinational tests, Groups are just a logical separation between different types of tests.

Alternatively, you can also export the created test as CSV and edit it. You can import this CSV to attach by clicking `Import from CSV`

Finally,
 - Save and attach the test by clicking `Attach`

![drawing](../images/img_chapter7/make_test.png)

### Label your circuit elements
The testbench uses the element labels to identify Input and Output elements. So make sure they are labelled the same as that in the tests.

Click `Validate` to make sure you have added all elements properly

![drawing](../images/img_chapter7/name_elements.png)

### Ready to go!
Click the arrows next to Group / Test number to scroll through and run tests

![drawing](../images/img_chapter7/manual.png)

Click `Run All` to run all the tests in an instant

![drawing](../images/img_chapter7/runall.png)

And get detailed results!

![drawing](../images/img_chapter7/detailed.png)

### Understanding the TB Input and TB Output

### TB Input

The TB Input element is used to provide predefined input values to a circuit during simulation testing. It allows users to test a circuit with multiple input combinations without manually changing the input values for each test case.

TB Input works together with the TB Output element to verify whether a circuit produces the expected results for the supplied test data.

Functionality

- Test Data Storage: Stores the input values, expected output values, and the total number of test cases.
- Clock Control: Uses a clock input to control the progression of test cases.
- Input Generation: Automatically creates output pins according to the input signals defined in the test data.
- Test Case Progression: Advances to the next test case on each rising clock edge while the test sequence is running.
- Pairing: Uses the TestBench Name property to associate TB Input with its corresponding TB Output element.

How to Use

1. Open the CircuitVerse simulator and create a new circuit or open an existing project.
2. Add the TB Input element from the Misc section of the Circuit Elements panel.
3. Double-click the element to configure the test data.
4. Enter the required input values, expected output values, and number of test cases in the JSON configuration.
5. Connect the clock pin to an appropriate clock signal.
6. Connect the generated output pins to the corresponding inputs of your circuit.
7. Set the TestBench Name property to identify the testbench.
8. Click Toggle State in the properties panel to start the test sequence.
9. Apply clock transitions to advance through the configured test cases.

Properties

- TestBench Name: Specifies the identifier used to associate TB Input with its corresponding TB Output. The properties text field has a maximum length of 10 characters.
- Reset Iterations: Resets the current test case to the initial iteration without changing the running state.
- Toggle State: Starts or stops the test sequence.

Important Notes

- Test data is configured by double-clicking the TB Input element.
- Test cases advance only while the test sequence is running and clock transitions occur.
- The corresponding TB Output must have the same TestBench Name.
- The number and order of generated pins depend on the signal definitions in the test data.

### TB Output

The TB Output element is used to compare the actual output signals of a circuit with the expected output values stored in the associated TB Input element.

It helps verify circuit behavior during simulation by providing visual indications of whether the connected output signals match the expected test values.

Functionality

- Output Verification: Compares actual circuit output signals with the expected values stored in the associated TB Input.
- Input Pin Generation: Automatically creates input pins according to the expected output definitions in the associated test data.
- Pairing: Uses the TestBench Name property to find the corresponding TB Input element in the same circuit scope.
- Visual Indication: Displays a green indication when an output matches the expected value and a red indication when it does not.
- Multiple Outputs: Supports checking multiple circuit outputs using the pins generated from the test data.

How to Use

1. Open the CircuitVerse simulator and add the TB Output element from the Misc section of the Circuit Elements panel.
2. Add a corresponding TB Input element to the circuit.
3. Set the TestBench Name property of TB Output to match the TestBench Name of TB Input.
4. Connect the circuit output signals to the corresponding input pins of TB Output.
5. Ensure that the connected signals follow the same order as the expected output definitions in the test data.
6. Click Toggle State in the TB Input properties panel to start the test sequence.
7. Apply clock transitions to advance through the test cases.
8. Observe the color indications on TB Output to check whether the actual outputs match the expected values.

Properties

- TestBench Name: Specifies the identifier used to associate TB Output with its corresponding TB Input. Both elements must have matching names.

Important Notes

- TB Output does not store separate test data; it uses the expected output values stored in its associated TB Input.
- A corresponding TB Input with a matching TestBench Name must exist in the same circuit scope.
- If no matching TB Input is found, TB Output displays an Unpaired state and does not generate its input pins.
- Circuit output signals must be connected in the same order as their expected output definitions.
- Green and red indications represent matching and non-matching output values, respectively, when the test sequence is running.
- The lowercase character "x" in an expected output value acts as a wildcard and always passes the comparison.

Example Application

Consider a two-input AND gate circuit. TB Input supplies different combinations of input values, while TB Output checks whether the circuit produces the expected output.

Truth Table for a Two-Input AND Gate

Input A| Input B| Expected Output
0      | 0      | 0
0      | 1      | 0
1      | 0      | 0
1      | 1      | 1


In this example, TB Input supplies the input combinations to the AND gate, while TB Output compares the actual output of the gate with the expected output for each test case.

This approach allows users to verify circuit behavior across multiple test cases without manually checking every output.