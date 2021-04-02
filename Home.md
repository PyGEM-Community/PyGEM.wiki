# Python Glacier Evolution Model “PyGEM” Manual

David R. Rounce and Regine Hock

Correspondence to: David R. Rounce (drounce@cmu.edu)

Overview: Python Glacier Evolution Model (PyGEM) is an open-source glacier evolution model coded in Python that models the transient evolution of glaciers. Each glacier is modeled independently using a monthly time step. PyGEM has a modular framework that allows different schemes to be used for model calibration or model physics (e.g., climatic mass balance, glacier dynamics). The minimum data required to run the model is a glacier inventory, glacier characteristics (ice thickness, hypsometry, etc.), and climate data. PyGEM is currently under development to become compatible with the Open Global Glacier Model (OGGM; https://oggm.org/) to both leverage the pre-processing tools (e.g., digital elevation models, glacier characteristics) and their advances with respect to modeling glacier dynamics. Model parameters need to be calibrated and results should be validated using some form of mass balance data (altimetric, glaciological, geodetic, or gravimetric), runoff, snowline, or equilibrium line altitude data. The model has been developed to integrate large-scale global glacier datasets of glacier mass balance (e.g., Shean et al. (2020; Frontiers in Earth Science)) that are expected to be publicly available at the global scale in the near future. Specific details regarding model parameterization are in subsequent sections.

Table of Contents:
1. Getting Started (installation, data requirements, model structure)
2. Model Physics
3. Running the Model
