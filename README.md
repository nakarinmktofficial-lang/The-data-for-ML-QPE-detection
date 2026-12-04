# Machine Learning Constraints on Low-Amplitude Quasi-Periodic Eruptions in AGN

This repository contains the Python code, Jupyter Notebooks, and observational data used in the paper: "Machine Learning Constraints on Low-Amplitude Quasi-Periodic Eruptions in AGN" (submitted to *The Astronomical Journal*).

## Authors

* Nakarin Mankatwit
* Poemwai Chainakun (Corresponding Author)
* Wasutep Luangtip

## Repository Contents

### Jupyter Notebooks
* `Pipeline 1.ipynb`: Executes the complete Pipeline 1 workflow, including synthetic QPE light curve generation, feature calculation, Random Forest model training, and SHAP feature importance calculations.
* `Pipeline 2.ipynb`: Executes the complete Pipeline 2 workflow, including synthetic QPE light curve generation, the construction of the CNN model, and the comprehensive training process.
* `Model deployment.ipynb`: Deploys the machine learning models trained in `Pipeline 1.ipynb` and `Pipeline 2.ipynb`, demonstrating their application on actual observational datasets.

**Note -** All synthetic light curves are simulated directly inside `Pipeline 1.ipynb` and `Pipeline 2.ipynb`; no pre-generated synthetic data files are stored in the repository.

### Trained model files
- `RF.pkl`: Contains the trained Random Forest classifier exported from `Pipeline 1.ipynb` for QPE detection.
- `Minmax_scaler.pkl`: Contains the fitted Min-Max scaler exported from `Pipeline 1.ipynb`, used to scale observational data consistently with the synthetic training data.
- `CNN.pkl`: Contains the trained Convolutional Neural Network regressor exported from `Pipeline 2.ipynb` for peak time prediction.

### Observation Data

The `Ob_data/` directory contains five *XMM-Newton* EPIC-pn light curves (0.2–2.0 keV) of GSN 069 used to evaluate overall pipeline performance:

- `0823680101_PN_source_lc_200_2000eV.fits`
- `0831790701_PN_source_lc_200_2000eV.fits`
- `0851180401_PN_source_lc_200_2000eV.fits`
- `0864330101_PN_source_lc_200_2000eV.fits`
- `0913990201_PN_source_lc_200_2000eV.fits`
## System Requirements and Dependencies

To run these notebooks, you will need Python 3.x and the following core libraries installed:

- `astropy`
- `joblib`
- `matplotlib`
- `numpy`
- `pandas`
- `pickle`
- `scikit-learn`
- `shap`
- `stingray`
- `tensorflow`

## License

This project is dedicated to the public domain under the **CC0 1.0 Universal (CC0 1.0) Public Domain Dedication** — see the [LICENSE](LICENSE) file for details.


