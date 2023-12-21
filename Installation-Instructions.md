# Installation Instructions

## 1. Directory Setup

Start by cloning the repository into the desired location.

e.g.
```
cd ~/github_repos/
git clone https://github.com/JGEnglishLab/ConSeqUMIDocker.git
```

## 2. Basic Installation

### 2.1. Conda Environment
Create an [anaconda](https://docs.anaconda.com/anaconda/install/) environment with python. Presuming you have `anaconda` installed, you can create a python environment with the following commands from the command line:

e.g.
```
conda create -y -n conseqDocker
conda activate conseqDocker
conda install python
```


### 2.2. ConSeqUMIDocker Dependencies 

Navigate into the ConSeqUMIDocker directory to install everything needed to run the GUI.

```
cd ConSeqUMIDocker
pip install -e .
```

## 3. Docker Instructions

### 3.1 Install Docker
If you do not already have docker installed on your machine see [here](https://docs.docker.com/get-docker/) for instructions to do so.

### 3.2 Pull the Docker Image
Now that you have Docker installed, pull the [image](https://hub.docker.com/r/samhimes92/conseqdocker-jge) from DockerHub by entering the following command. 
```
docker pull samhimes92/conseqdocker-jge
```
Note, the image is about 5gb. After you finish your analysis you can easily remove the image by running `docker rmi samhimes92/conseqdocker-jge`. You can re-pull it any time using the same `docker pull samhimes92/conseqdocker-jge` command.

## 4. Running ConseqUMI

Every time you open a new terminal, you will need to re-activate the conda environment created above. This is done by running:

```
conda activate conseqDocker
```
While in this environment run the following to start the user-friendly GUI.

```
conseqDocker
```
Once the GUI is started use it to select the desired analysis and files. See the [ConSeqUMI wiki](https://github.com/JGEnglishLab/ConSeqUMI/wiki) for more details on the work flows.