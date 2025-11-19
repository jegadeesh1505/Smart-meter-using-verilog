# Smart meter Using Verilog HDL

## Abstract

  This project presents the design and simulation of a Smart Energy 
Meter using Verilog HDL. The system simulates voltage and current 
waveforms, computes instantaneous power (P = V × I), accumulates total 
energy consumption, and displays values through a seven-segment 
interface. The design includes modules such as an input generator, 
arithmetic computation unit, memory register, BCD converters, seven
segment decoders, and a testbench for verification. Simulation results in 
Vivado confirm the correct operation of the smart meter, demonstrating 
real-time measurement and display of electrical quantities. This project 
showcases modular digital design, arithmetic modeling, and memory-based 
energy calculation in a real-world application context. 

## Introduction

Smart energy meters play a crucial role in today’s power infrastructure 
by providing precise measurement of voltage, current, and overall energy usage. 
These devices enable users to monitor consumption effectively, assist utility 
providers in automated billing processes, and promote better energy management. 
A typical smart meter continuously evaluates electrical quantities, calculates 
power, and logs energy data over time. 
The goal of this project is to build and simulate a functional Smart Energy Meter 
using Verilog HDL. The system produces test values for voltage and current, 
determines the instantaneous power, accumulates total energy consumption, and 
outputs all measurements on a seven-segment display unit. This implementation 
highlights essential digital design concepts such as dataflow modeling, arithmetic 
computation, memory-based storage techniques, modular hardware construction, 
and simulation validation using Vivado. Overall, the project reflects practical 
engineering principles and emphasizes the significance of optimized digital system 
development. 

<img width="856" height="446" alt="image" src="https://github.com/user-attachments/assets/1139771e-2e20-4749-b498-171e084a17f1" />

## Problem Statement 

The rising need for precise and high-performance energy tracking in today’s 
power networks has led to the adoption of smarter metering technologies 
capable of real-time electrical measurement. Conventional meters fall short 
because they cannot effectively monitor rapid changes in voltage, current, or 
power, making them inadequate for automated billing systems and intelligent 
energy management applications. 
This project aims to build and simulate a Smart Energy Meter using Verilog 
HDL that is capable of: 

* Producing digital test signals for voltage and current, 

* Calculating instantaneous power through arithmetic hardware logic, 

* Continuously accumulating the total energy usage,
  
* Presenting both current and power readings on a seven-segment display 
module. 

## Block Diagram

<img width="788" height="331" alt="image" src="https://github.com/user-attachments/assets/255b3dd3-3759-480e-9f71-d0d4e7cb0ba0" />

## Verilog program

```verilog
Verilog Code : 
module sensor_block( 
input wire clk_in, 
output reg [15:0] volt_reg, 
output reg [15:0] amp_reg 
); 
always @(posedge clk_in) begin 
volt_reg <= 16'd200 + ($random % 50);     // 200-250 volts 
amp_reg  <= 16'd5   + ($random % 3);      // 5-7 amps 
end 
endmodule 
// POWER CALCULATION UNIT  (W = V × I) 
module watt_unit( 
input [15:0] vin, 
input [15:0] iin, 
output wire [31:0] pout 
); 
assign pout = vin * iin; 
endmodule 
// ENERGY ACCUMULATION STORAGE 
module energy_store( 
input wire clk_main, 
input [31:0] power_now, 
output reg [63:0] energy_total 
); 
parameter DELTA_T = 1; 
always @(posedge clk_main) begin 
energy_total <= energy_total + (power_now * DELTA_T); 
end 
endmodule 
// SEGMENT PATTERN GENERATOR FOR 7-SEG DISPLAY 
module seg_driver( 
input [3:0] bin_digit, 
output reg [6:0] seg_out 
); 
always @(*) begin 
case (bin_digit) 
4'd0: seg_out = 7'b1111110; 
4'd1: seg_out = 7'b0110000; 
4'd2: seg_out = 7'b1101101; 
4'd3: seg_out = 7'b1111001; 
4'd4: seg_out = 7'b0110011; 
4'd5: seg_out = 7'b1011011; 
4'd6: seg_out = 7'b1011111; 
4'd7: seg_out = 7'b1110000; 
4'd8: seg_out = 7'b1111111; 
4'd9: seg_out = 7'b1111011; 
            default: seg_out = 7'b0000000; 
        endcase 
    end 
endmodule 
 
// BCD SPLITTER (4 DIGITS) FOR LARGE VALUES 
 
module digit_split4( 
    input [31:0] num, 
    output reg [3:0] dA, dB, dC, dD 
); 
    integer tmpVal; 
 
    always @(*) begin 
        tmpVal = num; 
 
        dA = tmpVal % 10; tmpVal = tmpVal / 10; 
        dB = tmpVal % 10; tmpVal = tmpVal / 10; 
        dC = tmpVal % 10; tmpVal = tmpVal / 10; 
        dD = tmpVal % 10; 
    end 
endmodule 
 
 
// BCD SPLITTER (2 DIGITS) FOR CURRENT 
 
module digit_split2( 
    input [15:0] val, 
    output reg [3:0] ones, 
    output reg [3:0] tens 
); 
    integer tv; 
 
    always @(*) begin 
        tv = val; 
        ones = tv % 10; 
        tens = (tv / 10) % 10; 
    end 
endmodule 
 
 
// CLOCK DOWN-SCALING FOR DISPLAY REFRESH 
 
module freq_divider( 
    input wire master_clk, 
    output reg out_clk 
); 
    reg [19:0] divCt = 20'd0; 
 
    always @(posedge master_clk) begin 
        divCt <= divCt + 1'b1; 
 
        if (divCt == 20'd500000) begin 
            out_clk <= ~out_clk; 
            divCt <= 0; 
        end 
    end 
endmodule 
 
 
// --------------------------------------------------------------- 
// COMPLETE SYSTEM INTEGRATION 
// --------------------------------------------------------------- 
module meter_core( 
    input clk_sys, 
 
    output [6:0] S1, S2, S3, S4,   // POWER digits 
    output [6:0] SCx, SCy,        // CURRENT digits 
 
    output [15:0] v_dbg, 
    output [15:0] c_dbg, 
    output [31:0] p_dbg 
); 
    // Internal nets 
    wire [15:0] Vsig, Isig; 
    wire [31:0] Pcalc; 
    wire [63:0] Eacc; 
    wire slow_clk; 
 
    // BCD wires 
    wire [3:0] a1,a2,a3,a4; 
    wire [3:0] cu, ct; 
 
    // Hooking subsystems 
    sensor_block          A1(clk_sys, Vsig, Isig); 
    watt_unit             A2(Vsig, Isig, Pcalc); 
    energy_store          A3(clk_sys, Pcalc, Eacc); 
    freq_divider          A4(clk_sys, slow_clk); 
 
    digit_split4          A5(Pcalc, a1,a2,a3,a4); 
    digit_split2          A6(Isig, cu, ct); 
 
    // Segment drivers 
    seg_driver            B1(a1, S1); 
    seg_driver            B2(a2, S2); 
    seg_driver            B3(a3, S3); 
    seg_driver            B4(a4, S4); 
 
    seg_driver            B5(cu, SCx); 
    seg_driver            B6(ct, SCy); 
 
    // Debug ports 
    assign v_dbg = Vsig; 
    assign c_dbg = Isig; 
    assign p_dbg = Pcalc; 
 
endmodule 
 
// TESTBENCH - FULLY REWRITTEN 
 
`timescale 1ns/1ps 
module meter_core_tb; 
 
    reg clk_test = 0; 
wire [6:0] tt1,tt2,tt3,tt4; 
wire [6:0] ttc1, ttc2; 
wire [15:0] Vmon, Imon; 
wire [31:0] Pmon; 
// DUT 
meter_core DUT( 
.clk_sys(clk_test), 
.S1(tt1), .S2(tt2), .S3(tt3), .S4(tt4), 
.SCx(ttc1), .SCy(ttc2), 
.v_dbg(Vmon), 
.c_dbg(Imon), 
.p_dbg(Pmon) 
); 
// generate main clk 
always #4 clk_test = ~clk_test;   // 8ns period (changed from original) 
initial begin 
$display("=== SIMULATION: POWER & ENERGY SYSTEM ==="); 
#7000;   // changed from original 5000 
$finish; 
end 
endmodule

```

## Simulation Output

<img width="1052" height="637" alt="image" src="https://github.com/user-attachments/assets/73c51ca4-da73-45f4-bbd3-902c41173b58" />

## Conclusion

The Smart Energy Meter was effectively implemented and tested using 
Verilog HDL. Each module performed correctly, including real-time voltage and 
current generation, accurate power calculation, continuous energy accumulation, 
and the proper driving of the seven-segment display. The design is well-structured, 
efficient, and closely reflects the functionality of an actual energy-monitoring 
system. This project demonstrates skills in digital system development, 
hierarchical design, arithmetic processing, and verification through Vivado 
simulation.














