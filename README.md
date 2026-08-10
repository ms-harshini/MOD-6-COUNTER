# MOD-6 Counter using Verilog

## 📌 Project Overview

This project implements a **MOD-6 counter** using Verilog HDL.

The counter has six valid states:

```text
0 → 1 → 2 → 3 → 4 → 5 → 0
```

It uses a 3-bit output because:

```text
2³ = 8
```

which provides enough states to represent the six required states.

---

## 🎯 Objective

The objective of this project is to design and verify a MOD-6 counter.

The project demonstrates:

* Sequential logic
* MOD-N counters
* Custom counting sequences
* Clocked state transitions
* Reset operation
* Enable control
* Counter rollover
* Testbench verification

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
Mod-6-Counter/
│
├── README.md
├── src/
│   └── mod6_counter.v
│
├── testbench/
│   └── tb_mod6_counter.v
│
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Width | Description        |
| ------ | ----: | ------------------ |
| CLK    | 1-bit | Clock signal       |
| RESET  | 1-bit | Asynchronous reset |
| ENABLE | 1-bit | Enables counting   |
| COUNT  | 3-bit | Counter output     |

---

## 🧠 What is a MOD-6 Counter?

A MOD-N counter has N unique states.

Therefore:

```text
MOD-6 = 6 states
```

The valid states are:

```text
000
001
010
011
100
101
```

These represent:

```text
0
1
2
3
4
5
```

After state 5, the counter returns to state 0.

---

## ⚙️ Working Principle

When reset is active:

```text
RESET = 1
```

the counter becomes:

```text
COUNT = 000
```

When:

```text
ENABLE = 1
```

the counter increments on every rising edge of the clock.

When the counter reaches:

```text
101
```

which represents decimal 5, the next state is:

```text
000
```

The main rollover logic is:

```verilog
if (count == 3'b101)
    count <= 3'b000;
else
    count <= count + 3'b001;
```

---

## 🔢 Counting Sequence

The complete sequence is:

```text
Binary    Decimal

000          0
001          1
010          2
011          3
100          4
101          5
000          0
```

The sequence continuously repeats.

---

## ❌ Unused States

A 3-bit counter has 8 possible states:

```text
000 → 001 → 010 → 011 → 100 → 101 → 110 → 111
```

But this MOD-6 counter uses only:

```text
000 → 001 → 010 → 011 → 100 → 101
```

Therefore:

```text
110 = 6  → unused
111 = 7  → unused
```

The counter never normally enters these states.

---

## 🔄 Counter Rollover

The rollover occurs at decimal 5:

```text
101 → 000
```

Therefore the counter always remains within:

```text
0–5
```

---

## 🔒 Enable Operation

When:

```text
ENABLE = 0
```

the counter holds its current value.

For example:

```text
COUNT = 011
ENABLE = 0
```

After multiple clock cycles:

```text
COUNT = 011
```

---

## 🔌 Reset Operation

When:

```text
RESET = 1
```

the counter immediately becomes:

```text
000
```

The reset is asynchronous because the design uses:

```verilog
posedge reset
```

---

## 🧪 Testbench

The testbench verifies:

* Reset operation
* Counting from 0 to 5
* Rollover from 5 to 0
* Multiple MOD-6 cycles
* Enable/hold operation

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o mod6_sim src/mod6_counter.v testbench/tb_mod6_counter.v
```

### Run

```bash
vvp mod6_sim
```

---

## 📋 Expected Output

```text
================================================
               MOD-6 COUNTER TEST
================================================

COUNT
-----
0
1
2
3
4
5
0
1
2
3
4
5
0
1
2
3
4
5
0

================================================
```

---

## 📚 Concepts Demonstrated

* MOD-N counters
* MOD-6 counter
* Sequential logic
* Custom state sequences
* Binary counting
* Clocked circuits
* Reset
* Enable
* State transitions
* Counter rollover
* Non-blocking assignments
* Testbench development
* Functional verification

---

## 🧮 Number of Flip-Flops Required

For a MOD-N counter:

```text
2ⁿ ≥ N
```

For MOD-6:

```text
2² = 4   ❌
2³ = 8   ✅
```

Therefore, **3 flip-flops** are required to represent six states.

---

## 🚀 Applications

MOD-6 counters can be used in:

* Digital clocks
* Frequency dividers
* Timing circuits
* Event counters
* Control systems
* Sequential circuits
* Digital measurement systems

A common application is the **seconds/minutes digit of a digital clock**, where a counter may cycle through six groups of ten seconds.

---

## 🚀 Future Improvements

This project can be extended to:

* MOD-10 counter
* MOD-12 counter
* MOD-60 counter
* Programmable MOD-N counter
* BCD counter
* Digital clock
* Seven-segment display driver
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module mod6_counter (
    input  wire       clk,
    input  wire       reset,
    input  wire       enable,
    output reg  [2:0] count
);

    always @(posedge clk or posedge reset) begin

        if (reset)
            count <= 3'b000;

        else if (enable) begin

            if (count == 3'b101)
                count <= 3'b000;

            else
                count <= count + 3'b001;

        end

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_mod6_counter;

    reg clk;
    reg reset;
    reg enable;

    wire [2:0] count;

    mod6_counter DUT (
        .clk(clk),
        .reset(reset),
        .enable(enable),
        .count(count)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin

        clk    = 1'b0;
        reset  = 1'b1;
        enable = 1'b0;

        $display("================================================");
        $display("               MOD-6 COUNTER TEST");
        $display("================================================");
        $display(" TIME | RESET | ENABLE | COUNT | DECIMAL");
        $display("-----------------------------------------------");

        // Reset
        #10;

        reset  = 1'b0;
        enable = 1'b1;

        // Test several MOD-6 cycles
        repeat (18) begin

            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    |  %b  |    %0d",
                $time,
                reset,
                enable,
                count,
                count
            );

        end

        // Hold test
        enable = 1'b0;

        repeat (3) begin

            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    |  %b  |    %0d <- HOLD",
                $time,
                reset,
                enable,
                count,
                count
            );

        end

        $display("================================================");

        $finish;

    end

endmodule
```
# MOD-6 COUNTER SIMULATION RESULTS

RESET = 1
COUNT = 000

COUNTING SEQUENCE:

000 = 0
001 = 1
010 = 2
011 = 3
100 = 4
101 = 5
000 = 0

SECOND CYCLE:

001 = 1
010 = 2
011 = 3
100 = 4
101 = 5
000 = 0

THIRD CYCLE:

001 = 1
010 = 2
011 = 3
100 = 4
101 = 5
000 = 0

ENABLE = 0

COUNT holds its current value.

================================================
Simulation completed successfully.
==================================
