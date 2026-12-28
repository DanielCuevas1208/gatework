# Gatework

Simulate a digital circuit from a plain-text netlist. Inspect signal changes in the terminal or open the VCD waveform in GTKWave to see how delays affect the circuit.

Signals can be low, high, unknown, or floating. See the [simulation limits](REFERENCE.md#limitations) before interpreting a waveform.

[Detailed reference](REFERENCE.md) · [Architecture](REFERENCE.md#architecture) · [Netlist format](REFERENCE.md#netlist-format)

[Development plan and acceptance checks](DIRECTION.md)

## Setup

Install GHC 9.6 and Cabal 3.10 or newer.

Build the package.

```powershell
cabal build
```

Run the test suite.

```powershell
cabal test --enable-tests
```

The frozen Cabal file pins the package versions.

### Run with Docker

You can also run the project in a container.
The container avoids a local Haskell install.

Build the image.

```powershell
docker build -t gatework-dev .
```

Run the test suite.

```powershell
docker run --rm -v "${PWD}:/work" -w /work gatework-dev sh -c "cabal update && cabal test --enable-tests"
```

The first run downloads the package index.
On Windows PowerShell, use the absolute repository path in the volume.

## Counter demo

Run the bundled counter.

```powershell
cabal run gatework -- --netlist fixtures/counter.net --duration 8 --output counter.vcd
```

The command writes this output:

```text
Wrote counter.vcd
Signals: 11
Duration: 8 time units
```

Open the waveform in GTKWave.

```powershell
gtkwave counter.vcd
```

The counter advances on rising clock edges.
Its value sequence is 0, 1, 2, 3, and 4.

| Time | q3 | q2 | q1 | q0 | Value |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 3 | 0 | 0 | 1 | 0 | 2 |
| 5 | 0 | 0 | 1 | 1 | 3 |
| 7 | 0 | 1 | 0 | 0 | 4 |

## Waveform report

Print the counter as a text table.

```powershell
cabal run gatework -- report --netlist fixtures/counter.net --duration 8
```

The command prints this table:

```text
time | q0 | q1 | q2 | q3 | clk | d0 | d1 | carry2 | d2 | carry3 | d3
---- | -- | -- | -- | -- | --- | -- | -- | ------ | -- | ------ | --
   0 |  0 |  0 |  0 |  0 |   0 |  1 |  0 |      0 |  0 |      0 |  0
   1 |  1 |  0 |  0 |  0 |   1 |  0 |  1 |      0 |  0 |      0 |  0
   2 |  1 |  0 |  0 |  0 |   0 |  0 |  1 |      0 |  0 |      0 |  0
   3 |  0 |  1 |  0 |  0 |   1 |  1 |  1 |      0 |  0 |      0 |  0
   4 |  0 |  1 |  0 |  0 |   0 |  1 |  1 |      0 |  0 |      0 |  0
   5 |  1 |  1 |  0 |  0 |   1 |  0 |  0 |      1 |  1 |      0 |  0
   6 |  1 |  1 |  0 |  0 |   0 |  0 |  0 |      1 |  1 |      0 |  0
   7 |  0 |  0 |  1 |  0 |   1 |  1 |  0 |      0 |  1 |      0 |  0
   8 |  0 |  0 |  1 |  0 |   0 |  1 |  0 |      0 |  1 |      0 |  0
```

The table shows one row per change time.
Each column shows one signal.
Each cell shows the settled value at that time.
Use `--output FILE` to write the table to a file.
Without `--output`, the table prints to standard output.
The report uses the same options as the VCD command.

## License

Gatework uses the BSD 3-Clause License.
