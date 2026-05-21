//START OF COMMENT

// Unsigned integer(s) - 5-bits binary allocation input >> [0:4], max: b'11111 (d'31)
// P_edge_trig + sync rst function
// Assume signal input *in* reg at each clk

/*
Output *out* cond:
For each 5 clock cyle, if;
1 - majority input even_n = OUT >> max[even_n]
2 - majority input odd_n = OUT >> max[odd_n]
*/

// Memory Logic: assume data was maintained in shifting pipelined register


//END OF COMMENT, by hazelarsh

//----------MODULE LOGIC----------
module pc_sc (in, out, clk, rst);
input [4:0] in; // 5-bit binary unsigned integer (max:d'31)
input clk, rst;
output [4:0] out; // 5-bit output, ranged at (max:d'31)

reg [4:0] out;
reg [4:0] t [4:0]; // 5 registers hold last 5 clock cycle
		   // t [4:0], as t0,t1,t2,t3,t4

integer i;
reg [2:0] odd_count;
reg [4:0] max_even;
reg [4:0] max_odd;

// Sequential logic of shift register: "last five clock cycles"
// sequence: in > t1 > t2 > t3 > t4 > t5
always @(posedge clk) begin 
	if (rst == 0) begin //Processing starts when rst = 0
		t[4] <= t[3];
		t[3] <= t[2];
		t[2] <= t[1];
		t[1] <= t[0];
		t[0] <= in;
	end
	else begin // Clear pipeline registers to 0 when rst == 1
		t[4] <= 5'd0;
		t[3] <= 5'd0;
		t[2] <= 5'd0;
		t[1] <= 5'd0;
		t[0] <= 5'd0;
	end
end

//----------PROCESSING LOGIC----------

// State = d0 show clean each process
always @(t[0] or t[1] or t[2] or t[3] or t[4]) begin
	odd_count = 3'd0;
	max_even = 5'd0;
	max_odd = 5'd0;

	for (i = 0; i < 5; i = i + 1) begin 

//ODD LOGIC
		if (t[i][0] == 1) begin // LSB = 1 (ODD)
			odd_count = odd_count + 1;
			if (t[i] > max_odd) begin
				max_odd = t[i];
			end
		end

// EVEN LOGIC
		if (t[i][0] == 0) begin // LSB = 0 (EVEN)
			odd_count = odd_count;
			if (t[i] > max_even) begin
				max_even = t[i];
			end
		end
	end 

	if (odd_count >= 3) begin
		out = max_odd; // Result i-ODD number
	end
	else begin
		out = max_even; // Result i-EVEN number
	end
end

endmodule 

//----------TESTBENCH MODULE----------
module tb_pc_sc;
wire [4:0] OUT; reg [4:0] IN; reg CLK, RST;
pc_sc dut(IN, OUT, CLK, RST);
always
#1 CLK = ~CLK;
initial begin
CLK = 0;
RST = 1;
IN = 0;
#4 RST = 0;
#2 IN = 7;
#2 IN = 3;
#2 IN = 1;
#2 IN = 18;
#2 IN = 20;
#2 IN = 27;
#2 IN = 9;
#2 IN = 4;
#2 IN = 13;
#2 IN = 30;
#2 IN = 4;
#2 IN = 31;
#2 IN = 15;
#2 $stop;
end
endmodule