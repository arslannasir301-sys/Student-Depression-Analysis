# Student Depression Detection

This project explores a student depression dataset and trains a logistic
regression classifier in a Jupyter notebook.

## Project files

```text
Dataset/
├── README.md
├── requirements.txt
├── Student_Depression_Dataset.csv
└── student-depression-detection-97-beats.ipynb
```

The CSV must remain next to the notebook. The notebook reads it from the
current project folder.

## Setup in VS Code (Windows)

1. Open this folder in VS Code.
2. In the VS Code terminal, create a virtual environment and install the
   dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

3. Open `student-depression-detection-97-beats.ipynb`.
4. Select the `.venv` Python environment as the notebook kernel.
5. Run all cells from the beginning.

If the CSV cannot be found, make sure the notebook is running with this folder
as its working directory and that `Student_Depression_Dataset.csv` is present.

## Dataset

The dataset is from [Kaggle: Student Depression Detection Dataset](https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset).
The notebook performs exploratory analysis, preprocessing, model training, and
evaluation.

This is an educational machine-learning example, not a medical diagnostic
tool.
