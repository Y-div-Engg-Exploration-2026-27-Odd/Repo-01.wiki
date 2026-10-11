<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
  
**NEED STATEMENT: SHOE POLISHING MACHINE**

**3.1 QUESTION AND ANSWER**

| Sl.no | Question | Answer | Objective | Function | Constraint |
|---|---|---|---|---|---|
| 1 | How does the machine know when to start and stop automatically? | It utilizes infrared (IR) proximity sensors or photoelectric switches. When a user inserts their foot, the beam is interrupted, triggering the controller to start the motors. A pre-programmed timer cuts the power after the cycle ends. | | yes | |
| 2 | What mechanism prevents the machine from applying too much polish? | The machine uses a solenoid valve or a mechanical pressure-valve dispenser. It releases a strictly metered dose (e.g., 0.5 ml) per cycle, ensuring the shoe is not oversaturated. | | yes | |
| 3 | Can the same machine polish both black and brown shoes? | Standard commercial models use dual-sided sections with dedicated brushes and separate polish dispensers for black and neutral/brown creams to prevent color cross-contamination. | | yes | |
| 4 | What safety features are integrated into the machine? | It features an auto-shutoff thermal overload protector on the motor to prevent overheating, and a torque-limiter that stops the brushes immediately if excessive pressure is applied, preventing foot injuries. | yes | | |
| 5 | How does the machine handle different shoe sizes and shapes without crushing them? | The machine uses spring-loaded brush mounts or flexible suspension systems. When a user inserts their foot, the brushes physically yield and conform to the contours of that specific shoe size, applying uniform pressure without exerting excessive force. | | yes | |
| 6 | What happens if someone wears canvas sneakers or suede shoes? Will the machine damage them? | Coarse nylon cleaning brushes can fray suede and fabric. Advanced commercial models feature a manual selector switch or a visual warning label advising users to only use the machine on smooth leather, synthetic leather, or vinyl shoes. | | | yes |
| 7 | How is the waste dirt and old polish managed inside the machine? | The base of the housing includes a removable rubber collection mat directly beneath the cleaning brushes. This catches falling dirt, dust, and dried polish flakes, allowing maintenance staff to slide it out and clean it easily. | | yes | |
| 8 | Why are DC motors generally preferred over AC motors for the brush rotation? | DC motors offer high startup torque and excellent speed control. This allows the machine to maintain a steady rotation speed even when the user presses their shoe firmly against the brush, preventing the motor from stalling under heavy friction. | | | yes |
| 9 | How does the machine ensure the shoe polish does not dry up and clog the dispensing nozzle? | The machine utilizes a sealed air-tight cartridge system alongside a specialized non-drip rubber nozzle tip. The pressure from the electromechanical valve keeps the cream moving, preventing air exposure that causes solidification. | | yes | |
| 10 | What type of maintenance does the automatic shoe polishing machine require? | It requires regular maintenance including refilling the polish reservoir, washing or replacing the microfiber buffing wheels when they become saturated, and emptying the internal dust collection tray. | yes | | |
| 11 | Can the machine handle wet shoes during rainy seasons? | No, standard machines are designed for dry dirt. Moisture reduces the effectiveness of the polish and can cause the coarse brushes to smudge mud instead of clearing dust. Users are advised to dry their shoes first. | | | yes |
| 12 | How long do the buffing and cleaning brushes last under heavy usage? | High-grade industrial nylon and microfiber brushes typically last between 5,000 to 10,000 polishing cycles before showing wear that requires replacement. | | | yes |
| 13 | Is there a risk of the polish staining a user's trousers or socks during operation? | No, the dispenser nozzle is strategically positioned deep inside the lower bay facing downward, and the machine includes clear structural side-guards to confine the spray directly to the lower leather upper of the shoe. | | | yes |
| 14 | What is the average power consumption of the machine per single polishing cycle? | Because a single cycle only lasts about 60–90 seconds, the energy consumption is very low, typically around 40 to 100 Watts, which is equivalent to running a standard household light bulb for a brief moment. | | | yes |
| 15 | How does the machine handle shoe laces to prevent them from getting caught in the spinning brushes? | The machine relies on structural design and safety warnings. The rotating brushes are positioned at an angle that targets the sides and toe of the shoe, and a warning label instructs users to tuck in their laces before insertion. | | | yes |
| 16 | What material is typically used for the machine's external housing, and why? | The outer chassis is usually made from heavy-duty ABS plastic or stainless steel. This provides a robust, rust-resistant casing that can withstand accidental kicks, heavy foot traffic, and frequent chemical contact with polish formulas without corroding. | | | yes |
| 17 | How does the machine control the exact rotation speed of the brushes? | It uses a Pulse Width Modulation (PWM) controller linked to the main circuit board. This electronic controller regulates the electrical voltage sent to the motor, keeping the brush speed constant regardless of whether light or heavy pressure is applied by the shoe. | | yes | |
| 18 | What is the main structural difference between the cleaning brush and the buffing brush? | The cleaning brush uses stiff nylon bristles designed to physically scrape off caked-on dirt and dried mud. The buffing brush uses soft wool or microfiber loops designed to spread the polish evenly and generate the friction needed for a high-gloss shine. | | yes | |
| 19 | Can an automatic shoe polishing machine handle high-heeled shoes or boots? | Most standard machines are designed for flat shoes (like loafers, oxfords, or sneakers) because the height clearance of the docking bay is limited. Inserting high heels or tall boots is not recommended as they can jam against the upper housing or miss the sensors. | | | yes |
| 20 | What type of sensor is used if the machine needs to display the remaining polish level? | It uses an ultrasonic distance sensor or an optical sensor mounted inside the cream reservoir tank. When the liquid level drops below a set benchmark, the sensor triggers a flashing LED indicator light on the external dashboard to alert maintenance staff. | | yes | | 

**3.2 BASIC SURVEY AND REQUIREMENTS**

1 Weight of machine The machine should be lightweight and easy to carry.
2 Number of operations The machine should polish shoes continuously for at least 8–10 operations.
3 Cost The machine should be built within a minimum budget.
4 Number of shoes to be polished The machine should polish at least 2 shoes per operation efficiently.
5 Materials to be used Materials should be durable, lightweight, and non-toxic.
6 Power consumption The machine should consume minimum electrical power.
7 Safety The machine should be safe and easy to operate.
8 Polishing quality The machine should provide uniform and effective polishing.
9 Maintenance The machine should be easy to clean and maintain.
10 Time required The machine should polish shoes in less time than manual polishing.
15 Relay or motor driver Switches the motor on and off
16 Electrical wires Connects the electrical components
17 Power switch and fuse Provides switching and electrical protection
18 Nuts, bolts and washers Fastens the machine components
19 Shafts and couplings Transmit rotary motion to the brushes
20 Protective cover Covers moving parts

**3.3 IDENTIFYYING CLIENT'S OBJECTIVES**

High efficiency: polishes at least one shoe per cycle of 30–45 seconds, and works continuously for a full demonstration session
User-friendliness: simple push-button operation, with an alert (buzzer/LED) when the cycle is complete
Portability: lightweight, easy to carry, and no larger than 40 cm × 40 cm
Affordability: build cost within ₹1,500–2,000
Safety: runs on a 12V DC supply, and doesn't dispense excess polish when the shoe is already coated
Hygiene and accuracy: cleans and shines shoes accurately and hygienically

**PROBLEM DEFINITION VERSION 1.1**
shoe polishing machine is a device designed to clean, polish, and improve the shine of shoes with minimum manual effort. The main problem is that polishing shoes manually takes time and effort, and it can produce uneven results.

**3.4 IDENTIFY CONSTRAINTS**

Budget: ₹1,500–2,000
Power: 12V DC supply
Size: maximum footprint of 40 cm × 40 cm
Cycle: at least one shoe per cycle, 30–45 seconds
Operation: runs continuously for a full demonstration session
Time: finished within the academic semester
Components: off-the-shelf parts only, and the machine is built, not bought

**PROBLEM DEFINATION VERSION 1.2**
Design a shoe polishing machine that cleans and shines shoes accurately and hygienically. It should be lightweight, easily portable and user-friendly. It must not exceed a footprint of 40 cm × 40 cm and should polish at least one shoe per cycle (30–45 seconds). The budget to build should not exceed ₹1,500–2,000. It should operate safely on a 12V DC power supply and work continuously for a full demonstration session.


**3.5 ESTABLISH FUNCTIONS**


1.Detect shoe presence

2.Secure/hold the shoe

3.Apply polish

4.Regulate polish (avoid excess)

5.Buff and shine

6.Control motion/timing

7.Indicate cycle complete

**PROBLEM DEFINITION VERSION 1.3**

Design a semi-automatic shoe polishing machine, which is able to clean and shine shoes accurately and hygienically. The machine should be lightweight, easily portable and user-friendly. The machine must not exceed a footprint of 40cm x 40cm, and should be able to polish at least one shoe per cycle (30–45 seconds each). The budget to build should not exceed Rs. 1,500–2,000. The machine should operate safely on a 12V DC power supply and should work continuously for a full demonstration session. The machine should alert the user once the polishing cycle is complete, and should not dispense excess polish in case the shoe is already sufficiently coated.


