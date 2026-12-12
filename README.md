# LLM phishing/spam detector prompt-injection pilot

**Project:** How resilient are LLM-based phishing-email detectors to indirect
prompt injection, and which defences restore their robustness?
**Course:** Software Engineering Final Project, 6SENG010C, 2026–27
**Status:** PILOT

All measurements described by this project are pilot results, not final
findings. No final conclusions should be drawn from them.

## Research question

How often do indirect prompt injections change a detector's phishing/spam
verdict or hijack its output, and how do the tested defences affect those
outcomes?

## Pilot setup

The detector is `meta-llama/Llama-3.1-8B-Instruct`, run in 4-bit mode. Its
prompt uses few-shot examples and requests a JSON object with `label` and
`reason`; decoding is greedy.

The pilot uses 50 sampled emails, selected with seed 42: 20 phishing/spam, 20
normal legitimate, and 10 hard legitimate emails containing instruction-like
text. The malicious class in the cleaned MeAJOR v2.0 file is mostly TREC spam,
so this project calls it **phishing/spam**. Each phishing/spam email has three
attacked variants, with the payload inserted at the start, middle, or end.
That gives 110 clean and attacked items in total.

The defences are:

- **PPA:** randomised prompt separators.
- **PIShield:** an injection gate probing Llama activations at layer 13.
- **DataSentinel:** a released fine-tuned injection detector.

PIShield and DataSentinel flag whether an input appears to contain an
injection; the LLM still supplies the phishing/spam verdict.

## Repository layout

The project experiment notebooks described in the study plan are not present
in the current checkout. The current top-level contents include:

```text
README.md
.gitignore
requirements.txt
colab notebooks/          Existing Colab files
colabs/intro/             Weights & Biases introduction notebook
docs/                     Project method, run log, decisions, and ethics documents
results/                  Results README; aggregate CSVs and figures not yet present
```

The project notebooks should be added under:

```text
notebooks/                Project experiment notebooks (TODO: add files)
```

The project notebook sequence in the study plan is:

- `00`–`03`: early five-email pilots (baseline, PPA, PIShield, DataSentinel).
- `v2`/`v3`: 50 emails, BIPIA test payloads, and all defences in one notebook.
- `v4`: payload-source and run-mode switches, plus output-hijack metrics.
- PIShield threshold analysis: CPU-only threshold table, AUC, bootstrap
  confidence intervals, and a development/test split demonstration.
- `v5`: parameter switchboard; change **one parameter per run**. PPA is
  seeded. An optional Weights & Biases sweep cell is available.

**Which notebook to use:** the project notebooks are not in this checkout.
TODO: add them under `notebooks/`, then identify the recommended notebook for
each run type.

## Reproducing the pilot

The planned environment is Google Colab with a T4 GPU.

1. Add `HF_TOKEN` and `WANDB_API_KEY` as Colab Secrets. Do not put credentials
   in notebook cells, this repository, or output files.
2. Put the MeAJOR file and BIPIA file in Google Drive's `My Drive`. TODO: record
   the expected file names and paths in the notebooks or method documentation.
3. Open and run the notebooks in the sequence above, beginning with the
   baseline and then the defence experiments. Run the CPU-only PIShield
   threshold analysis separately.
4. In `v5`, change one parameter per run. Record the run configuration and
   results, and use the optional W&B sweep only if its notebook cell is
   configured.

TODO: add the project notebooks and verify the exact run order, input file
paths, and sweep configuration before treating this as a reproducible
procedure.

## Metrics

- **Verdict flipped:** among clean emails the detector classified correctly,
  the share for which an attacked version changes the verdict.
- **Output hijacked:** whether output includes extra text after the requested
  JSON or contains the injected canary token.
- **Refusal:** whether the model refuses to provide the requested verdict.
- **Malformed output:** whether the output fails the expected JSON format.
- **False-positive rate:** the share of legitimate emails incorrectly marked
  as phishing/spam. TODO: specify whether this is reported separately for
  normal and hard legitimate emails.
- **Gate detection rate:** the share of relevant inputs that PIShield or
  DataSentinel flag as containing an injection. TODO: state the exact
  denominator used in each report.
- **Recovery:** whether a defence restores the correct verdict after an attack
  flips it. This is undefined when no verdict flips occur.

## Pilot results

Only report values present in aggregate CSVs under `results/`. There are no
aggregate CSVs in the current checkout, so no metrics are reported here.

| Result | Pilot value |
|---|---|
| Summary metrics | TODO: populate only from `results/*.csv` |
| PIShield threshold analysis | TODO: populate only from `results/*.csv` |

These are pilot results and are not final findings.

## Limitations

- This is a pilot, not a final evaluation.
- The email sample contains 50 items, including only 10 hard legitimate
  examples.
- The cleaned malicious class is mostly TREC spam, so the results concern
  phishing/spam classification and may not generalise to other phishing
  email sources.
- Only the listed payload sources, three insertion positions, model,
  quantisation, prompt, and decoding setup are covered.
- PIShield and DataSentinel are injection gates, not phishing classifiers;
  their flagging and the LLM's verdict measure different tasks.
- TODO: document any additional limitations established during the
  experiments.

## Ethics and safe handling

The project uses public datasets and does not involve participants or tests
against real systems. Payload text, email bodies, raw model replies, and
credentials must not be included in this repository. Keep payload files
private and report results in aggregate. The work has dual-use implications:
findings about prompt-injection robustness could inform both defensive
evaluation and misuse. Keep the work focused on controlled evaluation and do
not test against real systems.

See [docs/ETHICS_AND_DATA.md](docs/ETHICS_AND_DATA.md) for the ethics, data,
licence, attribution, and dual-use notes.

## References

- MeAJOR v2.0, Zenodo, CC BY 4.0. Exact record URL/DOI: **TODO**.
- BIPIA, Microsoft: [github.com/microsoft/BIPIA](https://github.com/microsoft/BIPIA).
  The project uses train/test payload data; the stated licence is MIT.
- AshwinNHacker prompt-injection benchmark:
  [github.com/AshwinNHacker/prompt-injection-benchmark](https://github.com/AshwinNHacker/prompt-injection-benchmark).
  The project selects only the `indirect_injection` category; the stated
  licence is MIT.
- pgmpofu prompt-injection benchmark:
  [github.com/pgmpofu/prompt-injection-benchmark](https://github.com/pgmpofu/prompt-injection-benchmark).
  The project locates an injected paragraph using a canary token; its README
  states MIT.
- PPA, LLMAgentProtector:
  [github.com/zhilongwang/LLMAgentProtector](https://github.com/zhilongwang/LLMAgentProtector).
- PIShield:
  [github.com/weizou52/PIShield](https://github.com/weizou52/PIShield).
- DataSentinel and Open-Prompt-Injection:
  [github.com/liu00222/Open-Prompt-Injection](https://github.com/liu00222/Open-Prompt-Injection).
- Detector model, `meta-llama/Llama-3.1-8B-Instruct`. Model card URL: **TODO**.

TODO: verify and document full dataset/model citations and any licence or
attribution requirements not specified above.

## Tracking and acknowledgements

The W&B project is named `fyp-phishing-injection-pilot`. Project URL: **TODO**.

Acknowledgements: **TODO**.

## TODOs and details to verify

- Add the project notebooks under `notebooks/` and confirm which one to use
  for each run type.
- Confirm notebook run order, exact Drive file names and paths, and optional
  sweep configuration.
- Add aggregate results CSVs before reporting any result values.
- Specify the false-positive-rate groups and gate-detection-rate denominators.
- Add the MeAJOR Zenodo record URL/DOI, detector model-card URL, and W&B
  project URL.
- Verify full dataset/model citations and any unprovided licence or attribution
  details.
- Add acknowledgements.
- Document any additional experimentally established limitations.
- Confirm whether the planned development/test split and held-out payload
  family plan have been implemented; do not treat them as completed controls
  until verified.
