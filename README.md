# Modern Chip Testing: A Unified Open-Source Test Framework

A free, open-source Python framework that links the stages of chip testing:
RTL verification, fault simulation and ATPG, and post-silicon data analysis
(wafer maps, fab sensor data, tester logs), with an ESP32/STM32 hardware test runner.

**Status:** in development (initial stage)

## Research question
How can we build a unified, zero-cost open-source chip testing framework using free
real-world datasets, and does it measurably outperform standalone tools and standard
baselines in fault coverage, test-set size, defect escapes and runtime?

## Progress

### Phase 1: Research and planning
- [x] Literature review of chip testing methods and open-source tools
- [x] Project proposal
- [ ] Select benchmark circuits and datasets

### Phase 2: Design input
- [ ] Gate-level netlist parser (ISCAS'85 Verilog, .bench)
- [ ] RTL to gates with Yosys

### Phase 3: Fault testing
- [ ] Stuck-at fault list and fault collapsing
- [ ] Fault simulator (checked against a reference)
- [ ] ATPG: random patterns + PODEM
- [ ] SAT check for redundant faults
- [ ] Test compaction

### Phase 4: Post-silicon data
- [ ] Wafer-map defect classifier (WM-811K)
- [ ] Yield prediction (SECOM)
- [ ] STDF tester-log reader

### Phase 5: Integration
- [ ] Shared results database
- [ ] One-command pipeline and HTML report

### Phase 6: Hardware
- [ ] ESP32/STM32 test-runner firmware
- [ ] Test a real 74HC00 chip

### Phase 7: Evaluation
- [ ] Benchmark against baselines
- [ ] Final report

## Tools
Python, Yosys, scikit-learn, Arduino (ESP32/STM32). All free and open source.

## License
MIT
