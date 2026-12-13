# Pedestrian Trajectory and Crossing-Intention Prediction

Prediction of a pedestrian's future path and of whether they will cross, from their
observed motion in driving video. Three pipelines, each a set of notebooks:

1. **Baseline LSTM** on JAAD (`baseline_lstm_jaad/`);
2. **Transformer** on JAAD (`transformer_jaad/`);
3. **Transformer pretrained on SUMO simulations and fine-tuned on JAAD**, in single-agent
   and multi-agent form (`transformer_sumo_jaad/`).

The idea of the third pipeline is to learn motion and interaction patterns from
controlled, diverse synthetic traffic, then adapt them to real driving scenes.

---

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

unzip data/JAAD.zip -d data/   # JAAD annotations and the jaad_data interface
unzip data/SUMO.zip -d data/   # SUMO trajectory logs for three scenarios
```

Run each notebook from its own folder; data paths are relative (`../data/JAAD`,
`../data/SUMO`). The JAAD video clips are needed only by `jaad_viewer.ipynb`; fetch them
with `data/JAAD/download_clips.sh` and `split_clips_to_frames.sh` from the JAAD repository.

---

## Data

**JAAD** ([Joint Attention in Autonomous Driving](https://github.com/ykotseruba/JAAD)):
real driving videos with pedestrian bounding boxes and behavior labels, including
crossing and non-crossing. `data/JAAD.zip` holds the annotations and the JAAD interface
code (MIT License); the videos are not included.

<img src="docs/jaad_behavior.png" alt="JAAD behavior timeline" width="900"/>

**SUMO** ([Simulation of Urban Mobility](https://eclipse.dev/sumo/)): synthetic
pedestrian–vehicle traffic at three intersections around the University of Arizona
campus, with configured routes, signal phases, pedestrian flows, and vehicle types.
`data/SUMO.zip` holds the floating-car-data (FCD) trajectory log of each scenario
(`fcd_S1.csv` to `fcd_S3.csv`).

| S1: Euclid Ave & University Blvd | S2: Euclid Ave & Speedway Blvd | S3: Main Gate Square |
|:-:|:-:|:-:|
| <img src="docs/sumo_s1_euclid_university.png" width="280"/> | <img src="docs/sumo_s2_euclid_speedway.png" width="280"/> | <img src="docs/sumo_s3_main_gate_square.png" width="280"/> |

---

## 1. Baseline LSTM (JAAD)

<img src="docs/baseline_lstm_diagram.png" alt="Baseline LSTM pipeline" width="900"/>

- **Input:** 8 observed steps of pedestrian motion as relative displacements, normalized
  with training-set statistics.
- **Model:** LSTM encoder with a trajectory head (12 future displacements) and an intention
  head (crossing vs. non-crossing).
- **Evaluation:** ADE and FDE for trajectories; accuracy, precision, recall, F1, balanced
  accuracy, and AUC for intention.
- **Notebooks:** `jaad_trajectory_lstm.ipynb`, `jaad_intention_lstm.ipynb`; data
  inspection in `jaad_db_inspect.ipynb` and `jaad_viewer.ipynb`.

## 2. Transformer (JAAD)

<img src="docs/transformer_jaad_diagram.png" alt="JAAD-only Transformer pipeline" width="900"/>

- **Input:** 16 observed steps of motion features (relative and normalized) together with
  the ego vehicle's annotated action (JAAD `vehicle_act`).
- **Model:** Transformer encoder; a CLS token feeds the intention head and the last
  observed token feeds the trajectory head (12 future steps).
- **Loss:** multi-task, trajectory regression plus intention classification.
- **Notebook:** `jaad_transformer_full.ipynb`, which also compares decision policies
  built on the predicted crossing probability.

## 3. SUMO pretraining, JAAD fine-tuning

<img src="docs/transformer_sumo_jaad_diagram.png" alt="SUMO to JAAD Transformer training and evaluation" width="900"/>

- **Windows:** SUMO logs are cut into windows of 8 observed and 12 future steps, in the
  same displacement format as the JAAD models.
- **Single-agent** (`single_agent_transformer.ipynb`): the target pedestrian's track only.
- **Multi-agent** (`multi_agent_transformer.ipynb`): the target pedestrian and up to five
  nearby agents, each with a type embedding (pedestrian, car, motorcycle, bus).
- **Training:** pretrain on SUMO trajectories, then fine-tune on JAAD for both trajectory
  and intention; evaluated with the same metrics as above.

---

## Repository structure

```
baseline_lstm_jaad/      LSTM notebooks and the JAAD interface (jaad_data.py)
transformer_jaad/        Transformer notebook; utils/ holds JAAD helpers from PedCMT
transformer_sumo_jaad/   single-agent and multi-agent SUMO-to-JAAD notebooks
data/                    JAAD.zip (annotations), SUMO.zip (simulation logs)
docs/                    figures used in this README
```

## License

[MIT](LICENSE), except the third-party files below, which keep their own terms:

- `baseline_lstm_jaad/jaad_data.py` and the interface code in `data/JAAD.zip` come from
  the [JAAD repository](https://github.com/ykotseruba/JAAD) (MIT License, © 2018 I. Kotseruba).
- `transformer_jaad/utils/` is copied from [PedCMT](https://github.com/xbchen82/PedCMT),
  whose repository states no license; rights remain with its authors.

## References

- A. Rasouli, I. Kotseruba, and J. K. Tsotsos, *Are they going to cross? A benchmark
  dataset and baseline for pedestrian crosswalk behavior*, ICCV Workshops, 2017.
- P. A. Lopez et al., *Microscopic Traffic Simulation using SUMO*, IEEE ITSC, 2018.
