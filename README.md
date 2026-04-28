module updown_7segment_top (
    input clk,              
    input [1:0] pb,        
    output [3:0] digit,    
    output [7:0] Seven_Segment
);

// Clock Divider (50 MHz → 1 Hz)
reg [25:0] clk_count = 0;
reg clk_1hz = 0;

always @(posedge clk) begin
    if (clk_count == 50_000_000 - 1) begin
        clk_1hz <= ~clk_1hz;
        clk_count <= 0;
    end else begin
        clk_count <= clk_count + 1;
    end
end

// Up/Down Counter
reg [3:0] count = 0;

always @(posedge clk_1hz or posedge pb[0]) begin
    if (pb[0])
        count <= 4'b0000;
    else begin
        if (pb[1])
            count <= count + 1;
        else
            count <= count - 1;
    end
end

// 7-Segment Decoder (Common Anode)
reg [7:0] seg;

always @(*) begin
    case (count)
        4'h0: seg = 8'b00000011;
        4'h1: seg = 8'b10011111;
        4'h2: seg = 8'b00100101;
        4'h3: seg = 8'b00001101;
        4'h4: seg = 8'b10011001;
        4'h5: seg = 8'b01001001;
        4'h6: seg = 8'b01000001;
        4'h7: seg = 8'b00011111;
        4'h8: seg = 8'b00000001;
        4'h9: seg = 8'b00001001;
        4'hA: seg = 8'b00010001;
        4'hB: seg = 8'b11000001;
        4'hC: seg = 8'b01100011;
        4'hD: seg = 8'b10000101;
        4'hE: seg = 8'b01100001;
        4'hF: seg = 8'b01110001;
        default: seg = 8'b11111111;
    endcase
end

assign Seven_Segment = seg;
assign digit = 4'b1110;

endmodule# Clock




set_property -dict { PACKAGE_PIN U18 IOSTANDARD LVCMOS33 } [get_ports clk];

# Push Buttons
set_property -dict { PACKAGE_PIN V15 IOSTANDARD LVCMOS33 } [get_ports {pb[0]}];
set_property -dict { PACKAGE_PIN W15 IOSTANDARD LVCMOS33 } [get_ports {pb[1]}];

# 7-Segment Digit Control
set_property -dict { PACKAGE_PIN T11 IOSTANDARD LVCMOS33 } [get_ports {digit[0]}];
set_property -dict { PACKAGE_PIN T10 IOSTANDARD LVCMOS33 } [get_ports {digit[1]}];
set_property -dict { PACKAGE_PIN T12 IOSTANDARD LVCMOS33 } [get_ports {digit[2]}];
set_property -dict { PACKAGE_PIN U12 IOSTANDARD LVCMOS33 } [get_ports {digit[3]}];

# Segments
set_property -dict { PACKAGE_PIN V13 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[7]}];
set_property -dict { PACKAGE_PIN V12 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[6]}];
set_property -dict { PACKAGE_PIN W13 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[5]}];
set_property -dict { PACKAGE_PIN T14 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[4]}];
set_property -dict { PACKAGE_PIN T15 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[3]}];
set_property -dict { PACKAGE_PIN P14 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[2]}];
set_property -dict { PACKAGE_PIN R14 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[1]}];
set_property -dict { PACKAGE_PIN Y16 IOSTANDARD LVCMOS33 } [get_ports {Seven_Segment[0]}];




module sum(sum,a,b,c);
input a,b,c;
output sum;
wire t;
xor x1(t,a,b);
xor x2(sum,t,c);
endmodule
module carry(cy_out,a,b,cin);
input a,b,cin;
output cy_out;
wire t1,t2,t3;
and g1 (t1,a,b);
and g2 (t2,b,cin);
and g3 (t3,cin,a);
or g4 (cy_out,t1,t2,t3);
endmodule
// code for Full Adder
module full_adder (s,cout,a,b,c);
input a,b,c;
output s,cout;
sum koti (s,a,b,c);
carry reddy(cout,a,b,c);
endmodule
// code for RCA (Ripple Carry Adder)
module RCA(
input cy,
input [3:0] x,
input [3:0] y,
output [3:0] s,
output cy4
);
wire [3:0] c;
full_adder fa0 (s[0], c[0], x[0], y[0], cy);
full_adder fa1 (s[1], c[1], x[1], y[1], c[0]);
full_adder fa2 (s[2], c[2], x[2], y[2], c[1]);
full_adder fa3 (s[3], cy4 , x[3], y[3], c[2]);
endmodule
// code for top module
module rca_ila(
input wire clk,
input wire [1:0] addr
);
reg [3:0] xm [0:3];
reg [3:0] ym [0:3];
wire [3:0] xw, yw;
wire [3:0] sumw;
wire cinw;
wire coutw;
assign xw = xm[addr];
assign yw = ym[addr];
assign cinw = addr[0]; 
RCA4 dut (
.cy (cinw),
.x (xw),
.y (yw),
.s (sumw),
.cy4 (coutw)
);
initial begin
xm[0] = 4'd7; ym[0] = 4'd6;
xm[1] = 4'd5; ym[1] = 4'd9;
xm[2] = 4'd5; ym[2] = 4'd6;
xm[3] = 4'd7; ym[3] = 4'd8;
end
ila_0 ila_instance (
.clk (clk),
.probe0(xw),
.probe1(yw),
.probe2(cinw),
.probe3(sumw),
.probe4(coutw)
);
endmodule
// code to configure using address
module rca_ila_TB;
reg clk;
reg [1:0] addr;
rca_ila koti (
.addr(addr),.clk(clk)
);
initial begin
addr = 2'b00; #20;
addr = 2'b01; #20;
addr = 2'b10; #20;
addr = 2'b11; #20;
$finish;
end
endmodule

set_property PACKAGE_PIN P18 [get_ports {addr[1]}]
set_property PACKAGE_PIN N17 [get_ports {addr[0]}]
set_property PACKAGE_PIN U18 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports {addr[1]}]
set_property IOSTANDARD LVCMOS33 [get_ports {addr[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports clk]
