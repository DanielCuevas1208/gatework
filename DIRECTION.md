# Gatework development plan

Explain why a digital circuit failed at a particular time, from a waveform back to a netlist line.

**Design reference** · [cocotb timing model](https://docs.cocotb.org/en/stable/timing_model.html)

These are proposed milestones. Each stage includes a check that demonstrates the result.

## Next · Timing cursor

Annotate a counter waveform with clock edges, input transitions and sampled outputs.

**Acceptance check** · Use a simultaneous edge and data change to demonstrate event ordering against a golden trace.

## Then · Assertion witness

Emit a short VCD window and source locations around the first failed assertion.

**Acceptance check** · A failing reset example must replay from its saved inputs. A passing example must produce no failure artifact.

[Back to the README](README.md)
