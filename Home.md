Welcome to the LayeredSequence wiki!

# Features:
### ## 1) **Layered Sequence implementation** (_translator sequence runs on protocol agent's sequencer_)
### ## 2) **Top Level Sequence** (_Runs on layering sequencer_)
### ## 3) **High Level Packets support upto 128 bits** (Randomized data)
### ## 4) **Low Level Packets** _(2 Packets/Frame are generated from 1 High Level Packet inside translator sequence)_
### ## 5) **Interface, Clocking Block & Modports are used.**
### ## 6) Top Level Sequence can be executed multiple times without coming out of main_phase implemented.
### ## 7) High Level Packets can be generated multiple times during a single top level sequence execution implemented.
### ## 8) End of test mechanism is implemented fully based on raise/drop objections. phase_ready_to_end() function is implemented.
### ## 9) DUT is implemented which receive the incoming data & send out as per the Protocol. DUT stores the data in queue based on the 'trans' and 'frame' protocol and drive out the when 'trans' is LOW.
### ## 10) CRC is implemented in the UVC. Frame data comprises of 'Payload' & 'CRC' values. UVC send frames (Payload + CRC) to the DUT. DUT calculates the CRC on the received payload against the received CRC and compares. Generates warning in case of mis-match.
### ## 11) Scoreboard is implemented taking data inputs from UVC Driver (transmitted data) and Layering Monitor (received data from DUT).
### ## 12) UVM analysis ports and analysis exports are implemented using **uvm_analysis_port** & **uvm_analysis_imp**. Connections are made between Analysis Port -> Analysis Port, Analysis Export -> Analysis Export etc.
### ## 13) Deep copy **do_copy()** implementation is done while using write() function.
### ## 14) Whole implementation is configurable via a file define.sv
# **Signals:**
## 1. clk
## 2. data (4-bit bus (configurable)
## 3. frame (Asserted HIGH while a frame is transmitted in either direction)
## 4. trans (Asserted HIGH during transmission (Driven by the UVC), LOW during reception (Driven by DUT)
