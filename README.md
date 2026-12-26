# deltakit-calibrated-noise

**Per-qubit, per-coupler calibrated physical noise for [Deltakit](https://github.com/Deltakit/deltakit)** (Riverlane's open-source quantum error correction toolkit, Apache-2.0).

Deltakit already has `PhysicalNoise` in `deltakit.explorer.qpu`.
It models gate errors, readout errors and idle T1/T2 decay, but with **one value for the whole chip**.
Real superconducting chips are not uniform: on IQM Garnet, T1 and two-qubit gate errors change a lot from one qubit or coupler to the next.
So where you place a code on the chip changes its logical error rate, and a uniform model cannot see that.

`CalibratedPhysicalNoise` takes these values **per qubit and per coupler**, from a plain dictionary or JSON calibration file.
It plugs into Deltakit's `QPU` like any other `NoiseParameters` model.
When every qubit and coupler has the same values, it gives the same detector error model as `PhysicalNoise` (tested).

## Install

```bash
pip install "git+https://github.com/WilmerGaspar/deltakit-calibrated-noise"
```

It needs `deltakit>=0.10.2,<0.11`. Tested with deltakit 0.10.2, deltakit-explorer 0.9.4, deltakit-stim 0.2.7, stim 1.16.0, PyMatching 2.4.0 and Python 3.13.

## Use

```python
from deltakit.explorer.qpu import QPU
from deltakit_calibrated_noise import CalibratedPhysicalNoise

# qubit_map: circuit qubit id -> device qubit name in the calibration file
noise = CalibratedPhysicalNoise.from_json("garnet_calibration.json", qubit_map={0: "QB1", 1: "QB2"})
noisy = QPU(circuit.qubits, native_gates, noise).add_noise_to_circuit(circuit)
```

The calibration file holds, per qubit, `t1`, `t2` (seconds), `p_1_qubit_gate_error` and `p_readout_flip`, and per coupler (`"QBa-QBb"`) `p_2_qubit_gate_error`. See [`examples/garnet/garnet_calibration.json`](examples/garnet/garnet_calibration.json).

The gate errors must be the total probability of a Pauli error, as in Stim's `DEPOLARIZE1` and `DEPOLARIZE2`. If your source gives Qiskit's depolarizing parameter λ, use 3/4 λ (one qubit) and 15/16 λ (two qubits). If it gives the average gate error r = 1 − fidelity, use 3/2 r and 5/4 r.

Options:
- `decay_during_gates=True` (with `gate_times`): adds T1/T2 decay for the length of each gate, not only while a qubit idles.
- `p_reset_error` and `p_meas_qubit_error`: per qubit or one value (default 0).

## What is here

| Path | What it is |
|---|---|
| `deltakit_calibrated_noise/` | The package: `CalibratedPhysicalNoise`. |
| `tests/` | 7 tests. The main one checks that uniform values give the same detector error model as Deltakit's `PhysicalNoise`. Others check that per-qubit values are used, that a missing coupler raises an error, that T2 > 2·T1 is refused, that decay during gates adds error, that the native circuit keeps the code's detectors, and that all 17 qubits wait before any is measured. |
| `examples/garnet/` | Surface-17 (distance-3 rotated surface code) on IQM Garnet, compared with a real hardware run. |
| `examples/garnet/garnet_calibration.json` | IQM's Garnet example noise model from iqm-client (20 qubits, 30 couplers), with the 4 Surface-17 placements. **Example values, not a live calibration.** |
| `examples/garnet/data/iqm_raw_job_01a271c9.json` | IQM's raw export of the hardware job used below. |

## Example: Surface-17 on IQM Garnet

![Deltakit models on Garnet](examples/garnet/results/deltakit_garnet.png)

400,000 shots per simulation. Error bars are 1 standard error.

**1. Where the code sits on the chip** (3 rounds, logical error per round):

| Model | Placement 0 | Placement 1 | Placement 2 | Placement 3 |
|---|---|---|---|---|
| Deltakit `PhysicalNoise` (chip average) | 2.20 % | 2.20 % | 2.20 % | 2.20 % |
| `CalibratedPhysicalNoise` (per qubit) | 2.13 % | 2.32 % | 2.33 % | 2.17 % |
| `CalibratedPhysicalNoise` + decay during gates | 2.93 % | 3.15 % | 3.15 % | 2.98 % |

The uniform model gives the same number for all 4 placements.
The per-qubit model ranks them: placement 0 is about 8 % better than placement 1.

**2. Against the real chip.** Job `01a271c9-2936-7343-b72e-4907523920a5` ran one round of Surface-17 on IQM Garnet, with 0, 2 or 5 µs of extra wait before the final measurement (2,000 shots each).
Hardware results on IQM Garnet in this repository were created using IQM Resonance.

| Wait | Real chip | Uniform `PhysicalNoise` | Calibrated | Calibrated + decay during gates |
|---|---|---|---|---|
| 0 µs | 2.25 ± 0.33 % | 2.11 % | 2.01 % | 2.68 % |
| 2 µs | 6.70 ± 0.56 % | 5.18 % | 5.89 % | 6.66 % |
| 5 µs | 11.60 ± 0.72 % | 10.70 % | 12.68 % | 13.57 % |
| χ² (3 points) | | 9.1 | 4.8 | 9.2 |

The real-chip column is the hardware data decoded with each model's own error model (PyMatching). Here it is the same for the three models.

> **Correction (22 December 2026).** The first version of this example added the wait *after* the 8 ancillas had been measured, but on the chip all 17 qubits wait and are then measured together. The code, the table and the figure are now corrected, and a test checks it. The logical errors changed little (for example 13.67 % → 13.71 %, and the decoded chip data 11.30 % → 11.60 % at 5 µs). Without a wait, the error model is exactly the same as before; small changes there are sampling noise. The `CalibratedPhysicalNoise` package itself did not change.

> **Correction (26 December 2026).** IQM's example model gives Qiskit's depolarizing parameters. The calibration file used them directly as the probability of a Pauli error, which overstated the one-qubit gate errors by 4/3 and the two-qubit gate errors by 16/15. The file, the tables and the figure are now corrected. The package itself did not change.

**What this shows, honestly:**
- All three models follow the rise in error with waiting time. IQM's own simulator (`IQMFakeGarnet`) stays flat at about 2 %, because it does not model the wait.
- With these **example** calibration values, no model fits all three hardware points within the error bars. The "decay during gates" model over-predicts at 5 µs.
- Three points from one job and example calibration values are not enough to choose between the models. The next step is to load the calibration from the day of the job, which is what the JSON loader is for.

## Run it

```bash
pip install -e ".[test,examples]"
```

```bash
python -m pytest -q
```

```bash
python examples/garnet/garnet_deltakit.py
```

The example takes about 10 seconds. `--quick` uses 50,000 shots instead of 400,000. The tests and the example also run from a plain clone without installing, as long as deltakit is installed.

## Where this comes from

- [surface17-qpac](https://github.com/WilmerGaspar/surface17-qpac): the original Surface-17 study, the time-aware model of Garnet and the hardware run. The calibration file was made there with `deltakit_proto/export_garnet_calibration.py`, which needs iqm-client.
- [qec-radiation-space](https://github.com/WilmerGaspar/qec-radiation-space): uses this model to study radiation error bursts, materials and space scenarios.

The plan is to propose this model to Deltakit as a contribution.

## Resumen en español

Deltakit (de Riverlane) ya tiene un modelo de ruido físico (`PhysicalNoise`), pero usa **un solo valor para todo el chip**.
`CalibratedPhysicalNoise` usa valores **por qubit y por acoplador**, desde un archivo de calibración.
Con valores iguales en todos los qubits da exactamente lo mismo que `PhysicalNoise`, y las pruebas lo comprueban.
Con los valores de ejemplo de IQM Garnet, el modelo uniforme da el mismo error en las 4 posiciones del código en el chip. El modelo por qubit sí las distingue: la posición 0 es un 8 % mejor que la 1.
Frente al chip real, los tres modelos siguen la subida del error con la espera, pero con valores de ejemplo ninguno ajusta los 3 puntos dentro de las barras de error.
El siguiente paso es cargar la calibración del mismo día del experimento.

**Corrección (22 de diciembre de 2026):** la primera versión del ejemplo medía los 8 qubits auxiliares antes de la espera; en el chip esperan los 17. El código, la tabla y la gráfica ya están corregidos. El error lógico cambió poco y el paquete no cambió.

**Corrección (26 de diciembre de 2026):** los errores de las puertas del modelo de IQM estaban en otra unidad y no se convertían. El archivo de calibración, las tablas y la gráfica ya están corregidos. El paquete no cambió.

## License / Licencia

Apache License 2.0, the same as Deltakit.
