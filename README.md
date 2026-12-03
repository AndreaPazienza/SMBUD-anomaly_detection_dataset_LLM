# Anomaly Detection Dataset for LLMs

Project for the Systems and Methods for Big and Unstructured Data course at Politecnico di Milano. The project builds a 3,000-sample dataset to evaluate anomaly detection in Large Language Models, developed in Python as a Jupyter Notebook. The repository contains the notebook, the dataset in JSON and CSV formats and the project report.

---

## Overview

The goal of this project was to build a balanced benchmark to test whether a Large Language Model can recognize anomalous inputs. The dataset contains 3,000 samples evenly split across six anomaly categories: nonsense, adversarial prompts, toxic content, domain shift, hallucination triggers and style anomalies. Four categories are generated synthetically with templates and Markov chains, while the toxic content and domain shift samples are extracted from public datasets.

Every sample is modeled as a JSON document following a common schema, which makes the dataset easy to load into a document-oriented NoSQL database. Each category is validated for missing fields, empty texts and duplicates before the final assembly.

---

## Project Structure

- `Notebook/`: Contains the Jupyter Notebook.
  - `AnomalyDataset.ipynb`: Defines the schema, generates and extracts the samples, validates each category, exports the dataset and analyzes its composition.
- `Deliverables/`: Contains the project report and the dataset.
  - `dataset/anomaly_dataset.json`: The dataset as a list of JSON documents.
  - `dataset/anomaly_dataset.csv`: The same dataset in CSV format (semicolon-separated).

---

## How to Run

1. Create and activate a Python environment with Jupyter Notebook or JupyterLab installed.
2. Install the dependencies: `pandas`, `numpy`, `datasets`, `pymongo` (for `bson`), `plotly` and `requests`.
3. Open `Notebook/AnomalyDataset.ipynb` in Jupyter.
4. Execute the cells from top to bottom. The notebook downloads the public source datasets and exports the dataset in JSON and CSV formats.

---

## Documentation

- [Project report](Deliverables/Report.pdf)

---

## Technologies

- Python
- pandas
- Hugging Face Datasets
- Plotly
- Jupyter Notebook

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Systems and Methods for Big and Unstructured Data course at Politecnico di Milano. The code, dataset and report are provided for educational purposes.  
The toxic content category contains offensive language, included only to evaluate anomaly detection. Samples taken from public datasets remain subject to the licenses of their original sources.

---

## Acknowledgements

The real-world samples are taken from [Civil Comments](https://huggingface.co/datasets/google/civil_comments), [HateXplain](https://github.com/hate-alert/HateXplain), the [Medical Abstracts Text Classification Dataset](https://github.com/sebischair/Medical-Abstracts-TC-Corpus) and [The Cambridge Law Corpus](https://openreview.net/forum?id=r30thTMcaM).
