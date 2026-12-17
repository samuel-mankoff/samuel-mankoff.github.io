# Candidate class projects for the portfolio (draft, Dec 10)

Already on the site, so excluded: Allegro, drone racing, rocket, VR teleop, G1 + Go1, NMPC quadcopter, Cassie, VUMAT, CFD, ME136 flight controller, path tracker, turbine, TaylorMade, FSAE.

## Ranking
1. **ME 244 (Spring 2026, solo): GA-optimised multi-drone swarm** (Project 3). 15 point-mass drones, 25 obstacles, 100 targets in 3D. A decentralised attract/repel control law with 15 parameters, tuned by a genetic algorithm over 100 generations. Cost weights: w1=70 unmapped, w2=10 time, w3=20 crashed.
   - **Result (the run you submitted, from the report's own figures): best cost 13.5 → 5.9 over 100 generations; best design mapped 99 of 100 targets (M*=0.01) with 0 of 15 drones lost (L*=0), using 52% of the time budget (T*=0.52).** Use these numbers.
   - Why my earlier numbers differed: ga_results.pkl and the clip in StudentCode are dated Feb 24, a day after the report (Feb 23). A later GA run overwrote them and landed on a worse design (cost 20.4, 83% mapped). The report is correct; I had read the overwritten file. The GA isn't seeded, so the submitted run can't be regenerated exactly. Re-simulating the report's Table 1 design (rounded to 3 decimals) gives cost 12.9 (93% mapped, 2 lost), close but not exact because the swarm is sensitive to rounding.
   - Media: new_projects/me244_drone_swarm/: clip re-rendered from the report's best design (Table 1, design 1); GA cost plot and best-design metrics plot are your report's own Figures 1 and 3.
2. **ME 244 (Spring 2026, solo): aerial-firefighting digital twin** (Project 7). A GA over 12 aircraft and nozzle parameters.
   - The course's reference design scores cost 0.210 with 24 of 30 droplets landing in the fire zone (80%). The GA best after 20 generations scores 0.162 with 41 of 48 (85.4%), released at 172.5 m.
   - Media: me244_aerial_firefighting/. Suggest merging 1 and 2 into one "ME 244 drone digital twins" card.
3. **EE C128 / ME C134 (Spring 2024, team of 4): inverted pendulum on real Quanser hardware.**
   - Full-state feedback with poles at −2±10j and −1.6±1.3j, K = [−13.03, −14.78, −48.16, −6.62].
   - Then a Luenberger observer with poles at −10±15j and −12±17j, measuring only cart position and angle. It tracked and settled better than numerical differentiation under noise.
   - No video. Two report figures were extracted to c134_inverted_pendulum/ (not yet checked visually).
4. ME 132 (Fall 2023): energy-based swing-up + PD balance in simulation (course score 90.8). Weaker; optional.

Skipped: ME249 (ML surrogate homework), ME C162 CG envelope, ME127 composites poster, ME100 buzzer demo, homework-only courses.

Report PDFs are not copied to the site: these are reused course assignments. You decide whether to publish them.

---
## Deeper pass (Dec 10 evening): EE C128, ME244, ME292B

Source: the bCourses export in ~/Downloads/bCourses plus the Desktop class folders.

### EE C128 / ME C134 (Spring 2024), all labs
Team for every lab: Samuel Mankoff, Chris Brazda, Aaron Zheng, Allan Sean Ramirez (Section 201).
1. Lab 1: MATLAB/Simulink modelling (intro).
2. Lab 2: equilibria, stability, linearisation (sim).
3. Lab 3: Quanser cart hardware + proportional control.
4. Lab 4: model-based position control of the cart (hardware).
5. Labs 5a/5b: **magnetic levitation on real hardware**. Plant: a steel ball under a coil, ball position read by an LED/photoresistor. Lab 5a was system ID and linearisation of the plant. Lab 5b was an **analog op-amp lead compensator**, Gc(s)=Kc(1+s/zc)/(1+s/pc), designed for an open-loop DC gain of 2 and a pole/zero ratio of about 20, and built as a circuit.
   - What exists on the Mac: only the 5a report (4 pp of pre-lab circuit derivations) and the 5b handout. There is no 5b report, data, photo or video, so there are **no real results to quote**.
   - Worth a line in a combined card. A standalone card would need your own photos or numbers.
   - Note: Lab5Final.pdf and the lab5*.csv files in that folder are actually ME136 Crazyflie files, misfiled there.
6. Lab 6a (pole placement) and Lab 6b (Luenberger observer): these are the **last labs**, the inverted pendulum on real hardware described above. 6b figure saved: hardware angle with no noise / with injected noise / observer estimate.

**Recommendation:** one card, "EE C128 feedback control on hardware: maglev + inverted pendulum".

### ME244 (Spring 2026), every project (all solo; Zohdi's drone digital-twins course)
- P1: Newton's method + GA basics.
- P2: handwritten derivations.
- P3: **swarm GA** (ranked #1 earlier).
- P4: quadrotor rigid-body flight dynamics + structural (elastostatic) sim of the frame: hover, free-fall, yaw.
- P5: GA material selection for drone structures.
- P6: LiDAR surface scanning and point-cloud reconstruction. The plot is too plain to use.
- P7: **aerial firefighting** (ranked #2).
- P8: nonlinear system ID for a crop-field digital twin.
- Recommendation: a single "ME244 drone digital twins" card led by P3 and P7, listing P4/P6/P8 as one line each. No new visuals are needed beyond the P3/P7 clips.

### ME292B (Fall 2025, legged robots)
- Beyond the G1 seismic and Go1 projects, there is the Cassie mini-project (already on the site) and HW1–7.
- HW7 is a **3-link biped walking gait**: fmincon trajectory optimisation of virtual-constraint (HZD) outputs with IO linearisation, a periodic gait at ≥0.7 m/s, and friction and periodicity constraints. It's homework-level but would make a nice walking animation if re-run (MATLAB, not done yet). Optional.

### ME292B (Spring 2026, multi-robot systems)
- Your team project (Team 7: Roshan Joshua Thomas, Samuel Mankoff, Shreya Sinha) was a **literature survey**: "Cooperative control and consensus in medical micro/nanorobot swarms" (proposal, survey paper and 19-slide deck). It has no implementation, so I'd leave it off or list it under writing.
- "Final project_292B.pdf" in that folder is **another team's paper** (Chamakura, Park: Stackelberg coordination). Don't use it.

### Updated overall ranking of new candidates
1. ME244 drone digital twins (swarm GA + firefighting), solo, with clips.
2. EE C128 hardware controls (inverted pendulum: state feedback + observer, with a hardware plot; maglev analog lead compensator as a line).
3. ME292B HW7 3-link HZD walker: optional, needs a re-run to get a visual.
4. ME132 pendulum swing-up: optional.
Not worth adding: ME292B Sp26 survey, ME249, ME C162, ME127, ME100.

### ME292B Fall 25 HW7: 3-link biped HZD walking (re-run Dec 11)
Your HW7 code was re-run unchanged in MATLAB R2026a: fmincon over virtual-constraint coefficients (alpha, beta) plus the initial state, with an IO-linearising finite-time controller, cost = torque² per distance, and constraints on friction (μ=0.75), unilateral contact, speed ≥0.7 m/s and periodicity.
- fmincon **stopped at its function-evaluation limit** before fully closing the periodicity constraint. The first optimised step is at the target 0.70 m/s (0.45 m). Its starting state isn't quite consistent, so the stance foot slips 0.2 m in step 1.
- Chaining steps from there, the walker **settles into a periodic gait on its own**: by step 5 the step time is 0.642 s and by step 8 it is 0.639 s. Steps 9–13 are identical to 4 digits: 0.765 m steps, 0.639 s per step, **1.20 m/s**. Stance foot stays planted (slip ~1e-11 m), minimum normal force is about 92 N, and the peak friction use |Fh|/Fv is 0.28 (limit 0.75).
- That step-to-step convergence is the practical stability evidence. I didn't quote Poincaré eigenvalues: the one I computed was taken at the unconverged initial state, so it isn't meaningful.
- Media: biped_hzd.mp4 (steps 2–13, 8 s, 720 px), biped_hzd.jpg, and biped_hzd_limit_cycle.png (θ1 vs dθ1, steps converging onto one closed orbit).
