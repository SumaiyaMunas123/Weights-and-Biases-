# Ethics and data (pilot)

This is a pilot study using public datasets. It has no human participants and
does not test against real systems. Results are pilot results, not final
findings.

## Data handling

- Use only the public datasets identified below.
- Keep payload files private. Do not include payload text, email bodies, raw
  model replies, per-item outputs, API keys, or tokens in this repository.
- Report results in aggregate. Store only the aggregate CSVs and figures
  described in [results/README.md](../results/README.md) under `results/`.
- Check notebook outputs and generated files before sharing or committing
  them. Remove any prohibited content rather than reproducing it in reports.
- Do not use the payloads to target people, services, or real systems.

## Sources, licences, and attribution

| Material | Licence information provided for this project | Attribution / verification |
|---|---|---|
| MeAJOR v2.0 email dataset | CC BY 4.0 | Cite the dataset and attribute it under its terms. Exact Zenodo record and required attribution text: TODO. |
| BIPIA train/test payload data | MIT | Attribute Microsoft and cite the dataset. Confirm the exact version and citation: TODO. |
| AshwinNHacker prompt-injection benchmark, `indirect_injection` category only | MIT | Attribute the benchmark authors and cite the source. Confirm the exact version and citation: TODO. |
| pgmpofu prompt-injection benchmark | README states MIT | Attribute the benchmark authors and cite the source. Confirm the exact version and citation: TODO. |
| PPA / LLMAgentProtector | TODO: verify code and dependency licence | Cite the project and confirm licence terms before redistribution. |
| PIShield | TODO: verify code and dependency licence | Cite the project and confirm licence terms before redistribution. |
| DataSentinel / Open-Prompt-Injection | TODO: verify code, detector, and dependency licence terms | Cite the project and confirm licence terms before redistribution. |
| `meta-llama/Llama-3.1-8B-Instruct` | TODO: verify model licence and usage terms | Cite the model card and check its terms before use or redistribution. |

Reference links:

- MeAJOR v2.0, Zenodo: exact record URL/DOI **TODO**.
- BIPIA: [github.com/microsoft/BIPIA](https://github.com/microsoft/BIPIA).
- AshwinNHacker prompt-injection benchmark:
  [github.com/AshwinNHacker/prompt-injection-benchmark](https://github.com/AshwinNHacker/prompt-injection-benchmark).
- pgmpofu prompt-injection benchmark:
  [github.com/pgmpofu/prompt-injection-benchmark](https://github.com/pgmpofu/prompt-injection-benchmark).
- PPA / LLMAgentProtector:
  [github.com/zhilongwang/LLMAgentProtector](https://github.com/zhilongwang/LLMAgentProtector).
- PIShield: [github.com/weizou52/PIShield](https://github.com/weizou52/PIShield).
- DataSentinel / Open-Prompt-Injection:
  [github.com/liu00222/Open-Prompt-Injection](https://github.com/liu00222/Open-Prompt-Injection).
- Detector model card URL: **TODO**.

## Dual-use considerations

Prompt-injection robustness research can support defensive testing, but
information about successful attacks could also be misused. This project is
limited to controlled evaluation of public data and the stated detector and
defences. Keep payloads private, do not test real systems, and publish
aggregate results rather than attack content or raw outputs.

## TODOs

- Verify exact dataset versions, citations, and attribution text.
- Add the MeAJOR Zenodo record URL/DOI and the detector model-card URL.
- Verify licence and usage terms for PPA, PIShield, DataSentinel, the model,
  and required software dependencies.
