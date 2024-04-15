[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[NetworkCoding]] > [[Software Environment Setup]]

***

## Setting the python environment for the first time

Below are the step-by-step instructions on how to set up a python virtual environment dedicated for the project use.

- install [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) to manage python environment
- in anaconda prompt, create environment using the commands below:
  ```
  conda create python=3.7 rtree geopandas folium -n <environment_name>
  conda activate <environment_name>
  conda install -c conda-forge osmnx
  ```
- clone and install Network Wrangler [bicounty branch](https://github.com/wsp-sag/network_wrangler/tree/bicounty) from GitHub:
  ```
  cd <your_working_folder>
  git clone https://github.com/wsp-sag/network_wrangler
  cd network_wrangler
  git checkout bicounty
  pip install -e .
  ```
- clone and install Lasso [bicounty_emme branch](https://github.com/wsp-sag/Lasso/tree/bicounty_emme) from GitHub:
  ```
  cd <your_working_folder>
  git clone https://github.com/wsp-sag/Lasso
  cd Lasso
  git checkout bicounty_emme
  pip install -e .
  ```

## Test if the environment was set up successfully

- **(Optional)** Install [Visual Studio Code (VSCode)](https://code.visualstudio.com/)
- Create a Jupyter Notebook and select the previously created environment `<environment_name>` as the [kernal](https://code.visualstudio.com/docs/datascience/jupyter-kernel-management).
- Run the code snippet below to validate that the environment was set up successfully.
  ```
  import network_wrangler
  import lasso
  ```


