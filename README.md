# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

### DATE: 05-12-2026

### REGISTER NUMBER : 212224220094

### Aim: 
To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - 

Prompt patterns are different methods of designing prompts to obtain better responses from AI tools. Each pattern provides instructions in a different way. In this experiment, seven prompting techniques are used to generate solutions for an IoT-based smart manufacturing automation scenario. The generated responses are compared using different AI tools and evaluated based on predefined criteria.

 ## IDENTIFY PROMPT PATTERNS FOR EACH DESIGN ASPECT

 ## 1.Zero-shot Prompting
 
Meaning: Giving an instruction directly without providing examples.

## PROMPT

Act as a smart manufacturing consultant.

Explain how IoT devices and embedded controllers can be used to automate a manufacturing company.

Include the following points:
1. Real-time machine monitoring.
2. Predictive maintenance.
3. Production efficiency.
4. Energy consumption reduction.

Use simple English and provide practical examples.

## Chatgpt  Output

Automation of Manufacturing Using IoT and Embedded Controllers

Introduction: IoT devices and embedded controllers automate manufacturing processes, reduce human effort and improve productivity.

1. Real-Time Machine Monitoring: Sensors monitor machine temperature, speed and pressure. Example: Alerting workers when a machine overheats.

2. Predictive Maintenance: Sensors detect problems before machines break down. Example: Detecting unusual vibration in a machine and scheduling repairs.

3. Production Efficiency: Automated machines reduce errors and increase production speed. Example: Sensors count products on a conveyor belt.

4. Energy Consumption Reduction: IoT monitors electricity usage and switches off unused machines. Example: Automatically turning off idle machines to save power.

Conclusion: IoT devices and embedded controllers make manufacturing smarter, faster, safer and more cost-effective.

## Claude Output

Smart Manufacturing: IoT + Embedded Controllers

Idea: Sensors collect machine data. Controllers act on it. A dashboard shows it to people.

Real-time monitoring: Sensors track temperature, speed, and status live.

Example: A stopped CNC machine shows up on the dashboard instantly, so a technician is sent right away.

Predictive maintenance: The system warns before a failure.

Example: Rising motor vibration triggers an alert to replace the bearing during planned downtime.

Production efficiency: Data shows where time is lost.

Example: Counters reveal one slow packaging machine. Fixing its jam raises total output.

Energy reduction: Smart meters track power use per machine.

Example: Controllers switch off idle compressors at night, cutting electricity costs.

## 2.Few-shot Prompting

Meaning: Providing examples before asking the main question.

## PROMPT

You are an expert in IoT-based manufacturing automation.

Here are some examples:

Example 1:
Problem: Machines stop working unexpectedly.
Solution: Use IoT sensors to monitor machine conditions and identify possible failures.

Example 2:
Problem: High energy consumption.
Solution: Use smart energy monitoring devices to track and optimize electricity usage.

Now answer the following:

Problem: A manufacturing company experiences low production efficiency, frequent machine failures, and high energy consumption.

Suggest IoT-based solutions for these problems.

Present your answer in a table with Problem, IoT Solution, and Expected Benefit.

## Chatgpt output

Problem	IoT Solution	Expected Benefit

Low production efficiency	Use IoT sensors and embedded controllers to automate machines and monitor production.	Increases production speed and reduces human errors.

Frequent machine failures	Use IoT sensors to monitor temperature and vibration and predict machine failures.	Reduces machine breakdowns and maintenance costs.

High energy consumption	Use smart energy monitoring devices to track and control electricity usage.	Saves electricity and reduces operating costs.

## claude Output

Problem	IoT Solution	Expected Benefit

Low production efficiency	Install sensors and counters on machines to track output, cycle time, and idle time. Show live data on a dashboard (OEE tracking). Use controllers to auto-

adjust conveyor speed and balance the line.	Find bottlenecks fast, reduce idle time, and increase output by about 10-20%.

Frequent machine failures	Fit vibration, temperature, and current sensors on motors and critical parts. Use predictive maintenance software to send alerts before a breakdown.	Less 

unplanned downtime, lower repair cost, and longer machine life.

High energy consumption	Install smart energy meters on each machine. Use controllers to switch off idle equipment (e.g., compressors, lights) and run heavy loads in off-peak hours.	Lower 

electricity bills (often 10-15%) and a smaller carbon footprint.

## 3. Chain of Thought Prompting

Meaning: Asking AI to analyze a problem through logical steps before providing the final answer.

## PROMPT

Analyze the following manufacturing problem systematically.

A manufacturing company faces frequent machine breakdowns, low production efficiency, and high energy consumption.

Identify the major problems, explain the possible causes, suggest suitable IoT-based solutions, and provide the expected improvements.

Organize your explanation into clear steps and provide a final summary.

## chatgpt Output

Systematic Analysis of Manufacturing Problems Using IoT
Step 1: Identify the Major Problems
The manufacturing company faces three major problems:
1. Frequent machine breakdowns.
2. Low production efficiency.
3. High energy consumption.
Step 2: Identify the Possible Causes
- Machine breakdowns: Lack of regular maintenance and overheating.
- Low production efficiency: Manual operations, machine delays and human errors.
- High energy consumption: Machines running unnecessarily and electricity wastage.
Step 3: Suggest IoT-Based Solutions
Major Problem	IoT-Based Solution
Frequent machine breakdowns	Use IoT sensors to monitor temperature and vibration and predict failures.
Low production efficiency	Use smart sensors and embedded controllers to automate production.
High energy consumption	Use smart energy monitoring devices to track and reduce electricity usage.

Step 4: Expected Improvements
1. Machine breakdowns: Reduces unexpected failures and maintenance costs.
2. Production efficiency: Increases production speed and reduces human errors.
3. Energy consumption: Saves electricity and reduces operating costs.
Step 5: Final Summary
IoT technology helps manufacturing companies solve major production problems. It improves machine performance, increases productivity, reduces breakdowns and saves energy. Therefore, IoT-based automation makes manufacturing more efficient, reliable and cost-effective.

## claude output

Systematic Analysis: Smart Manufacturing Problem
Step 1: Identify the Major Problems
Frequent machine breakdowns
Low production efficiency
High energy consumption
Step 2: Possible Causes
Problem	Likely Causes
Machine breakdowns	Maintenance done only after failure; no early warning of wear, overheating, or vibration; poor lubrication or aging parts; operators unaware of machine condition
Low production efficiency	Hidden idle time and slow cycles; bottlenecks between machines; manual data collection with delays; unbalanced production lines; breakdowns causing stoppages
High energy consumption	Machines and compressors running idle; no visibility of power use per machine; poor motor efficiency; peak-hour usage; air or heat leaks

Key insight: These problems are connected. Breakdowns reduce efficiency, and inefficient or idle machines waste energy. Fixing one helps the others.

Step 3: IoT-Based Solutions

A. For breakdowns (predictive maintenance)

Install vibration, temperature, and current sensors on motors, pumps, and gearboxes.
Use software to detect abnormal trends and send alerts before failure.
Example: Rising bearing vibration triggers a replacement during planned downtime.

B. For low efficiency (real-time monitoring and control)

Fit counters and status sensors to track output, cycle time, and downtime.
Show live OEE (Overall Equipment Effectiveness) on a dashboard.
Use embedded controllers (PLCs) to auto-adjust conveyor speed and balance the line.
Example: Data reveals one slow packaging machine; fixing its jam raises line output.

C. For high energy use (smart energy management)

Install smart meters on each machine and on major loads.
Program controllers to switch off idle equipment and shift heavy loads to off-peak hours.
Example: Compressors shut down automatically at night when there is no production.
Step 4: Expected Improvements
Area	Expected Improvement
Breakdowns	30-50% fewer unplanned stoppages; lower repair costs; longer machine life
Efficiency	10-20% higher output; faster bottleneck detection; better planning
Energy	10-15% lower electricity cost; smaller carbon footprint

These are typical industry ranges. Actual results depend on the plant.

Step 5: Implementation Approach
Audit the plant and pick the most critical, failure-prone machines.
Run a pilot on one production line.
Track KPIs: downtime, OEE, and energy per unit produced.
Review results, then scale to the whole factory.
Final Summary

The company's three problems share a root cause: lack of real-time visibility and early warning. By adding IoT sensors, embedded controllers, and a central dashboard, the company can predict failures, remove production bottlenecks, and cut wasted energy. The result is less downtime, higher output, lower costs, and data-driven decision making. Starting with a small pilot reduces risk and proves value before full rollout.

## 4.Persona Pattern

Meaning: Assigning a specific role or personality to the AI before giving the task.

## PROMPT

Act as an experienced Industrial IoT Engineer with 10 years of experience in smart factory automation.

Your task is to design an IoT-based automation solution for a manufacturing company.

Explain how IoT sensors, embedded controllers, and monitoring systems can improve production efficiency, predict machine failures, and reduce energy consumption.

Provide practical recommendations using simple English.

## chatgpt output

IoT-Based Automation Solution for a Manufacturing Company
1. Introduction
IoT-based automation uses smart sensors, embedded controllers and monitoring systems to automate manufacturing processes. It helps improve production efficiency, predict machine failures and reduce energy consumption.
2. Proposed IoT-Based Solutions
A. Improving Production Efficiency
- Install IoT sensors to monitor machine speed and production output.
- Use embedded controllers to control machines automatically.
- Monitor production activities through a central dashboard.
Example: Sensors count products moving on a conveyor belt and identify production delays.

Benefit: Increases production speed and reduces human errors.
B. Predicting Machine Failures
- Install temperature and vibration sensors on machines.
- Collect machine performance data continuously.
- Use monitoring software to identify unusual changes.
- Send alerts before machines break down.
Example: If a machine produces unusual vibrations, the system alerts the maintenance team.

Benefit: Reduces unexpected breakdowns and repair costs.
C. Reducing Energy Consumption
- Install smart energy meters to monitor electricity usage.
- Identify machines that consume more power.
- Use embedded controllers to switch off unused machines.
- Monitor energy consumption through a dashboard.
Example: Automatically switching off idle machines to save electricity.

Benefit: Reduces electricity bills and energy wastage.
3. Main Components Required
Component	Function
IoT Sensors	Collect machine data such as temperature, speed and vibration.
Embedded Controllers	Control machines and process sensor data.
Internet Connectivity	Transfers data to monitoring systems.
Cloud Platform	Stores and analyzes machine data.
Monitoring Dashboard	Displays machine status, alerts and energy usage.

4. Practical Recommendations
1. Install sensors on all important machines.
2. Use embedded controllers for automatic machine control.
3. Connect machines to a central monitoring dashboard.
4. Set alerts for abnormal temperature and vibration.
5. Monitor electricity usage regularly.
6. Schedule maintenance based on machine condition.
5. Expected Improvements
- Increased production efficiency.
- Reduced machine breakdowns.
- Lower maintenance costs.
- Reduced electricity consumption.
- Improved product quality.
- Better use of resources.
6. Conclusion
IoT-based automation helps manufacturing companies operate smarter and faster. By using IoT sensors, embedded controllers and monitoring systems, companies can improve production, predict machine failures and save energy. This makes the factory more productive, reliable and cost-effective.

## Claude output

IoT-Based Automation Design for a Manufacturing Plant
1. System Architecture (4 Layers)
Layer	Components	Role
Sensing	Vibration, temperature, current, pressure sensors; counters; smart energy meters	Collect machine data
Control	PLCs, ESP32/STM32 microcontrollers	Read sensors, act instantly, control machines
Communication	Modbus, OPC-UA, MQTT, Wi-Fi/Ethernet, industrial gateway	Move data safely to the system
Monitoring & Analytics	Local server or cloud, dashboard (Grafana/SCADA), alert system	Show data, send alerts, find trends

Data flow: Sensor → Controller → Gateway → Dashboard → Alert/Action

2. Improving Production Efficiency
What to install: Cycle counters and status sensors on each machine.
What it does: Tracks output, speed, and idle time. Dashboard shows live OEE.
Automation: PLC adjusts conveyor speed to balance the line and stops feeding a jammed machine.
Example: A bottle-filling line shows 18% idle time at the capper. Fixing a feeder issue raises output by 12%.
3. Predicting Machine Failures
What to install: Vibration and temperature sensors on motors, pumps, gearboxes; current sensors on drives.
What it does: Learns normal behavior, then alerts on abnormal trends.
Simple rules to start:
Warning when vibration is 20% above baseline
Alarm when motor temperature passes the safe limit
Alert when motor current slowly rises (wear or overload)
Example: Bearing vibration rises for two weeks. The team replaces it in a planned stop, avoiding a 6-hour breakdown.
4. Reducing Energy Consumption
What to install: Smart meters on main feeders, compressors, and large motors.
Automation:
Auto-shutoff of idle machines, lights, and compressors
Variable frequency drives (VFDs) to match motor speed to load
Shift heavy loads to off-peak hours
Alert for compressed air leaks (pressure drop at idle)
Example: Switching off idle compressors at night saves 10-15% of electricity.
5. Practical Recommendations
Start small: Pilot one line with 5-10 critical machines.
Use existing machines: Add clamp-on current sensors and retrofit gateways instead of replacing equipment.
Keep safety separate: Safety functions (emergency stops) must stay on dedicated hardwired safety circuits, not IoT.
Secure the network: Separate the factory network from office IT, use encryption, strong passwords, and regular updates.
Use open standards: MQTT and OPC-UA avoid vendor lock-in.
Process locally first: Let controllers handle fast decisions on-site; send only needed data to the cloud.
Train the team: Operators and technicians must understand alerts and act on them.
Track KPIs: Downtime, OEE, mean time between failures (MTBF), and energy per unit.
6. Rollout Plan
Phase	Time	Action
1. Audit	Weeks 1-3	Identify critical machines and loss points
2. Pilot	Months 2-4	Install sensors, controllers, and dashboard on one line
3. Review	Month 5	Check KPIs, tune alert limits
4. Scale	Months 6-12	Expand to the whole plant
7. Expected Results
30-50% fewer unplanned breakdowns
10-20% higher production efficiency
10-15% lower energy cost
Payback often within 12-24 months (varies by plant)

## 5.Reverse Prompting

Meaning: Giving AI a desired output or result and asking it to generate the prompt that could produce that result.

## PROMPT

Consider the following desired output:

"A smart manufacturing system uses IoT sensors to monitor machine temperature and vibration. Embedded controllers collect sensor data and identify abnormal conditions. The system sends alerts before machine failures occur, reducing downtime and improving production efficiency."

Your task is to reverse-engineer this output.

Generate a detailed AI prompt that could produce an answer similar to the given output.

The generated prompt should include the role, context, task, constraints, and expected output format.

## chatgpt output

Reverse-Engineered AI Prompt
Role: Act as an expert IoT engineer specializing in smart manufacturing automation.

Context: A manufacturing company wants to improve machine performance and reduce unexpected machine failures using IoT technology.

Task: Explain how IoT sensors and embedded controllers can be used to monitor machine conditions and predict possible failures.

Constraints:
1. Use simple and understandable English.
2. Explain the role of IoT sensors and embedded controllers.
3. Include machine temperature and vibration monitoring.
4. Explain how alerts help prevent machine failures.
5. Focus on reducing downtime and improving production efficiency.
Expected Output Format:
Write one short paragraph of approximately 50–60 words explaining the smart manufacturing system, its working process and benefits.

## claude output

ROLE: Industrial IoT consultant.

CONTEXT: A factory suffers from unexpected machine breakdowns and wants
a simple explanation of IoT-based predictive maintenance.

TASK: Describe how a smart manufacturing system works: sensors monitor
temperature and vibration, embedded controllers detect abnormal
conditions, and early alerts reduce downtime and improve efficiency.

CONSTRAINTS: Simple English, no jargon, no examples or statistics,
present tense, maximum 60 words.

OUTPUT FORMAT: One plain-text paragraph of 3 sentences (system and
sensors, controller function, alerts and benefits). No bullets or headings.

## 6.Graph Prompting
Meaning: Presenting information through connected concepts, nodes, and relationships.

## PROMPT

Create a graph-based representation of an IoT-based smart manufacturing automation system.

Include the following nodes:

1. IoT Sensors
2. Embedded Controllers
3. Data Collection
4. Real-Time Monitoring
5. Predictive Maintenance
6. Machine Performance
7. Energy Optimization

Connect the nodes using meaningful relationships.

Explain how information flows between these components.

Present the result as a simple flowchart using arrows and provide a short explanation.

## chatgpt output

Graph-Based Representation of IoT-Based Smart Manufacturing System
1. Flowchart
       [IoT Sensors]
             |
             ↓
  [Embedded Controllers]
             |
             ↓
      [Data Collection]
             |
             ↓
   [Real-Time Monitoring]
        /       |       \
       ↓        ↓        ↓
[Predictive] [Machine] [Energy
[Maintenance] [Performance] [Optimization]
       |         |         |
       ↓         ↓         ↓
 Prevent     Improve    Reduce
 Failures   Production  Electricity
2. Information Flow Explanation
1. IoT Sensors: Collect machine temperature, vibration and energy data.
2. Embedded Controllers: Process sensor data and control machines.
3. Data Collection: Collect and store information from different machines.
4. Real-Time Monitoring: Displays machine conditions continuously.
5. Predictive Maintenance: Detects possible failures before they happen.
6. Machine Performance: Helps improve production speed and efficiency.
7. Energy Optimization: Monitors electricity usage and reduces energy wastage.
3. Conclusion
IoT-based smart manufacturing connects sensors, controllers and monitoring systems to automate factory operations. It reduces machine failures, improves production efficiency and saves energy.

## claude output

IoT Smart Manufacturing: Graph Representation
Flowchart
   [1. IoT Sensors]
          │  raw signals (temperature, vibration, power)
          ▼
 [2. Embedded Controllers]  ◄─────────────────────────┐
          │  filtered data                            │
          ▼                                           │
   [3. Data Collection]                               │
        │            │                                │
 live data      historical data                       │
        ▼            ▼                                │
[4. Real-Time]  [5. Predictive                        │
  Monitoring]    Maintenance]                         │
        │            │                                │
  status, output   failure alerts                     │
        └─────┬──────┘                                │
              ▼                                       │
    [6. Machine Performance]                          │
              │  load and idle-time data              │
              ▼                                       │
    [7. Energy Optimization] ─────────────────────────┘
              control commands (feedback loop)
Edge List (Relationships)
From	To	Relationship
IoT Sensors	Embedded Controllers	send raw signals
Embedded Controllers	Data Collection	send processed data
Data Collection	Real-Time Monitoring	supplies live data
Data Collection	Predictive Maintenance	supplies historical trends
Real-Time Monitoring	Machine Performance	shows status and output
Predictive Maintenance	Machine Performance	prevents failures, reduces downtime
Machine Performance	Energy Optimization	shows load and idle time
Energy Optimization	Embedded Controllers	sends commands (e.g., switch off idle machines)

## 7.Active Prompting

Meaning: Asking AI to identify missing information and ask relevant questions before generating the final solution.

## PROMPT

Act as an IoT manufacturing consultant.

A manufacturing company wants to implement an IoT-based automation system to improve production efficiency, reduce machine downtime, and save energy.

Before suggesting a solution, identify the important information that is missing from the problem.

Ask me five relevant questions about the factory, machines, sensors, production process, and energy usage.

After receiving my answers, prepare a suitable IoT-based smart manufacturing automation solution.

## chatgpt output

Before designing the IoT-based smart manufacturing automation system, I need some information about the factory. These five questions will help me suggest a suitable solution.
Five Questions
1. Factory Details

What type of manufacturing company is it?

Example: Automobile, textile, food processing, electronics or plastic manufacturing.

2. Machine Details

What types of machines are used in the factory, and do they experience frequent breakdowns?

Example: Motors, conveyor belts, drilling machines or cutting machines.

3. Sensor Requirements

Are IoT sensors already installed, or does the factory need new sensors?

Example: Temperature sensors, vibration sensors, pressure sensors and smart energy meters.

4. Production Process

How is production currently managed?
- Manual operation
- Semi-automatic operation
- Fully automatic operation
5. Energy Usage

What is the main energy-related problem?

Example: High electricity bills, machines running unnecessarily or excessive power consumption.

## claude output

Missing Information: Five Key Questions

Before I design the solution, I need to understand your plant. Please answer these five questions:

Factory: What type of products do you make, and how big is the plant (number of production lines, machines, and shifts per day)?
Machines: What are your most critical machines (e.g., CNC, motors, conveyors, compressors)? How old are they, and do they have PLCs or digital controls, or are they fully manual or older models?
Sensors and connectivity: Do you have any sensors, SCADA, or data systems today? What is your network situation (Wi-Fi, Ethernet, or none), and do you prefer cloud or on-site data storage?
Production process: Where do you see the biggest losses: breakdowns, slow cycles, waiting between stages, or quality rejects? How many hours of unplanned downtime do you have per month?
Energy usage: What is your monthly electricity bill or consumption? Do you know which machines use the most power, and do you have peak and off-peak tariffs?


## Rubric Evaluation Results

AI Tool	Accuracy	Clarity	Completeness	Relevance	Organization	Total

**ChatGPT**	33	34	33	35	32	167

**Claude**	35	34	35	35	33	172

**Maximum Score: 175**

**Comparative Evaluation**

Prompt Pattern	ChatGPT Result	Claude Result

Zero-shot	Simple explanation with examples	Clear explanation with practical examples

Few-shot	Problem-solution-benefit table	Detailed solutions and benefits

Chain of Thought	Step-by-step analysis	Detailed analysis with implementation

Persona	IoT engineer-based solution	Industrial automation recommendations

Reverse	Generated structured prompt	Generated structured prompt

Graph	Simple flowchart	Detailed flowchart with relationships

Active	Five requirement-based questions	Five detailed technical questions


## Conclusion

The seven prompting techniques were successfully implemented using ChatGPT and Claude for the IoT-based smart manufacturing automation use case. The generated responses were compared and evaluated using the rubric-based evaluation method. Claude scored 172/175, while ChatGPT scored 167/175. Both AI tools generated relevant responses, with Claude achieving a slightly higher evaluation score.





# Result: 
The various types of Prompts are executed successfully with generated the report.
