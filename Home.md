# CirKreet Wiki

**CirKreet** is a Python-first toolkit for learning, analysing, and reviewing electronic circuits. It imports supported SPICE-compatible and KiCad netlists, converts them to a canonical `CircuitIR`, and runs supported DC, AC, DC-sweep, and transient analyses.

> CirKreet is an educational engineering tool, not a complete SPICE replacement or a hardware sign-off system.

## Start here

- [Install and use CirKreet](https://github.com/nirwan701/cirkreet#install)
- [Run the student lab](https://github.com/nirwan701/cirkreet/blob/main/docs/STUDENT_GUIDE.md)
- [Understand the analysis workflow](https://github.com/nirwan701/cirkreet/blob/main/docs/ANALYSIS_WORKFLOW.md)
- [Review supported models and limitations](https://github.com/nirwan701/cirkreet/blob/main/docs/LIMITATIONS.md)

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"

python examples/student_lab.py
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Run guided interactive mode:

```bash
cirkreet
```

## Python example

```python
from circhecker import (
    ACSweepSpec,
    AnalysisSpec,
    CircuitReviewer,
)

request = AnalysisSpec(
    analyses=("dc_operating_point", "ac_sweep", "transient"),
)

result = CircuitReviewer(plot=False).process_file(
    "examples/circuits/analog/rc_lowpass.cir",
    analysis_spec=request,
    save_json=False,
)

print(result.human_summary())
```

## Core data model

1. **CircuitIR** - canonical representation of the circuit.
2. **AnalysisSpec** - the analyses and settings requested by the user.
3. **AnalysisIR** - the normalized execution plan.
4. **SimulationResult** - numerical data, units, status, messages, and diagnostics.

## Learning resources

- `docs/STUDENT_GUIDE.md` - guided RC low-pass exercises.
- `docs/ANALYSIS_WORKFLOW.md` - public data objects and data flow.
- `docs/LIMITATIONS.md` - supported and unsupported behavior.
- `examples/` - runnable labs and circuit catalogs.
- `notebooks/` - guided lessons and circuit demonstrations.

## Contributing

Bug reports, reproducible circuit examples, numerical reference tests, and documentation improvements are welcome. See [CONTRIBUTING.md](https://github.com/nirwan701/cirkreet/blob/main/CONTRIBUTING.md) before opening a pull request.
