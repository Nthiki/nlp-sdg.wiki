# Running the project for the first time

## Pre-requisites

1. Install [VSCode](https://code.visualstudio.com/download) and get it running on your machine
2. Install [Docker](https://docs.docker.com/get-docker/) on your machine


## Getting started

1. Clone the repo and open it in VSCode.

2. Open the terminal in VSCode and make sure that you are in the folder: `nlp-sdg`

3. Create a new python environment to host the project.

    ```
    conda create -n nlp-sdg python==3.8.8 -y
    ```
4. Activate your conda environment
    ```
    conda activate nlp-sdg
    ```

5. Since this is a kedro project, the first thing you will need to do is install kedro in your environment.

    ```
    pip install kedro
    ```
    *The first time you do this, you may get some error messages about missing packages. This is expected, do not worry about them, the next step will install them.*

6. Now that you have installed kedro, you must install all the project dependencies.

    ```
    pip install -r src/requirements.txt
    ```



7. We are now ready to build and run the pipeline. Before doing that, make sure that you have the kaggle `train.csv` dataset under the `data/01_raw/` folder:
<div align="center">
<img width=30% alt="image" src="https://user-images.githubusercontent.com/75297833/189345115-effe7ee3-cc38-4178-b73c-2d43d92d6eb6.png">
</div>
</br>

8. With all your dependencies installed and the training dataset in the correct folder, you can now build the docker container to house your kedro project.

    ```
    kedro docker build
    ```
*Here is some additional info regarding [kedro-docker](https://github.com/kedro-org/kedro-plugins/tree/main/kedro-docker)*

9. Now use the below command to run the dummy pipeline: 

    ```
    kedro docker run
    ```

10. The pipeline will start running and you should see some logs on your terminal, here is some sample output:

<div align="center">
<img width=40% alt="image" src="https://user-images.githubusercontent.com/75297833/189321291-abb8f7ec-e727-41e8-b626-7cc51a047f02.png">
</div>



