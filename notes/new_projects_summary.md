# Candidate class projects for the portfolio (draft, Dec 10)

Already on the site, so excluded: Allegro, drone racing, rocket, VR teleop, G1 + Go1, NMPC quadcopter, Cassie, VUMAT, CFD, ME136 flight controller, path tracker, turbine, TaylorMade, FSAE.

## Ranking
1. **ME 244 (Spring 2026, solo): GA-optimised multi-drone swarm** (Project 3). 15 point-mass drones, 25 obstacles, 100 targets in 3D. A decentralised attract/repel control law with 15 parameters, tuned by a genetic algorithm over 100 generations. Cost weights: w1=70 unmapped, w2=10 time, w3=20 crashed.
   - The saved results file (re-run, deterministic seed 42) shows best cost 67.2 → 20.4, final 83% of targets mapped, 2 of 15 drones lost, time fraction 0.58.
   - NOTE: the report text says unmapped and lost drop to near zero. That doesn't match the saved results, so check this before quoting numbers.
   - Media: new_projects/me244_drone_swarm/ (clip re-rendered from your own code + GA cost plot).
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
