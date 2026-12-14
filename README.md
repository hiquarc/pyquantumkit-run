# pyquantumkit-run

[English](README.md) | [简体中文](README.zh-CN.md)

A cross-platform executor for quantum circuits and programs written with PyQuantumKit, supporting mainstream quantum cloud platforms.

## Installation

Install pyquantumkit-run and its core dependencies:

```sh
pip install pyquantumkit-run
```

Platform SDKs are available as optional dependencies. For example, the following command installs both pyquantumkit-run and the pyqpanda3 backend:

```sh
pip install "pyquantumkit-run[pyqpanda3]"
```

Install other backends as needed:

| Backend | Installation command |
| --- | --- |
| Qiskit | `pip install "pyquantumkit-run[qiskit]"` |
| Origin Quantum (pyqpanda3) | `pip install "pyquantumkit-run[pyqpanda3]"` |
| Quafu local simulator | `pip install "pyquantumkit-run[quafu]"` |
| Quafu cloud platform | `pip install "pyquantumkit-run[quafu-sdk]"` |
| Tianyan | `pip install "pyquantumkit-run[cqlib]"` |
| IQM | `pip install "pyquantumkit-run[iqm]"` |
| OpenQuantum | `pip install "pyquantumkit-run[openquantum]"` |
| Wuyue | `pip install "pyquantumkit-run[wuyue]"` |

To install multiple backends at once, separate their names with commas:

```sh
pip install "pyquantumkit-run[qiskit,pyqpanda3]"
```

## Write Once, Run Anywhere

pyquantumkit-run provides a unified `run()` method. At runtime, it reads command-line arguments such as `-provider`, `-backend`, and `-shots`, so you can switch between local simulators and quantum processing units (QPUs) without modifying your program:

```python
import pyquantumkit as PQK
from pqk_run import run

circuit = PQK.CircuitIO(2, 2)
PQK.apply_gate(circuit, 'H', [0])
PQK.apply_gate(circuit, 'CX', [0, 1])
PQK.apply_measure(circuit, [0, 1], [0, 1])

result = run(circuit)
print(result.counts)
```

Run with the Qiskit or Quafu local simulator:

```sh
python test.py -provider qiskit -backend local -shots 1024
python test.py -provider quafu -backend local -shots 1024
```

To use the Origin Quantum or Quafu cloud platform, first set `PK_API_KEY`, then specify the provider and QPU name:

```sh
export PK_API_KEY=xxx
python test.py -provider originq -backend WK_C180
python test.py -provider quafu -backend Shenglian
```

You can also read the API key from a file using `-api-key-file <path>`. Before submitting a cloud job, the program calls the corresponding platform's API to query currently available devices. If the name specified by `-backend` does not exist, it reports an error and lists the available names without submitting the job.

Run `python test.py -h` to view all runtime arguments. You can also explicitly pass `provider`, `backend`, `shots`, `api_key`, and `api_key_file` in your code; explicit arguments take precedence over command-line arguments.
