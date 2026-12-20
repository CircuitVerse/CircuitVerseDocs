---
id: chapter4-misc
title: "Misc"
description: "Misc page in Chapter4 of CircuitVerse documentation."
---

# Misc

1. [ALU](#alu)
2. [Adder](#adder)
3. [Buffer](#buffer)
4. [Controlled Inverter](#controlled-inverter)
5. [TriState Buffer](#tristate-buffer)
6. [Tunnel](#tunnel)
7. [Splitter](#splitter)
8. [Equal Split](#equal-split)
9. [Unequal Split](#unequal-split)
10. [Flag](#flag)
11. [Two's Complement](#twos-complement)

## ALU

An **Arithmetic Logic Unit** (ALU) circuit element is a combinational digital electronic circuit that performs arithmetic and bitwise operations on integer binary numbers. Figure 4.15 highlights the different ports in the ALU circuit element available within CircuitVerse and Table 4.19 provides a brief description of the different ports.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction, BitWidth**

Table 4.19: Brief description of the ALU circuit element ports

<table>
  <tr>
    <td>Name</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>A</td>
    <td>Receives an input operand</td>
  </tr>
  <tr>
    <td>B</td>
    <td>Receives an input operand.</td>
  </tr>
  <tr>
    <td>CTR (BitWidth 3)</td>
    <td>Receives an input operand with bit width of 3 bits.</td>
  </tr>
  <tr>
    <td>Ans</td>
    <td>
      Generates the output after the operation on the received input operands
      has been completed.
    </td>
  </tr>
  <tr>
    <td>Carry</td>
    <td>
      Generates the carry output after the operation on the received input
      operands has been completed.
    </td>
  </tr>
</table>

![drawing](/img/img_chapter4/4.17.png)

<div align="center">
  <em>Figure 4.17: Relevant attributes for the ALU circuit element</em>
</div>

As required, the users may change the orientation of the ALU circuit element by editing the **Direction** attribute available for the **ALU** circuit element in the **PROPERTIES** panel (refer Figure 4.17). Alternatively, users can use the arrow keys on their keyboard to change the orientation.

In the embedded circuit below, A and B are two operands.Table 4.20 displays the opcodes for different ALU functionalities.

> Note: SLT (Set Less Than): If A is less than B, output is 1 else output is 0.

Table 4.20: CTR port input opcodes for different functionalities of ALU

<table>
  <tr>
    <td>
      <strong>Opcode</strong>
    </td>
    <td>
      <strong>Opcode Value</strong>
    </td>
    <td>
      <strong>Operation</strong>
    </td>
  </tr>
  <tr>
    <td>0 0 0</td>
    <td>0</td>
    <td>A & B</td>
  </tr>
  <tr>
    <td>0 0 1</td>
    <td>1</td>
    <td>A | B</td>
  </tr>
  <tr>
    <td>0 1 0</td>
    <td>2</td>
    <td>A + B</td>
  </tr>
  <tr>
    <td>1 0 0</td>
    <td>4</td>
    <td>A & ~B</td>
  </tr>
  <tr>
    <td>1 0 1</td>
    <td>5</td>
    <td>A | ~B</td>
  </tr>
  <tr>
    <td>1 1 0</td>
    <td>6</td>
    <td>A - B</td>
  </tr>
  <tr>
    <td>1 1 1</td>
    <td>7</td>
    <td>SLT</td>
  </tr>
</table>

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/12141"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Adder

The **Adder** circuit element is a logical circuit of a full adder that performs an addition operation on binary numbers and produces a sum of the three inputs and a carry value (Cout). Figure 4.18 displays the different pins available for the **Adder **circuit element within CircuitVerse and Table 4.21 shares a brief description of the same.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction**

![drawing](/img/img_chapter4/4.18.png)

<div align="center">
  <em>
    Figure 4.18: Pin description of the Adder circuit element within the
    CircuitVerse platform
  </em>
</div>

Table 4.21: Brief description of the **Adder** circuit element

<table>
  <tr>
    <td>Name</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>A</td>
    <td>Receives an input operand</td>
  </tr>
  <tr>
    <td>B</td>
    <td>Receives an input operand.</td>
  </tr>
  <tr>
    <td>Cin</td>
    <td>Receives an input carry value operand</td>
  </tr>
  <tr>
    <td>Sum</td>
    <td>
      Generates the output after the operation on the received input operands.
      ((A XOR B) XOR Cin)
    </td>
  </tr>
  <tr>
    <td>Cout</td>
    <td>
      Generates the carry left over after the output operation has been
      completed. ((A AND B) OR (Cin AND (A XOR B) )
    </td>
  </tr>
</table>

Using Table 4.22, you can verify the behavior of the **Adder** circuit element in the live circuit embedded below:

Table 4.22: Truth Table for an adder

<table>
  <tr>
    <td>
      <strong>A</strong>
    </td>
    <td>
      <strong>B</strong>
    </td>
    <td>
      <strong>Cin</strong>
    </td>
    <td>
      <strong>SUM</strong>
    </td>
    <td>
      <strong>Cout</strong>
    </td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
</table>

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/12140"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Buffer

The **Buffer** circuit element has only a single input and a single output. Its behavior is the opposite of a NOT gate––passes its input unchanged to its output. Table 4.23 displays the truth table of a buffer.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction**

Table 4.23: Truth table for a buffer

<table>
  <tr>
    <td>Input</td>
    <td>Output</td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
</table>

You can verify the behavior of the **Buffer** circuit element in the live circuit embedded below:

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/13250"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Controlled Inverter

The **Controlled Inverter** circuit element is a controlled gate that inverts the input signal when enabled. As illustrated in the circuit, this element includes an **Enable** input that controls whether the input is inverted at the output or the output is disconnected from the circuit.

- If the **Enable** input signal is HIGH, the controlled inverter gate inverts the input signal (behaves like a NOT gate).
- If the **Enable** input signal is LOW, the controlled inverter gate passes a high impedance signal which effectively disconnects its output from the circuit.

If required, a user can change the orientation of the circuit element using the arrow keys on the keyboard or editing the value of the **Direction** attribute available in the **PROPERTIES** panel for the **Controlled Inverter** circuit element.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction, BitWidth**

Table 4.24: Truth table for a Controlled Inverter gate

<table>
  <tr>
    <td>
      <strong>Enable</strong>
    </td>
    <td>
      <strong>Input</strong>
    </td>
    <td>
      <strong>Output</strong>
    </td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td>
    <td>Z</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Z</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
  </tr>
</table>

You can verify the behavior of the **Controlled Inverter** circuit element in the live circuit embedded below:

<iframe src="https://circuitverse.org/simulator/embed/controlled-inverter-192f44be-551e-4204-b495-ef7234705575?theme=&display_title=false&clock_time=true&fullscreen=true&zoom_in_out=true" title="Controlled Inverter live circuit" style="border-width:; border-style: ; border-color:;" name="myiframe" id="projectPreview" scrolling="no" frameborder="1" marginheight="0px" marginwidth="0px" height="500" width="500" allowFullScreen></iframe>

## TriState Buffer

The **TriState** buffer circuit element behaves similar to a buffer. As Figure 4.17 illustrates, this circuit element includes an additional **Enable** input that controls whether the primary input is passed to its output or not.

- If the **Enable** input signal is HIGH, the tri-state buffer behaves like a normal buffer.
- If the **Enable** input signal is LOW, the tri-state buffer passes a high impedance signal which effectively disconnects its output from the circuit.

If required, a user can change the orientation of the circuit element using the arrow keys on the keyboard or editing the value of the **Direction** attribute available in the **PROPERTIES** panel for the **TriState** buffer circuit element.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction, BitWidth**

![drawing](/img/img_chapter4/4.19.png)

<div align="center">
  <em>Figure 4.19: Relevant attributes for the TriState circuit element</em>
</div>

Table 4.25: Truth table for a TriState buffer

<table>
  <tr>
    <td>
      <strong>Enable</strong>
    </td>
    <td>
      <strong>Input</strong>
    </td>
    <td>
      <strong>Output</strong>
    </td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td>
    <td>Z</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Z</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
</table>

You can verify the behavior of the **TriState** buffer circuit element in the live circuit embedded below:

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/13252"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Force Gate 

The Force Gate is a circuit element that selects between two input signals and forwards the selected value to its output. It follows a priority-based selection mechanism in which the second input takes precedence whenever it contains a defined value. If the second input is undefined, the element uses the first input instead.

The Force Gate is available under the Misc category in the CircuitVerse simulator.

Functionality

The Force Gate consists of two input pins and one output pin:

- First Input: Acts as the fallback source when the second input is undefined.
- Second Input: Has priority and supplies the output whenever it contains a defined value.
- Output: Carries the value selected according to the input priority.

During simulation, the Force Gate checks the second input first. If a defined value is available, it is forwarded directly to the output. Otherwise, the element uses the value of the first input.

If neither input contains a defined value, the output remains undefined.

Truth Table

The following truth table illustrates the behaviour of the Force Gate for single-bit inputs.

First Input| Second Input| Output
0          | 0           | 0
0          | 1           | 1
0          | Undefined   | 0
1          | 0           | 0
1          | 1           | 1
1          | Undefined   | 1
Undefined  | 0           | 0
Undefined  | 1           | 1
Undefined  | Undefined| Undefined

Note: Undefined represents an input that has no assigned value in the simulator. It is different from a valid logic LOW ("0").

How to Use

1. Open the CircuitVerse simulator and create a new circuit.
2. Locate the Force Gate under the Misc category.
3. Drag the element into the circuit workspace.
4. Connect a signal to the first input to provide the fallback value.
5. Connect another signal to the second input to provide the priority value.
6. Connect the output to another circuit element.
7. Run the simulation and change the input signals to observe the selection behaviour.

Example: Using a TriState Buffer

A TriState Buffer connected to the second input provides a practical way to observe the Force Gate's priority mechanism.

- When the TriState Buffer is enabled, its output is forwarded to the Force Gate's output.
- When the TriState Buffer is disabled, its output becomes undefined, and the Force Gate uses the first input instead.

This example demonstrates how the Force Gate selects between two signals based on the availability of the second input.

Properties

The Force Gate supports the following configurable properties:

- Direction: Changes the orientation of the element in the circuit.
- BitWidth: Specifies the number of bits handled by the input and output pins.
- Delay: Sets the propagation delay of the element during simulation.
- Label: Allows a custom label to be assigned to the element.
- Label Direction: Controls the position of the label relative to the element.

Multi-Bit Signal Handling

The Force Gate supports multi-bit signals through its configurable BitWidth property.

When an input contains multiple bits, the selected input value is forwarded as a complete signal. The element does not independently select or combine individual bits from the two inputs.

All three pins use the configured bit width, ensuring consistent signal widths across the element.

## Tunnel

The **Tunnel** circuit element encapsulates desired connection points in a tunnel for transmitting signals without using a wire (refer Figure 4.18). It is recommended to use this circuit element for design areas that may require excessive wiring to connect otherwise.

![drawing](/img/img_chapter4/4.20.png)

<div align="center">
  <em>
    Figure 4.20: Relevant property attributes for the Tunnel circuit element
  </em>
</div>

When the **Tunnel** circuit element is implemented in a circuit design, tunnels with the same **Debug Flag identifier** attribute (available in the **PROPERTIES** panel for the **Tunnel** circuit element(refer Figure 4.18)) are connected together.

> Properties that can be customized in the **PROPERTIES** panel include: **BitWidth, Direction, Debug Flag identifier**

You can verify the behavior of the **Tunnel** circuit element in the live circuit embedded below:

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/12642"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Splitter

Splitters split high bitwidth wires (buses) into lower bitwidth wires(buses) and vice versa. It is the only two-way circuit element in CircuitVerse.

The bitwidth may be split into equal parts or unequal parts. Consider that you have a 4 bitwidth bus. You may split it into equal or unequal parts as shown below:

- Equal parts: 4 -> 1 1 1 1
- Unequal parts: 4 -> 1 2 1

Figure 4.21 shows the relevant properties for a 4 bitwidth splitter split into equal parts.

> Properties that can be customized in the **PROPERTIES** panel include: **Direction**

![drawing](/img/img_chapter4/4.21.png)

<div align="center">
  <em>Figure 4.21: Relevant properties for the Splitter circuit element</em>
</div>

When the **Splitter** circuit element is dragged on the **Canvas**, the bitwidth window pops up (refer Figure 4.22) where the user must first identify the total bits the bus.

![drawing](/img/img_chapter4/4.22.png)

<div align="center">
  <em>Figure 4.22: Splitter bitwidth window</em>
</div>

In the follow up window, the user can then identify if the bitwidth must be split into equal or unequal parts.

![drawing](/img/img_chapter4/4.23.png)

<div align="center">
  <em>Figure 4.23: Splitter bitwidth split window</em>
</div>

### Equal Split

You can verify the behavior of the **Splitter** circuit element when the bitwidth is split in equal parts in the live circuit embedded below:

<iframe
  width="650px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/1959"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

### Unequal Split

You can verify the behavior of the **Splitter** circuit element when the bitwidth is split in unequal parts in the live circuit embedded below:

<iframe
  width="650px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/1960"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
>
  {" "}
</iframe>

## Flag

The **Flag** circuit element is used in a circuit design to flag outputs at different points in your circuit. Figure X highlights the different attributes that are available for this circuit element.

> Properties that can be customized in the **PROPERTIES** panel include**: **BitWidth, Orientation, Debug Flag identifier\*\*

![drawing](/img/img_chapter4/4.24.png)

<div align="center">
  <em>Figure 4.24: Relevant attributes for the Flag circuit element</em>
</div>

## Two's Complement

The **Two’s Complement** circuit element calculates the two’s complement of any binary number. A two's complement operation is simply a one's complement operation followed by the addition of 1 to the result.

```
Given number        1  1  1  1  0
1's complement      0  0  0  0  1
add 1               +           1
                   ---------------
2's complement      0  0  0  1  0
```

You can verify the behavior of the **Two’s Complement** circuit element in the live circuit embedded below:

<iframe
  width="600px"
  height="400px"
  src="https://circuitverse.org/simulator/embed/110615"
  id="projectPreview"
  scrolling="no"
  webkitAllowFullScreen
  mozAllowFullScreen
  allowFullScreen
></iframe>
