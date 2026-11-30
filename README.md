# Anomaly Detection Dataset for LLMs

This repository contains a project developed for the Systems and Methods for Big and Unstructured Data course at Politecnico di Milano. The project builds a balanced benchmark of synthetic and real-world text samples to evaluate how Large Language Models (LLMs) handle anomalous inputs, implemented in a Jupyter Notebook. The repository contains the notebook, the final dataset in JSON and CSV formats, and the project report.

---

## Overview

The goal of this project was to build a balanced dataset to test whether an LLM can recognize anomalous inputs. The dataset contains 3,000 samples evenly split across six anomaly categories: nonsense, adversarial prompts, toxic content, domain shift, hallucination triggers, and style anomalies. Four categories are generated synthetically, while the toxic content and domain shift samples are extracted from public datasets.  
Every sample is modeled as a JSON document following a common schema, which makes the dataset easy to load into a document-oriented NoSQL database. Each category is validated for missing fields, empty texts, and duplicates before the final assembly.

---

## Project Structure

- `Notebook/`: Contains the Jupyter Notebook used to build and analyze the dataset.
  - `AnomalyDataset.ipynb`: Defines the common schema, generates the synthetic categories, extracts and cleans the real-world samples, validates each category, assembles and exports the final dataset, and analyzes its composition.
- `Deliverables/`: Contains the project report and the final dataset.
  - `dataset/anomaly_dataset.json`: The final dataset as a list of JSON documents.
  - `dataset/anomaly_dataset.csv`: The same dataset in CSV format (semicolon-separated).

---

## How to Run the Project

1. Create and activate a Python environment with Jupyter Notebook or JupyterLab installed.
2. Install the required dependencies: `pandas`, `numpy`, `datasets`, `pymongo` (for `bson`), `plotly`, and `requests`.
3. Open `Notebook/AnomalyDataset.ipynb` in Jupyter.
4. Execute the cells from top to bottom. The notebook downloads the public datasets used for the real-world categories from Hugging Face and GitHub, then exports the final dataset in JSON and CSV formats.

---

## Documentation

- [Project Report](Deliverables/Report.pdf)

---

## Technologies

- Python
- Jupyter Notebook
- pandas
- Hugging Face Datasets
- JSON document modeling (NoSQL)
- Plotly

---

## License

This project is released under the MIT License.

---

## Notes

This project was developed as part of a university course in big and unstructured data. The code, dataset, and report are provided for educational purposes.  
The toxic content category contains offensive language, included only to evaluate anomaly detection. Samples taken from public datasets remain subject to the licenses of their original sources.
