# Laboratory Report for Lab 2 of BAE305 Spring 2025
# Lab 2 – For Good Measure: Basic Circuits
* By: Abbie Davidson and Natalie Willett

# Summary
The objective of this week’s lab was to learn how to solder components onto a protoboard and validate laws and theorems that apply to circuits. To practice soldering, we constructed a simple series circuit that we then fused to the protoboard using the soldering station. We then measured the voltage drop through each resistor in our circuit to validify Kirchhoff's Voltage Law. Then, we built a circuit on a breadboard with series and parallel resistors. We used current and voltage measurements to validate Kirchhoff's Voltage Law, validate Kichhoff’s Current Law, and apply Thevenin’s and superposition theorems. Finally, we created a repository in GitHub to store the lab reports in a wiki. From this lab, we learned tinning the soldering iron, heating the component, then feeding the tin was the most effective method for soldering. We also learned that current entering a node should equal the current exiting the node, voltage in a closed loop should sum to zero, power in a circuit should be conserved, and Thevenin and Norton values can be used to simplify circuit analysis.

# Materials
8 Resistors (1k&Omega;, 2.2k&Omega; (2), 5.1k&Omega;, 4.7k&Omega;, 6.8k&Omega;, 15k&Omega; 220k&Omega;), Small piece of solder, solder protoboard

# Assembly Procedures
1. We built the circuit shown in Figure 1 below. The circuit included 3 resistors (1 k&Omega;, 2.2k&Omega;, and 5.1k&Omega;) and two wires. This circuit was built on a solder protoboard. The resistors were in this order in series. The layout of our board is shown below in Figure 2.
- We pushed all components as far down into the protoboard as possible. This made soldering in the next step easier. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Circuit%201.png">
</p>
<p align="center">
  <em>Figure 1: Circuit Diagram for Objective 1 Circuit</em>
</p>
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Soldered%20board.JPG">
</p>
<p align="center">
  <em>Figure 2: Protoboard before soldering</em>
</p>

2. We soldered the resistors and two wires to a solder protoboard.
- We set the temperature of the soldering iron to 525 &deg;C.
- We tinned the soldering iron. This is shown in Figure 3 below. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Finding%20spot%20on%20solder.jpg">
</p>
<p align="center">
  <em>Figure 3: Tinning the soldering iron</em>
</p>

- We made contact with the side of the soldering iron and the component to be soldered, waiting a couple of seconds for the wire to heat up. This is shown in figure 4 below.
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Heating%20up%20resistor.jpg">
</p>
<p align="center">
  <em>Figure 4: Heating up the component wires</em>
</p>

- We then fed some solder in, and melted enough for the bead to drop around the wire. This is shown in Figure 5 below.
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Feeding%20wire%20to%20solder.jpg">
</p>
<p align="center">
  <em>Figure 5: Feeding solder in to the soldering iron</em>
</p>

- If the soldering iron has built up solder on it, we used the sponge at the base of the soldering station to wipe off the soldering iron.

3. Connect the DC power supply to the open wire ends on the circuit.

4. Use the DMM to measure the voltage drop across each resistor. 

5. Use the DMM to measure the current in the circuit. 

6. We built the circuit shown in Figure 7 below. The circuit included 5 resistors (4.7k&Omega;, 6.8k&Omega;, 15k&Omega;, 220k&Omega;, and 2.2k&Omega;) and two wires. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Circuit%20Diagram%202.png">
</p>
<p align="center">
  <em>Figure 7: Circuit diagram 2</em>
</p>

7. Connect the circuit shown above to the DC power supply. This connection is shown in Figure 8 below.
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Parallel%20circuit.JPG">
</p>
<p align="center">
  <em>Figure 8: Circuit 2 connected to power</em>
</p>

8. Measure the current through all the resistors in the circuit.

9. Measure the voltage across all the resistors in the circuit. 
- to do this, the voltmeter was placed in parallel with the circuit element. 

10. Remove R<sub>5</sub> (2.2k&Omega;) from the circuit. 

11. Use the DMM to measure I<sub>N</sub>. 

- to measure I<sub>N</sub>, connect the DMM to the terminals of R<sub>4</sub> (220k&Omega;).

12. We removed the DC Power Supply connections from the circuit and replaced them with one wire in the same locations on the breadboard. This new circuit is shown in Figure 9 below. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Parallel%20with%20no%20power%20supply.JPG">
</p>
<p align="center">
  <em>Figure 9: Circuit 2 with wire replacement</em>
</p>

13. Use the DMM to measure the resistance in the circuit.


# Test Equipment
1. Fluke 87 V DMM
2. DC Power Supply
3. Soldering station

# Test Procedures
1. To verify the resistor values in Objective 1, Part 1, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure &Omega;, and a lead was placed on each end of a resistor. This is shown in Figure 10 below, and the results of this verification were recorded in Table 1 in Test Results.
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Measuring%20resistors.JPG">
</p>
<p align="center">
  <em>Figure 10: Verifying resistance values</em>
</p>

2. To measure the voltage drop across each resistor in Objective 2, Part 1, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure DC Voltage, and the leads were connected in parallel with the component we were trying to measure. The results were recorded in Table 2 in Test Results.

3. To measure the current in the circuit, we placed the DMM leads into the COM port and the mA&mu;A port. The DMM was set to measure Amps.
- to measure the current going through a component, we connected the ammeter (or DMM) in series with the component. This means we had to interrupt the flow of the circuit, so we disconnected one of the clamps connecting the power supply to the wire and connected our DMM to the wire and the other clamp we disconnected from the power supply. This is shown in Figure 11 below. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Connecting%20solder%20board%20to%20power%20supply.JPG">
</p>
<p align="center">
  <em>Figure 11: Measuring current in the series circuit</em>
</p>

4. To verify the second set of resistor values in Objective 2, Part 2.1, we placed the DMM leads into the COM port and the V&Omega;m-A port. The set up for this verification was discussed in step 1 of the test procedures. The results were recorded in Table 3 in Test Results. 

5. To verify that the DCPS was within 0.1 V of the stated voltage, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure DC Voltage, and the leads were connected to the clips from the power supply. 

6. To measure the currents in each component in the circuit, we placed the DMM leads into the COM port and the mA&mu;A port. The DMM was set to measure Amps. The results are shown in Table 4 in Test Results. 
- to measure the current, the ammeter was placed in series with the circuit element. To do this, we removed one leg of the resistor and connected our DMM to that leg and in the spot where the resistor was initially connected. 

7. To measure the voltage drop across each resistor in Objective 2, Part 2.2, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure DC Voltage, and the leads were connected in parallel with the component we were trying to measure. The results were recorded in Table 5 in Test Results.

8. To calculate the expected voltage drop across each resistor, we used Ohm’s Law, or V=IR. We multiplied the measured resistance by the measured voltage from step 6.

9. To measure V<sub>TH</sub> in Objective 2, Part 2.3, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure DC Voltage, and the leads were connected in parallel with R<sub>4</sub>. The result was recorded in Table 7 in Test Results.

10. To measure I<sub>N</sub>, we placed the DMM leads into the COM port and the mA&mu;A port. The DMM was set to measure Amps, and the leads were connected to the terminals of R<sub>4</sub>, acting as a short circuit at the load terminals. The result was recorded in Table 7 in Test Results.

11. To measure R<sub>TH</sub>/R<sub>N</sub> we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure &Omega;, and a lead was placed on each end of the wire placed previously. The results was recorded in Table 7 in Test Results.

12. To calculate V<sub>TH</sub>, we found the voltage drop at R1 (same process as measuring the voltage drop in Test Procedure Step 7) and subtracted that from the source voltage (12V). The remaining voltage is the voltage in each of the parallel pieces, which is the Thevenin Voltage.  

13. To calculate R<sub>TH</sub>/R<sub>N</sub>, we took out the source and calculated the effective resistance from one end of the load to the other using the normal formulas for resistance (in series resistor add together, parallel is 1/R<sub>eq</sub>=1/R<sub>1</sub>+1/R<sub>2</sub>...).

14. To calculate I<sub>N</sub>, we used Ohm's law (V=IR) with the Thevenin Resistance and Thevenin Voltage calculated in the previous steps. 

# Test Results
1. The results obtained for Objective 1, Step 1 of this lab are shown in the table below.

**Table 1: Verified Resistance Values**
|Resistor Number|Expected Resistance (k&Omega;)|Measured Resistance (k&Omega;)|
|----------|----------|----------|
|Resistor 1|1|0.983|
|Resistor 2|2.2|2.18|
|Resistor 3|5.1|5.025|

2. The results obtained for Objective 2, Part 1 of this lab are shown in the table below.

**Table 2: Voltage Drop Across Resistors**
|Resistance (k&Omega;)|Measured Voltage Drop (V)|
|----------|----------|
|1|1.200|
|2.2|2.660|
|5.1|6.138|

The measured current through the resistors was 0.25mA. When all voltage drops were added together, the total voltage was found to be 9.998V.

3. The resistor verification results obtained for Part 2.1 of this lab are shown in the table below. 

**Table 3: Verified Resistance Values**
|Resistor Number|Expected Resistance (k&Omega;)|Measured Resistance (k&Omega;)|
|----------|----------|----------|
|Resistor 1|4.7|4.67|
|Resistor 2|6.8|6.7|
|Resistor 3|15|14.71|
|Resistor 4|220|218.6|
|Resistor 5|2.2|2.174|

4. The results obtained for Part 2.1 of this lab are shown in the table below.

**Table 4: Measured Currents**
|Current Label|Current Measured (mA)|
|----------|----------|
|I<sub>1</sub>|1.77|
|I<sub>2/3</sub>|0.18|
|I<sub>4</sub>|0.03|
|I<sub>5</sub>/I<sub>L</sub>|1.64|

5. The results obtained for part 2.2 of this lab are shown in the table below.

**Table 5: Voltage Comparisons**
|Voltage|Measured Voltage (V)|Calculated Voltage(V)|
|-----------|----------|----------|
|V<sub>1</sub>|8.200|8.266|
|V<sub>2</sub>|1.107|1.206|
|V<sub>3</sub>|2.431|2.648|
|V<sub>4</sub>|3.783|3.430|


**Table 6: Power Calculations**
|Circuit Element|Calculated Power(mW)|
|----------|----------|
|Source|2.196|
|R<sub>1</sub>|1.54|
|R<sub>2/3</sub>|0.6399|
|R<sub>4</sub>|0.05830|
|R<sub>5</sub>|5.865|

6. The results obtained for part 2.3 of this lab are shown in the table below.

**Table 7: Thevenin & Norton Equivalents**
||Measured Value|Calculated Value|
|----------|----------|----------|
|V<sub>th</sub>|9.69V|9.518V|
|I<sub>n</sub>|2.60mA|2.505mA|
|R<sub>th</sub>|3745&Omega;|3799&Omega;|

# Discussion
**Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?**

After constructing a circuit on the breadboard that included series and parallel resistors, we measured the current that flowed through each resistor to verify that our circuit complied with Kirchhoff’s Current Law. Kirchhoff’s Current Law states that the current entering a node must equal the current exiting the node. Thus, in the circuit below, I1 will be equal to the sum of I2/3, I4, and I5. According to the data in our table, the current entering the node is 1.77 amps and the current exiting is 1.79 amps. The small difference in numbers is likely due to equipment measurement error and non-ideal circuit components. Overall, our results are consistent with Kirchhoff’s Current Law.


**Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law?**

In the series-parallel circuit we measured and calculated the voltage across each resistor to verify Kirchhoff’s Voltage Law. Kirchhoff’s Voltage Law states that the total sum of all voltages in a closed loop circuit should be zero. Thus, the voltage across the power source, the 4.7 k&Omega; resistor, the 6.8 k&Omega; resistor, and the 15 k&Omega; resistor should sum to zero. The voltage source should be equal to the voltage drop across the resistors. From Table 5, V1, V2, and V3 should sum to approximately 12 V. The measured values sum to 11.783 V and the calculated values sum to 12.1199 V. These are very close to 12 V, which is an ideal value that does not account for internal resistance in the voltage source. The measured value is more accurate since it is smaller than the ideal voltage. Overall, these values are in agreement with Kirchhoff's Voltage Law.


**Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated?**

The equation for power is voltage multiplied by current. The power dissipated by each component is as follows:
* Power supply: P = (1.77 A)(12 V) = 21.24 Watts
* Resistor 1: P = (1.77 A)(8.2 V) = 14.514 Watts
* Resistor 2: P = (0.18 A)(2.431 V) = 0.19926 Watts
* Resistor 3: P = (0.18 A)(3.783 V) = 0.43758 Watts
* Resistor 4: P = (0.3 A)(3.783 V) = 0.11349 Watts
* Resistor 5: P = (1.58 A)(3.783 V) = 5.97714 Watts

The sum of the power dissipated by each resistor is 21.241 Watts which equals the power delivered by the power supply. This confirms that power and energy is conserved in our circuit.


**Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?**

According to this week's lab manual, written by Dr. Jarro,"Thevenin's theorem states that any circuit containing voltage and/or current sources and resistive elements can, when viewed from the outside world (through a load), be replaced by the series combination of an ideal voltage source Vth and a resistor Rth." Similarly, Norton current provides an equivalent current for a circuit. As seen in Table 7, our calculated RTH, IN, and VTH values were very close to the measured values. The Thevenin resistance only differed by 0.032 &Omega;, the Norton Current differed by 0.03 Amps, and the Thevenin voltage differed by 0.03 Volts. There is a very small numerical difference, which proves that the calculated vales were in agreement with the measured value. This confirms that Thevenin and Norton values can be used to simplify circuit analysis.


# Conclusion
The aim of this lab was learning soldering techniques and theorems that are essential in DC circuits. There was a learning curve involved with soldering, but we eventually determined that soldering is best done by tinning the soldering iron, heating the component, then feeding the tin. It is also crucial to double check that you are soldering the correct component to the correct location. We made the mistake of soldering a short circuit by connecting two ends of our circuit to power. 

Using a series and a series-parallel circuit, we were able to take resistance, current, and voltage measurements. From the measurements we gathered in this circuit, we verified theorems and laws that are crucial for studying DC circuits. One was Kirchhoff's Current Law. This states that the current exiting the node should be equal to the current entering. Both our measured currents and calculated currents agreed with this principle. The next law we verified was Kirchhoff's Voltage Law. This states that the voltage in any closed loop in a circuit should sum to zero. Our calculated and measured voltages proved this to be correct. We also learned that the power should be conserved in a circuit. The power supplied by a source should equal the power dissipated in circuit components. By calculating power (P = IV) for each component, we saw that the source supplied the exact number of Watts that were dissipated in total by our resistors. Finally, we learned how to calculate Thevenin voltage, Thevenin resistance, and Norton current. These values can simplify circuits by finding equivalent values that reduce the number of components you need to analyze. Our measured and calculated values agreed. Overall, this lab helped us refine our practical circuit building skills, as well as reinforce circuit principles.
