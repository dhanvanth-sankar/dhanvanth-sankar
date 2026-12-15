# Dhanvanth Sankar

**Electrical & Computer Engineering @ Carnegie Mellon** · B.S. expected May 2029 · Additional major in Engineering Design, Innovation & Entrepreneurship · Dallas, TX

Most of what I build has to work outside a simulator: firmware on deployed hardware, services in production, and a fair amount of soldered wire and servos.

📱 **[Sustain](https://apps.apple.com/us/app/sustain-glp-1-companion/id6793802192)**: native iOS app, live on the App Store
📊 **[OpenGym](https://cmuopengym.com)**: occupancy platform running in CMU's Cohon University Center gym

---

## Software & Cloud

**ParseEngine** · OneEstateOS (real estate SaaS startup) · *Jun 2026 - Nov 2026*
Helped design and then built a document-intelligence pipeline: LLM-backed classification, structured field extraction with per-field confidence scoring, and a custom system that splits documents and collates them by address. The prototype was adopted for the company's production service, a domain-blind, event-driven architecture. I provisioned and configured its **AWS ECS Fargate, DynamoDB, SQS and Textract** resources and reviewed pull requests for the team. I also wrote the conversational backend for the site's visitor-facing AI agent: persona classification, LLM-driven response logic, and artifact retrieval against a locked product spec.

**Sustain** · *Jul 2026* · [App Store](https://apps.apple.com/us/app/sustain-glp-1-companion/id6793802192) · [hearthlyapps.com](https://hearthlyapps.com)
A native iOS GLP-1 companion app. I wrote about half the Swift/SwiftUI by hand and directed AI-assisted development for the rest. It has real billing through RevenueCat/StoreKit, Google and Apple sign-in, and HealthKit sync. Its AI photo-to-protein feature calls the Anthropic API from behind a Supabase Edge Function, so no key ships in the client. After it cleared App Store review, I root-caused a launch-performance defect over a multi-round investigation.

`Python` `Java` `Swift` `SwiftUI` `SQL` `AWS` `REST APIs` `Docker` `Kubernetes` `CI/CD` `Git` `GitHub Copilot`

---

## AI / ML

**Technology Intern** · Real AI Dynamics · *Jun 2024 - Jul 2025*
Cut hallucination rate, off-topic responses and response variance on production models from **30% to 10%** by designing prompt templates and parameter configurations and iterating on them. Wrote Python stress tests against production LLMs (GPT, Claude) and documented **100+ edge-case reliability gaps**. Then analyzed the failure modes and output anomalies, and turned them into reports the team used to improve accuracy. Owned the workflow from evaluation to deployment.

**Gray Swan AI Jailbreakathon** · CMU · *Mar 2026*
Wrote prompt-based jailbreaks against ChatGPT, Claude and Gemini to find where their safety guardrails fail. **8th of 70 teams.**

`LLM Fine-Tuning` `Prompt Engineering` `RAG` `Model Evaluation` `LLM Red-Teaming` `AI Guardrail Design` `pandas` `NumPy`

---

## Embedded & Hardware

**Autonomous Long-Range UAV** · *2024 - 2026*
Built a 7-inch long-range drone on an STM32F405 flight controller running Betaflight. An ESP32 companion on UART runs C++ navigation I wrote for fixed-altitude GPS waypoint flight, and a forward-facing ultrasonic rangefinder makes it stop and hold position when something is ahead. **Video latency stays under 20 ms, and telemetry reaches 25 km** over a radio with built-in digital modulation and encryption. Separately, I laid out a custom flight-controller PCB in Altium.

**OpenGym Occupancy Telemetry** · CMU Business Technology Group · *Jan 2026 - present* · [live](https://cmuopengym.com)
ESP32 firmware for pairs of break-beam sensors at the gym's entrances (whichever beam breaks first gives the direction of travel), feeding a pipeline to AWS and a real-time dashboard. Cut sensor data packet drop from **12% to 3%** at peak traffic by reworking how the I2C/SPI array was multiplexed. The dashboard looked broken, but the problem was in the firmware.

**EMG-Controlled Prosthetic Hand** · CMU EDIE Makeathon · *Mar 2026* · **5th of 25 teams**
A MyoWare muscle sensor feeds an ESP32 that drives 5 servos, 1 per finger, on a laser-cut prototype, with a dashboard for the sensor inputs and system performance. Built start to finish in a **12-hour sprint**.

**Analog & Power Electronics**
A 6 ft RF-actuated lighting array, with its multi-stage power delivery mapped in Altium and RF-relay remote control of a high-voltage structure. The other build is a bicycle converted into an electric vehicle, with the battery and motor setup tuned for power draw, torque and range under real load. I fried 3 motors with a voltage overload getting there.

**IoT Surveillance & Power Automation**
Repurposed raw optical sensors from old laptops into a low-latency home security system with real-time video processing and remote telemetry. On the power side, wired high-voltage residential circuits into an API-driven network with custom logic for automated power distribution.

`C` `C++` `ESP32` `I2C/SPI` `PCB/PCBA Layout` `Altium` `Oscilloscope` `Soldering` `SystemVerilog` `FPGA` `Vivado` `Multisim`

---

## Building & Leading

**SpotlessDesigns** · Founder & Operator · *Jun 2022 - present*
Started at 15 with a 3D printer my dad bought on impulse. It's now an automated multi-machine print farm fulfilling **about 200 orders a month, growing 3.5x YoY** across 4 marketplaces. At one point I cut per-unit shipping cost **15% YoY** by redesigning the packaging. Also reworked the production workflows to hold part accuracy and reduce machine downtime.

**CMU Raasta** · Production Manager · *2026 - present*
Lead the team that designs and builds our set's technical systems: structural framing, lighting and power distribution, motorized moving elements, and the control system that drives them. It's modeled in CAD and fabricated in-house on 3D printers and a laser cutter, with the electrical side in Altium.

**Carnegie Mellon Racing** · worked on power storage and delivery subsystems for a formula-style car
**CMU RoboClub** · Robobuggy, an autonomous vehicle
**Teaching Assistant, First Year Seminar** · CMU College of Engineering, *Aug 2026 - Dec 2026*
**NASA Aerospace Scholars** · integrations manager for a 12-student Mars mission design team, **3rd in Texas**
**LEGO Mindstorms Robotics** · autonomous maze-navigation robot, **1st place statewide**

`SolidWorks` `Autodesk Inventor` `Fusion 360` `ANSYS` `FDM 3D Printing` `Laser Cutting`

---

## Coursework

**Completed:** CS 15112 (Python, data structures, algorithms, OOP) · ECE 18100 (digital logic design) · ECE 18240 (SystemVerilog, Vivado, FPGA) · STA 36225 (probability & statistical reasoning) · MEG 24101 (fluid mechanics, ANSYS)

**Taking now (Spring 2027):** CS 15122 (C, pointers & memory management) · ECE 18220 (electronic devices & analog circuits) · MSC 21254 (linear algebra & vector calculus) · MSC 21765 (parallel & scientific computing)

---

📫 **dsankar@andrew.cmu.edu** · [LinkedIn](https://linkedin.com/in/dhanvanth-sankar)
