# Ex.No.10
**Content Creation (Reports, Articles, Case Studies, etc.) Using Prompt Patterns**

## Date:07-12-2026
## Reg. No.:212224040255

## Aim:
To demonstrate how various prompting techniques (query decomposition, decision-making, semantic filtering, etc.) can be employed to create content such as reports, articles, case studies, or creative works like comic books, using ChatGPT or similar models. The objective is to highlight how different prompt structures affect the content's quality, coherence, and structure.


## AI TOOLS REQUIRED

- ChatGPT
- Arduino IDE
- Microsoft Word or Google Docs

## 1. INTRODUCTION TO PROMPT PATTERNS

Prompt patterns are structured instructions used to guide AI models to generate relevant, accurate, and organized content.

The following prompt patterns are explored:

1. **Query Decomposition:** Divides a complex request into smaller tasks.
2. **Decision Making:** Helps AI select the most suitable option from multiple alternatives.
3. **Answer Engineering:** Controls the structure and format of the generated response.
4. **Fact Checklist:** Requests verification of technical details and identifies uncertain information.
5. **Tail Generation:** Extends an existing explanation with additional relevant information.
6. **Menu Actions:** Provides different actions or choices for the AI to perform.
7. **Semantic Filter:** Controls the tone, language, relevance, and complexity of the generated content.

## 2. SELECTED CONTENT GENERATION SCENARIOS

### Scenario 1: Educational Report on Obstacle-Avoiding Robot

**Topic:** How to Design an Obstacle-Avoiding Robot Using Arduino

**Objective:** To generate an educational report explaining the components, working principle, circuit connections, and programming concepts involved in designing an obstacle-avoiding robot.

### Scenario 2: Technical Case Study on Robotics Design

**Topic:** Development of a Beginner-Friendly Obstacle-Avoiding Robot Using Arduino

**Objective:** To create a technical case study describing the design requirements, component selection, implementation approach, challenges, and expected results of a basic obstacle-avoiding robot.

# SCENARIO 1 – EDUCATIONAL REPORT ON OBSTACLE-AVOIDING ROBOT

## 3. FIRST DRAFT – BASIC PROMPT

**Prompt:**

"Write a short educational report about an obstacle-avoiding robot using Arduino. Explain how it works and mention the components required."

**Generated First Draft:**

An obstacle-avoiding robot is an autonomous robotic vehicle that detects obstacles in its path and changes direction to avoid collisions. It can be developed using an Arduino microcontroller, an ultrasonic sensor, a motor driver, DC motors, and wheels.

The ultrasonic sensor measures the distance between the robot and nearby objects. Arduino processes the sensor readings and controls the motors through the motor driver. When an obstacle is detected, the robot stops and changes its direction.

This type of robot is useful for learning robotics, automation, and sensor-based control systems.

## 4. REFINED PROMPT – QUERY DECOMPOSITION AND DECISION MAKING

**Prompt:**

"Act as a robotics educator. Prepare an educational report about an Arduino-based obstacle-avoiding robot.

First, divide the task into these sections:

1. Introduction to obstacle-avoiding robots.
2. Required hardware components.
3. Functions of each component.
4. Working principle.
5. Basic circuit design.
6. Programming logic.
7. Applications and limitations.

Use an Arduino Uno, HC-SR04 ultrasonic sensor, L298N motor driver, and two DC motors as the proposed design.

Explain why these components are suitable for a beginner-level prototype. Mention any assumptions clearly."

**Generated Refined Content:**

### Educational Report: Obstacle-Avoiding Robot

**Introduction:**

An obstacle-avoiding robot is a mobile robot that detects objects in front of it and changes its movement to avoid collisions. It demonstrates the integration of sensors, microcontrollers, motors, and programming.

**Required Components:**

| Component | Function |
|---|---|
| Arduino Uno | Controls the robot |
| HC-SR04 sensor | Measures distance |
| L298N motor driver | Controls motor direction |
| DC motors | Move the robot |
| Wheels | Support movement |
| Battery | Supplies electrical power |
| Jumper wires | Connect components |

**Working Principle:**

1. The ultrasonic sensor sends sound waves.
2. The waves reflect from nearby objects.
3. The sensor measures the time taken for the echo to return.
4. Arduino calculates the approximate distance.
5. If an obstacle is detected within the selected threshold, the controller stops the robot and executes an avoidance movement.

**Programming Logic:**

- Start the robot.
- Measure the distance.
- Check whether an obstacle is nearby.
- If the path is clear, move forward.
- If an obstacle is detected, stop and change direction.
- Repeat the process.

**Applications:**

- Robotics education.
- Automation demonstrations.
- Autonomous vehicle prototypes.
- Sensor-based navigation experiments.

## 5. ADVANCED PROMPT – ANSWER ENGINEERING AND FACT CHECKLIST

**Prompt:**

"Create a detailed educational report on an Arduino-based obstacle-avoiding robot.

Use the following structure:

1. Abstract.
2. Introduction.
3. Objectives.
4. Hardware requirements.
5. Working principle.
6. System operation.
7. Programming approach.
8. Applications.
9. Limitations.
10. Safety precautions.
11. Conclusion.

Include a component table and a numbered explanation of the robot's operation.

Fact-checking requirements:

- Explain the ultrasonic distance measurement correctly.
- Distinguish the Arduino controller from the motor driver.
- Do not invent voltage, current, or sensor specifications.
- Mention that the circuit connections depend on the selected module.
- Identify technical information that requires verification before implementation.

Use simple technical English suitable for engineering students."

**Generated Final Educational Content:**

### Educational Report: Design of an Obstacle-Avoiding Robot Using Arduino

**Abstract:**

An obstacle-avoiding robot is an autonomous mobile system designed to detect nearby objects and modify its movement to avoid collisions. This report explains a beginner-level robot design using Arduino Uno, an ultrasonic sensor, a motor driver, and DC motors.

**Introduction:**

Robotics combines mechanical systems, electronics, sensors, and programming. Obstacle avoidance is an important concept in mobile robotics because it allows a robot to respond to its surroundings without continuous human control.

**Objectives:**

- To understand basic mobile robotics.
- To detect obstacles using an ultrasonic sensor.
- To control DC motors using a microcontroller and motor driver.
- To implement a simple obstacle-avoidance algorithm.

**Hardware Requirements:**

| Component | Purpose |
|---|---|
| Arduino Uno | Main controller |
| HC-SR04 | Distance measurement |
| L298N | Motor control |
| Two DC motors | Robot movement |
| Wheels and chassis | Mechanical structure |
| Battery | Power supply |

**System Operation:**

The ultrasonic sensor measures the distance to an object by transmitting sound pulses and receiving their echoes. Arduino processes the measured distance and decides whether the robot should continue forward or avoid the obstacle.

**Programming Approach:**

The control program repeatedly measures the distance. When the measured distance is greater than the selected threshold, the robot moves forward. When an obstacle is detected within the threshold, the robot stops and performs a programmed turning action.

**Applications:**

- Educational robotics projects.
- Autonomous navigation demonstrations.
- Basic automation experiments.
- Robotics programming practice.

**Limitations:**

- Ultrasonic readings may be affected by object shape and surface characteristics.
- The robot may not detect every type of obstacle reliably.
- Turning accuracy depends on motor speed and mechanical design.
- Battery condition can affect robot performance.

**Safety Precautions:**

- Verify the power requirements of all modules.
- Check wiring before switching on the system.
- Avoid short circuits.
- Keep moving wheels away from fingers.
- Test the robot in a clear, controlled area.

**Conclusion:**

An Arduino-based obstacle-avoiding robot provides a practical introduction to sensors, embedded systems, motor control, and autonomous navigation. Structured prompt engineering can help learners understand its design and implementation process.

# SCENARIO 2 – TECHNICAL CASE STUDY ON ROBOTICS DESIGN

## 6. FIRST DRAFT – BASIC PROMPT

**Prompt:**

"Write a case study about developing an obstacle-avoiding robot using Arduino."

**Generated First Draft:**

A beginner-friendly obstacle-avoiding robot can be developed using Arduino, an ultrasonic sensor, a motor driver, and DC motors. The sensor detects nearby objects and sends distance information to Arduino. Based on the sensor readings, Arduino controls the motors to change the robot's direction.

The project helps students understand basic robotics, electronics, and programming.

## 7. REFINED PROMPT – MENU ACTIONS AND TAIL GENERATION

**Prompt:**

"Act as a robotics project mentor. Develop a technical case study about an obstacle-avoiding robot.

Choose the most suitable beginner-level design from these options:

A. Arduino with ultrasonic sensor.
B. Raspberry Pi with camera.
C. Arduino with infrared sensors.

Explain the reason for selecting the design.

Then extend the case study by describing:

- Design requirements.
- Component selection.
- System architecture.
- Implementation steps.
- Possible challenges.
- Testing procedure.
- Expected outcomes.

Present the content using clear headings and technical explanations."

**Generated Refined Case Study:**

### Case Study: Beginner-Friendly Obstacle-Avoiding Robot

**Design Selection:**

The Arduino-based ultrasonic sensor approach is selected because it provides a straightforward introduction to microcontroller programming and distance measurement.

**Design Requirements:**

- Detect objects in front of the robot.
- Move forward when the path is clear.
- Stop when an obstacle is detected.
- Change direction to avoid collisions.
- Operate using a suitable battery supply.

**System Architecture:**

The ultrasonic sensor sends distance information to Arduino. Arduino processes the information and sends control signals to the motor driver. The motor driver operates the DC motors.

**Implementation Steps:**

1. Assemble the robot chassis and wheels.
2. Mount the ultrasonic sensor.
3. Connect the sensor to Arduino.
4. Connect the motor driver and DC motors.
5. Develop the obstacle-detection algorithm.
6. Upload the program.
7. Test the robot in a controlled environment.

**Possible Challenges:**

- Incorrect wiring.
- Unstable distance readings.
- Motor speed differences.
- Insufficient battery power.
- Incorrect turning behaviour.

**Expected Outcome:**

The proposed prototype should detect obstacles and perform basic avoidance movements when correctly assembled and programmed.

## 8. FINAL PROMPT – SEMANTIC FILTER AND FACT CHECKLIST

**Prompt:**

"Act as a professional robotics case-study writer.

Prepare a detailed technical case study titled 'Development of a Beginner-Friendly Obstacle-Avoiding Robot Using Arduino'.

Follow these sections:

1. Project Background.
2. Problem Identification.
3. Design Requirements.
4. Selection of Technology.
5. Hardware and Software Requirements.
6. Proposed System Architecture.
7. Implementation Methodology.
8. Challenges and Solutions.
9. Testing and Evaluation Plan.
10. Expected Results.
11. Ethical and Safety Considerations.
12. Conclusion.

Apply the following semantic filters:

- Use formal but beginner-friendly engineering language.
- Avoid unnecessary storytelling.
- Keep all information related to robotics design.
- Use tables for component descriptions.
- Use numbered steps for implementation.
- Avoid unsupported performance claims.
- Clearly distinguish proposed results from experimentally verified results.

Apply a fact checklist to verify component roles, sensor operation, and controller responsibilities. If a detail is uncertain, identify it rather than inventing information."

**Generated Final Case Study:**

### Case Study: Development of a Beginner-Friendly Obstacle-Avoiding Robot Using Arduino

**1. Project Background:**

Mobile robots are used in different fields of automation and research. Obstacle avoidance is a fundamental capability that allows a robot to detect objects and modify its movement. This case study presents a proposed beginner-level design using Arduino and an ultrasonic sensor.

**2. Problem Identification:**

A manually controlled robot requires continuous human input. A beginner-level autonomous robot should be able to detect nearby obstacles and respond using programmed instructions.

**3. Design Requirements:**

- Obstacle detection.
- Automatic movement control.
- Basic collision avoidance.
- Simple programming.
- Affordable and accessible components.

**4. Selection of Technology:**

Arduino Uno is selected as the controller because it is commonly used in educational electronics projects. The HC-SR04 ultrasonic sensor is selected for basic distance measurement. The L298N motor driver is included to control the DC motors.

**5. Hardware and Software Requirements:**

| Hardware | Purpose |
|---|---|
| Arduino Uno | Processes sensor readings |
| HC-SR04 | Measures object distance |
| L298N | Drives the DC motors |
| DC motors | Provide movement |
| Robot chassis | Supports components |
| Battery | Supplies power |

**Software:** Arduino IDE and Arduino programming language.

**6. Proposed System Architecture:**

The system follows this sequence:

Ultrasonic Sensor → Arduino Uno → Motor Driver → DC Motors.

The sensor measures the distance to nearby objects. Arduino evaluates the measurement and sends appropriate control signals to the motor driver.

**7. Implementation Methodology:**

1. Construct the robot chassis.
2. Install the motors and wheels.
3. Mount the ultrasonic sensor.
4. Connect the sensor and motor driver to Arduino.
5. Develop the control program.
6. Upload the program using Arduino IDE.
7. Test the robot under controlled conditions.

**8. Challenges and Solutions:**

| Challenge | Possible solution |
|---|---|
| Incorrect sensor readings | Check sensor alignment and wiring |
| Motors not rotating | Verify motor driver connections and power |
| Robot turns unevenly | Adjust motor control values |
| Robot stops unexpectedly | Check the distance threshold and battery |

**9. Testing and Evaluation Plan:**

The prototype can be evaluated by:

- Placing an object in front of the robot.
- Observing the sensor's distance readings.
- Checking whether the robot stops when an obstacle is detected.
- Observing its turning response.
- Repeating the test under different conditions.

**10. Expected Results:**

The proposed robot is expected to move forward when the path is clear and perform a programmed avoidance movement when an obstacle is detected within the selected threshold. Actual performance must be confirmed through physical testing.

**11. Ethical and Safety Considerations:**

- Verify all electrical connections before testing.
- Use a suitable power supply.
- Avoid testing near people or fragile objects.
- Clearly identify the limitations of the prototype.
- Do not claim successful testing without experimental evidence.

**12. Conclusion:**

This case study demonstrates how a simple autonomous robot can be planned using Arduino, an ultrasonic sensor, and motor control. Prompt engineering helps organize technical information into a structured design and implementation guide.

# 9. MULTIPLE VERSIONS – COMPARISON

| Prompt version | Output characteristics |
|---|---|
| Basic | Short and general content |
| Refined | More technical details and organized sections |
| Final | Detailed, structured, and safety-conscious content |

# 10. AI OUTPUT EVALUATION

The generated content is evaluated using the following criteria.

| Evaluation criteria | Basic prompt | Refined prompt | Final prompt |
|---|---|---|---|
| Coherence | Moderate | Good | Good |
| Completeness | Low | Good | High |
| Technical detail | Low | Moderate | High |
| Structure | Basic | Organized | Well-structured |
| Safety awareness | Limited | Moderate | Included |

*Note: These are qualitative expected ratings based on the prompt instructions. Actual AI responses should be reviewed before assigning final evaluation scores.*

# 11. OBSERVATION

1. The basic prompts generated short and general explanations.
2. Query Decomposition improved the organization of educational content.
3. Decision Making helped select a suitable beginner-level robotics design.
4. Answer Engineering improved the structure and readability of the reports.
5. Fact Checklists encouraged verification of technical details.
6. Tail Generation expanded the case study with additional design information.
7. Menu Actions organized different tasks for content development.
8. Semantic Filtering improved relevance, tone, and technical consistency.

# 12. RESULT

Successfully explored seven prompt patterns by generating two types of robotics-related content: an educational report and a technical case study. The experiment demonstrated how prompt structure and iterative refinement influence the completeness, clarity, organization, and relevance of AI-generated content.

# 13. CONCLUSION

This experiment demonstrated the use of Prompt Engineering techniques for creating educational and technical content in the Robotics domain. By applying Query Decomposition, Decision Making, Answer Engineering, Fact Checklist, Tail Generation, Menu Actions, and Semantic Filtering, more organized and relevant content can be generated. It also highlighted the importance of verifying AI-generated technical information before using it in practical robotics projects.
