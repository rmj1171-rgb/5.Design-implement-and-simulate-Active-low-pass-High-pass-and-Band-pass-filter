# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**AIM:**
To design and obtain the frequency response of i)	First order Low Pass Filter (LPF) ii)	First order High Pass Filter (HPF) iii)	Band pass filter and also simulate it using LT-Spice.

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range
1.	Function Generator	3 MHz
2.	DSO	30 MHz
3.	Dual RPS	(0 – 30) V
4.	Op-Amp	µA741
5.	Bread Board	
6.	Resistors	1.6K,10K,5.86K,38.8K,7.9K
7.	Connecting wires and probes	As required
8.  LT SPICE software

**THEORY:**

**LOW PASS FILTER**

A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.
 
**HIGH PASS FILTER**

The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op-amp.

**BAND PASS FILTER**

A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

**DESIGN:LPF & HPF**

Given: fH = 1 KHz = 1/ (2πRC)
Let C = 0.1 µF, R = 1.6 KΩ
For n = 2, α (damping factor) = 1.414, Passband gain = Ao = 3 - α =3 – 1.414 = 1.586.
Transfer function of second order butterworth LPF as:
H(s) = 1.586/S2 + 1.414 s + 1
Now	Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586
Let Ri = 10 KΩ, then Rf = 5.86 KΩ

**DESIGN: BAND PASS FILTER**

Design a BPF to pass a band of 400Hz to 2KHz with a pass band gain of 4.
1.	Select the highest cut-off frequency of LPF as fH = 10 KHz and the lowest cut-off frequency of HPF as fL = 1 KHz.
2.	Design the HPF first by taking fL = 1KHz. Assume the value of C < 1μf.
3.	 Let C = 0.1μf.
4.	Calculate R from the expression. Given: fH = 2KHz = 1/ (2πR1C1)
5.	Let C1 = 0.1 µF, R1 = 7.9 KΩ
Given: fL = 400Hz = 1/ (2πR2C2)
Let C2 = 0.1 µF, R2 = 39.8 KΩ
Pass band Gain=4
Now		Ao = 1 + (Rf / R1) 2-1=(Rf / Ri)
Ri = Rf
Let Ri = Rf = 10 KΩ


**PROCEDURE - (LPF & HPF):**

1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 
**BAND PASS FILTER**

1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 

**LPF:**
  **CIRCUIT DIAGRAM**
<img width="1280" height="775" alt="649ec95f-36d2-4575-8a3f-091d7f6848fa" src="https://github.com/user-attachments/assets/a73bfdaf-8e6b-426c-8b6b-8818c69acf15" />


  **MODEL GRAPH:**
<img width="1214" height="519" alt="570ec922-6e35-456c-8df3-a07715ce0d4d" src="https://github.com/user-attachments/assets/ea3facb6-ba43-43f5-b7a7-33995878d347" />


  **TABULATION:**
 <img width="1280" height="776" alt="7264495e-e537-4090-8506-4aaa950ea5b8" src="https://github.com/user-attachments/assets/82e2c4bd-0bf4-4472-81bb-82234d55b7d1" />

  **GRAPH:**
  <img width="1156" height="867" alt="46aa2a99-f103-4062-9a44-c668cddd50d4" src="https://github.com/user-attachments/assets/2d0925f4-5cb0-4af2-9738-faa70e3355ef" />


**HPF:**
  **CIRCUIT DIAGRAM**
   <img width="1280" height="984" alt="1dea4b17-ffa8-48fc-b8ac-6d6f9413bfed" src="https://github.com/user-attachments/assets/940be9b3-2cdf-4059-a4ba-4718645d2cdd" />


  **MODEL GRAPH:**
  <img width="1210" height="564" alt="5d9e9959-5c1b-4d43-b07d-78c2007f95eb" src="https://github.com/user-attachments/assets/2f9fd3ce-30fa-410b-b03f-7a6f79c0abcd" />


  **TABULATION:**
  <img width="1280" height="698" alt="aa537d78-849c-43d9-b5d5-4a095d5f7a3b" src="https://github.com/user-attachments/assets/5779f614-fd19-4ac5-a32a-da9947991f1e" />

 **GRAPH:**
 <img width="1280" height="969" alt="4514cffa-e3bd-426f-889b-727ff2874257" src="https://github.com/user-attachments/assets/a7c20c9f-284b-48c6-92d9-ada7d903617d" />


  **BPF:**
  **CIRCUIT DIAGRAM:**
   <img width="1198" height="603" alt="55a6ad7b-3249-4a88-b466-5b39ee422d88" src="https://github.com/user-attachments/assets/3b428905-1042-4089-87b3-7c64d34a6c95" />


  **MODEL GRAPH:**
   <img width="1135" height="567" alt="c8d1d441-cb0c-41fb-9c08-db1838a8d031" src="https://github.com/user-attachments/assets/d8acdeb6-b1d0-42c5-8be9-c719e4dc650f" />


  **TABULATION:**
  <img width="1280" height="806" alt="497cd663-455c-40ad-b767-ef06f3fc5804" src="https://github.com/user-attachments/assets/5ab3d8c3-6493-4e8c-8871-bd28fb80dd52" />


 **GRAPH:**
 <img width="1280" height="991" alt="08db5aaa-ccbf-4d3e-8260-d28156713ffc" src="https://github.com/user-attachments/assets/13ee0bca-4cd1-4e3d-b5d6-f10790e2ebc3" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform:**
  **LPF:**
  <img width="985" height="1280" alt="f4d9e203-6c7f-46ac-a6b3-89bbdcbd798f" src="https://github.com/user-attachments/assets/b9e4867f-b5c7-46bc-a503-ae8985e3990c" />
  <img width="976" height="1280" alt="b7bab521-506d-46d3-8c35-8ed4dddb47f5" src="https://github.com/user-attachments/assets/3f4dc1db-d7b3-4bca-a4cb-82516900a557" />

  **HPF:**
  <img width="992" height="1280" alt="ee7b58b1-ffd2-4592-ba49-0358eccf2d11" src="https://github.com/user-attachments/assets/4846876c-5b41-47eb-967f-4b95c8df16bb" />
  <img width="968" height="1280" alt="deae9d3e-37e5-45d1-b113-7f3a511a6f6e" src="https://github.com/user-attachments/assets/4bfe9c9a-88ec-483b-abce-6b19618955f2" />


  **BPF:**
  <img width="971" height="1280" alt="5c9cf695-9d5e-427e-a3e1-971a715e7d7d" src="https://github.com/user-attachments/assets/2e991711-4bdc-475b-9578-f14c743a260b"  />
  <img width="988" height="1280" alt="922900b2-3aae-4cbd-8b21-a85e04c402f2" src="https://github.com/user-attachments/assets/eb03f23f-9036-4a4f-92d1-1f99c12f50e8" />

  

**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
