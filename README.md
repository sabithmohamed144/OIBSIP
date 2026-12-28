# OIBSIP — Oasis Infobyte Data Analytics Internship

A portfolio of five data analytics projects completed during the Oasis Infobyte Internship Program. Each project folder contains its Jupyter notebook and available supporting screenshots and local data files.

## Projects

| Task | Project | Notebook |
|---|---|---|
| 1 | Iris Flower Classification | [Iris_Classification.ipynb](Data_Analytics/Task1_Iris_Classification/Iris_Classification.ipynb) |
| 2 | Unemployment Analysis | [Unemployment_Analysis.ipynb](Data_Analytics/Task2_Unemployment_Analysis/Unemployment_Analysis.ipynb) |
| 3 | Car Price Prediction | [car_price_prediction.ipynb](Data_Analytics/Task3_Car_Price_Prediction/car_price_prediction.ipynb) |
| 4 | Email Spam Detection | [Email_Spam_Detection.ipynb](Data_Analytics/Task4_Email_Spam_Detection/Email_Spam_Detection.ipynb) |
| 5 | Sales Prediction | [Sales_Prediction.ipynb](Data_Analytics/Task5_Sales_Prediction/Sales_Prediction.ipynb) |

## Project summaries

- **Iris Flower Classification:** explores the Iris data available through scikit-learn and compares Random Forest and K-Nearest Neighbors classifiers.
- **Unemployment Analysis:** explores Indian unemployment datasets and visualizes trends.
- **Car Price Prediction:** prepares used-car listing data and compares regression models, including Linear Regression and Random Forest.
- **Email Spam Detection:** explores the UCI Spambase data and trains classification models, including Logistic Regression and Random Forest.
- **Sales Prediction:** analyzes advertising spend across TV, radio, and newspaper, then compares regression models.

## Folder layout

```text
OIBSIP/
├── Data_Analytics/
│   ├── Task1_Iris_Classification/
│   ├── Task2_Unemployment_Analysis/
│   ├── Task3_Car_Price_Prediction/
│   ├── Task4_Email_Spam_Detection/
│   └── Task5_Sales_Prediction/
├── .gitignore
└── README.md
```

## Getting started

Open a project's notebook in Jupyter Notebook, JupyterLab, or Google Colab. Install the libraries imported by that notebook if they are not already available. The notebooks use local CSV files for Tasks 2–5; those files are excluded from Git by default until their redistribution permissions are confirmed. Put each dataset in the `data/` location used by its notebook before running it. Task 1 loads Iris through scikit-learn.

Task notebooks expect to be run from their own project folders. Check each notebook's first data-loading cells if you open it from a different working directory.

## Data sources and redistribution

The project files include the following candidate sources, but a source URL in a README does not grant permission to redistribute a dataset:

- **Iris:** the notebook uses scikit-learn's built-in Iris data loader. The [UCI Iris page](https://archive.ics.uci.edu/dataset/53/iris) lists CC BY 4.0 for its downloadable dataset.
- **Spambase:** the accompanying `spambase.names` and `spambase.DOCUMENTATION` identify the [UCI Spambase dataset](https://archive.ics.uci.edu/dataset/94/spambase), listed by UCI under CC BY 4.0. Attribute UCI and the dataset authors if redistributing these files.
- **Car listings:** the filenames match files in Kaggle's [Vehicle dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho). Kaggle describes a database license, but the exact rights for the included contents and source-site terms should be confirmed before redistribution.
- **Unemployment:** the filenames are commonly associated with Kaggle's [Unemployment in India dataset](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india). Its license could not be confirmed from the available source information; check the dataset card and underlying data terms before sharing.
- **Advertising:** the file resembles the Advertising data listed on the [ISLR authors' data page](https://trevorhastie.github.io/ISLR/data.html). Confirm that this local copy is the same version and review applicable reuse terms before redistribution.

CSV files and serialized model files are ignored by `.gitignore` for now. The CSV files in the local draft are for the user's project work; they will not be included in Git unless explicitly allowed. Model files (`.pkl`) are also excluded: they are generated binary artifacts, add about 55 MB combined, and should only be loaded when trusted. Screenshots and notebooks are included in the draft.

## Notes

This repository is a learning portfolio. Model results depend on the data, preprocessing, and train/test split used in each notebook; review the notebooks for details before relying on them.

