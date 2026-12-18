# 4_1_Multiplexer
# EXP NO: 1.A SIMULATION AND IMPLEMENTATION OF 4:1 MULTIPLEXER
# AIM
To design and simulate a 4:1 Multiplexer (MUX) using Verilog HDL in four different modeling styles—Gate-Level, Data Flow, Behavioral, and Structural—and to verify its functionality through a testbench using the Vivado 2023.1 simulation environment. The experiment aims to understand how different abstraction levels in Verilog can be used to describe the same digital logic circuit and analyze their performance.

# APPARATUS REQUIRED
Vivado 2023.1

# Procedure
1.Open Vivado 2023.1.
2.Create a New RTL Project and give a name (e.g., Mux4_to_1).
3.Add/create your Verilog files and testbench.
4.Select an FPGA part (e.g., xc7a35ticsg324-1L).
5.Run Synthesis to check for errors.
6.Run Simulation → Run Behavioral Simulation.
7.Observe the waveforms of inputs and outputs.
8.Adjust simulation time if needed (e.g., 1000ns).
9.Save the project and take screenshots of results.
10.Close simulation.

# Logic Diagram

<img width="614" height="424" alt="Screenshot 2026-02-11 195225" src="https://github.com/user-attachments/assets/03cabe3f-914c-4163-bea7-2ba5257ed5a7" />


# Truthtable 

<img width="496" height="376" alt="Screenshot 2026-02-11 194234" src="https://github.com/user-attachments/assets/3530b20d-cc75-480c-bc14-d10b21a36376" />


# Verilog Code
4:1 MUX Gate-Level Implementation
```
module mux4to1_gate (
    input I0, I1, I2, I3,
    input S1, S0,
    output Y
);

wire S1_bar, S0_bar;
wire W0, W1, W2, W3;

not (S1_bar, S1);
not (S0_bar, S0);

and (W0, I0, S1_bar, S0_bar);
and (W1, I1, S1_bar, S0);
and (W2, I2, S1, S0_bar);
and (W3, I3, S1, S0);

or (Y, W0, W1, W2, W3);

endmodule
```
4:1 MUX Gate-Level Implementation- Testbench
```
// Testbench Skeleton
`timescale 1ns/1ps
module mux4to1_gate_tb;

    reg I0, I1, I2, I3;
    reg S1, S0;
    wire Y;

    // Instantiate DUT
    mux4to1_gate uut (
        .I0(I0),
        .I1(I1),
        .I2(I2),
        .I3(I3),
        .S1(S1),
        .S0(S0),
        .Y(Y)
    );

    initial begin

        // Input values
        I0 = 1'b0;
        I1 = 1'b1;
        I2 = 1'b0;
        I3 = 1'b1;

        // Select I0
        S1 = 0; S0 = 0;
        #10;

        // Select I1
        S1 = 0; S0 = 1;
        #10;

        // Select I2
        S1 = 1; S0 = 0;
        #10;

        // Select I3
        S1 = 1; S0 = 1;
        #10;

        $finish;
    end

    // Display output
    initial begin
        $monitor("Time=%0t | S1=%b S0=%b | I0=%b I1=%b I2=%b I3=%b | Y=%b",
                 $time, S1, S0, I0, I1, I2, I3, Y);
    end

endmodule
```
# Simulated Output Gate Level Modelling
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/d913ba77-5119-4a07-b3dd-f4f3d0fbdcdc" />


4:1 MUX Data flow Modelling
```
// Dataflow Modelling - Skeleton
module mux4_dataflow (
    input  wire I0, I1, I2, I3,
    input  wire S0, S1,
    output wire Y
);
    assign Y = (~S1 & ~S0 & I0) |
           (~S1 &  S0 & I1) |
           ( S1 & ~S0 & I2) |
           ( S1 &  S0 & I3);

endmodule
```
4:1 MUX Data flow Modelling- Testbench
```
// Testbench Skeleton
`timescale 1ns/1ps
module mux4to1_dataflow_tb;

    reg I0, I1, I2, I3;
    reg S1, S0;
    wire Y;

    // Instantiate DUT
    mux4to1_dataflow uut (
        .I0(I0),
        .I1(I1),
        .I2(I2),
        .I3(I3),
        .S1(S1),
        .S0(S0),
        .Y(Y)
    );

    initial begin

        // Give input values
        I0 = 1'b0;
        I1 = 1'b1;
        I2 = 1'b0;
        I3 = 1'b1;

        // Select I0
        S1 = 1'b0;
        S0 = 1'b0;
        #10;

        // Select I1
        S1 = 1'b0;
        S0 = 1'b1;
        #10;

        // Select I2
        S1 = 1'b1;
        S0 = 1'b0;
        #10;

        // Select I3
        S1 = 1'b1;
        S0 = 1'b1;
        #10;

        $finish;
    end

    // Display results
    initial begin
        $monitor("Time=%0t | S1=%b S0=%b | I0=%b I1=%b I2=%b I3=%b | Y=%b",
                 $time, S1, S0, I0, I1, I2, I3, Y);
    end

endmodule
```
# Simulated Output Dataflow Modelling
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/af7b4b46-2bf1-48c1-9115-f921d8eeecb8" />


4:1 MUX Behavioral Implementation
```
module mux4_to_1_behavioral (
    input wire A,
    input wire B,
    input wire C,
    input wire D,
    input wire S0,
    input wire S1,
    output reg Y
);
    always @(*) begin
        case ({S1, S0})
        2'b00: Y = I0;
        2'b01: Y = I1;
        2'b10: Y = I2;
        2'b11: Y = I3;
        default: Y = 1'b0;
    endcase
    end
endmodule
```
#4:1 MUX Behavioral Modelling- Testbench
```
// Testbench Skeleton
`timescale 1ns/1ps
module mux4to1_behavioral_tb;

    reg I0, I1, I2, I3;
    reg S1, S0;
    wire Y;

    // Instantiate DUT
    mux4to1_behavioral uut (
        .I0(I0),
        .I1(I1),
        .I2(I2),
        .I3(I3),
        .S1(S1),
        .S0(S0),
        .Y(Y)
    );

    initial begin

        // Input values
        I0 = 1'b0;
        I1 = 1'b1;
        I2 = 1'b0;
        I3 = 1'b1;

        // Select I0
        S1 = 1'b0;
        S0 = 1'b0;
        #10;

        // Select I1
        S1 = 1'b0;
        S0 = 1'b1;
        #10;

        // Select I2
        S1 = 1'b1;
        S0 = 1'b0;
        #10;

        // Select I3
        S1 = 1'b1;
        S0 = 1'b1;
        #10;

        $finish;
    end

    // Display output
    initial begin
        $monitor("Time=%0t | S1=%b S0=%b | I0=%b I1=%b I2=%b I3=%b | Y=%b",
                 $time, S1, S0, I0, I1, I2, I3, Y);
    end

endmodule
```
# Simulated Output Behavioral Modelling
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/c91b109b-9325-4cf3-b6e6-60ac5fd7db2b" />


#4:1 MUX Structural Implementation
```
module mux2_to_1 (
    input wire A,
    input wire B,
    input wire S,
    output wire Y
);
    assign Y = S ? B : A;
endmodule

module mux4_to_1_structural (
    input wire A,
    input wire B,
    input wire C,
    input wire D,
    input wire S0,
    input wire S1,
    output wire Y
);
```
# Testbench Implementation
```
`timescale 1ns / 1ps

module mux4_to_1_tb;
    reg A, B, C, D, S0, S1;
    wire Y_gate, Y_dataflow, Y_behavioral, Y_structural;

    

    initial begin
        A = 0; B = 0; C = 0; D = 0; S0 = 0; S1 = 0;

      
        #10 $stop;
    end

   
    end
endmodule
```
# Simulated Output Structural Modelling
_______ Here Paste the Simulated output ___________

# CONCLUSION
In this experiment, a 4:1 Multiplexer was successfully designed and simulated using Verilog HDL across four different modeling styles: Gate-Level, Data Flow, Behavioral, and Structural.The simulation results verified the correct functionality of the MUX, with all implementations producing identical outputs for the given input conditions.



endmodule
