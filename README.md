# Human Activity Recognition Using Machine Learning

This is the machine learning side of my IoT Portfolio project for CYS6002 (Securing the IoT). The idea was to see how well machine learning models could recognise human activities like walking, sitting and standing using accelerometer data from smartphones, and more importantly, how much the accuracy drops when you move from a clean public dataset to messier, real-world data.

## The datasets

- **Public dataset** – UCI's Human Activity Recognition with Smartphones dataset from Kaggle
- **Private datasets** – Collected ourselves using the Sensor Logger app, recording accelerometer readings while walking, sitting and standing
- **Combined dataset** – Public and private data merged together to see if it improves generalisation

## Models

I tested two models across all the datasets: Random Forest and Decision Tree. The point of testing both was to compare a simpler model against an ensemble one and see which held up better once real-world noise got involved.

## What's in this repo

| Notebook | What it does |
|---|---|
| `random-forest-with-public-dataset-by-saif.ipynb` | Random Forest on the public dataset |
| `random-forest-with-private-dataset-by-saif.ipynb` | Random Forest on my private sensor data |
| `random-forest-testing-on-combined-dataset.ipynb` | Random Forest on the combined dataset |
| `decision-tree-using-pulic-dataset-by-saif.ipynb` | Decision Tree on the public dataset |
| `combined_dataset_using_decision_tree_by_saif.ipynb` | Decision Tree on the combined dataset |
| `decision-tree-on-hiba-s-private-dataset-by-saif.ipynb` | Decision Tree tested on a teammate's dataset for comparison |
| `decision-tree-on-moiza-s-private-dataset.ipynb` | Decision Tree tested on another teammate's dataset |
| `random-forest-testing-on-abdul-private-dataset.ipynb` | Random Forest tested on a teammate's dataset |

## What I found

Random Forest beat Decision Tree pretty much every time. The public dataset gave the best accuracy by far, which makes sense since it's clean and controlled. Once I moved to the private datasets, accuracy dropped noticeably — real sensor data is noisy, and things like phone position and movement variation make a real difference. The combined dataset ended up being the best middle ground: not as clean as the public one, but more realistic, and it still performed better than the private data alone.

## Why this matters for security

Sensor data like this isn't as harmless as it looks. Accelerometer readings can reveal someone's location, movement habits and daily routine, which is exactly the kind of thing that becomes a privacy risk if it's not properly secured. This project fed into a wider conversation about IoT security — things like data leakage, tracking without consent, and weak device security — which is directly relevant to any environment relying on IoT and AI, healthcare being a good example.

## Author

Saif Abdul Samad Muhammad Shah
BSc (Hons) Cyber Security, Bath Spa University Academic Centre RAK, UAE
