# Frequency-Scaling-and-PWM-
Frequency Scaling implementation and PWM generation using Verilog HDL. Verified by test benches provided by e Yantra 2026-2027 logic quest theme (Task 1A).
A Verilog design for an Intel Cyclone IV E FPGA (EP4CE22F17C6). It passes its testbench in Icarus Verilog simulation.

# Theory and Concepts:
In any digital electronic system, clock is the fundamental signal to run the sequential circuits inside it, but different components may require clock of different frequencies based on their role, design, speed and applications. To facilitate this requirement, the concept of frequency scaling is often used. The process of altering the frequency of input clock or signal to obtain the clock or signal of desired frequency is called frequency scaling. Because it is always better and cost effective to use one clock source and alter it's frequency according to the components present instead of using separate clock generators for each component present in the system requiring a clock.

PWM is the short form of Pulse Width Modulation. Varying the intensity/brightness of a LED, speed of a motor or sound level of a buzzer requires changes in input power. Using analog signals for this can waste a lot of energy and generate heat if we use resistors, so the better solution to this problem is pulse width modulation. The adjustment of duty cycle of a digital signal as per the requirement of power, as the signal goes from high to low and then from low to high so quickly that the device receiving this signal acts as if it is getting the average power of this signal in one cycle as it's input power. The toggling speed of PWM signal must be less than the time the device takes to react to a change in the input signal. The duty cycle is the percentage of time out of time period in which the signal remains high and it is decided as per the power requirement. This concept is called pulse width modulation. 

# Files involving design codes.
frequency_scaling divides the 50 MHz input to 5 MHz.
pwm_generator makes a 500 Hz clock, and a PWM signal with a 2 ms period from an internal 10 kHz clock.
pulse_width (0 to 20) sets the duty cycle in 5% steps.
clock_pwm_top connects the two modules.

# Implementation:
The counters are used to count the number of rising edges of the input clock (50MHz) and the output signal is toggled every time the count value reaches a certain value(3'd4) and then the count value resets to zero. Through this way, the duration of output signal remaining high becomes (duration of input signal remaining high)/5 and dame goes for duration of signals remaining low.

The PWM signal is generated using a 500 Hz clock with a 2 ms period from 10 kHz clock. There is an counter which counts the rising edges of 10 kHz and toggles the signal from high to low when the count reaches to the duty cycle value and the signal remains low till the count value reaches 100 after which the count value is reset to 0 and signal is toggles from low to high.

# Simulation:
Quartus Prime Lite 20.1 with ModelSim: open clock_pwm.qpf, compile, then choose Tools > Run Simulation Tool > RTL Simulation.

Icarus Verilog: bash run_sim.sh

# Known Limitations:

    The PWM design uses a divided signal as a clock; a clock enable would be better practice on real hardware.

# Credits:
Team eYRC#2633 (Logic Quest theme, eYRC 2026-27): Tamanna Kumari, Priyanshu Singh, Pranjal Singh and Amlan Mishra.

Boilerplate and testbenches are from the e-Yantra theme repository; file and module names were changed here.
