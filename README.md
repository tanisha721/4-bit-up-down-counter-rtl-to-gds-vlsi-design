# 4-bit-up-down-counter-rtl-to-gds-vlsi-design
I have created a 4 bit up down counter using verilog code and cadence innovus which involves various steps of physical design 
## Tools used 
cadance stimulator [waveform generation]
cadance genus [gate level netlist generation]
cadance innovus [physical design]
verilog code [programming language]

## Working and Verilog Code
A 4-bit counter is a sequential digital circuit that counts the number of clock pulses. 
Since it is 4-bit, it can represent 16 states (0 to 15) in binary form. 
In an Up-Down Counter, the counting direction depends on a control signal: 
• When the control input is ‘1’, the counter increments (Up count: 0 → 15). 
• When the control input is ‘0’, the counter decrements (Down count: 15 → 0). 
The counter uses flip-flops (usually D or T flip-flops) connected in sequence. On each 
clock edge: 
• The current state is stored. 
• The next state is determined based on the count direction.

module counter(
    input clk,            // System clock: triggers the counter on every rising edge
    input rst,            // Synchronous reset: forces the counter back to 0
    input we,             // Write Enable (Direction Control): 
                          // When 1, it counts up; when 0, it counts down
    output reg [3:0] COUNT // 4-bit output: holds values from 0 to 15 (2^4 - 1)
);

    // This block runs every time the clock moves from 0 to 1
    always @(posedge clk) begin
        if (rst) begin
            // RESET: The counter returns to a known zero state
            COUNT <= 4'b0000;
        end
        else if (we) begin
            // UP-COUNT: If 'we' is high, increment by 1
            // Note: If it reaches 15, it will naturally roll over to 0
            COUNT <= COUNT + 1'b1;
        end
        else begin
            // DOWN-COUNT: If 'we' is low, decrement by 1
            // Note: If it reaches 0, it will naturally roll under to 15
            COUNT <= COUNT - 1'b1;
        end
    end

endmodule

## Verilog Testbench
module counter_tb();

    // 1. Internal Signals
    // Regs are used for inputs (we drive them)
    // Wires are used for outputs (we observe them)
    reg clk;
    reg rst;
    reg we;
    wire [3:0] COUNT;

    // 2. Instantiate the Unit Under Test (UUT)
    // Connects the testbench signals to the actual counter module
    counter uut(
        .clk(clk),
        .rst(rst),
        .we(we),
        .COUNT(COUNT)
    );

    // 3. Clock Generation
    // Creates a square wave with a 10ns period (5ns high, 5ns low)
    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end

    // 4. Stimulus Block
    // This is the step-by-step "story" we are telling the hardware
    initial begin
        // --- Phase 1: Reset ---
        rst = 1'b1; #10;        // Hold reset high to clear the counter to 0
        
        // --- Phase 2: Configuration ---
        we = 1'b0; #10;         // Set write enable to 0 while still in reset
        
        // --- Phase 3: Counting Up ---
        rst = 1'b0; we = 1'b1; #10; // Release reset, set we=1. Count should become 1
        rst = 1'b0; we = 1'b1; #10; // Next clock edge: Count should become 2
        rst = 1'b0; we = 1'b1; #10; // Next clock edge: Count should become 3
        
        // --- Phase 4: Counting Down ---
        rst = 1'b0; we = 1'b0; #10; // Switch we=0. Count should go from 3 back to 2
        rst = 1'b0; we = 1'b0; #10; // Count should go from 2 back to 1
        
        // --- Phase 5: Final Reset ---
        rst = 1'b1; #10;        // Force counter back to 0 immediately on the next edge
        
        $finish;                // End the simulation
    end

endmodule

## Cadance sdc file 
1. Clock Definition
Defines a 100MHz clock (10ns period) with a 50% duty cycle (rises at 0ns, falls at 5ns)
create_clock -name clk -period 10.0 -waveform {0 5} [get_ports clk]

## Author 
Project Contributors
B.tech Electronics and Communication Engineering
