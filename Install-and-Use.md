This page provides information about how to install all the required package dependencies. For more information about the components of this application, please check other wiki pages.

# Installation using virtualenv #

## Install Python ##

- sudo apt-get update
- sudo add-apt-repository ppa:fkrull/deadsnakes
- sudo apt-get install -y python3.5
- sudo apt-get install -y build-essential libssl-dev libffi-dev python-dev
- sudo apt-get install -y python3-pipl


## Install virtualenv ##

- sudo apt-get install -y python3-venv
- python3 -m venv .env
- source .env/bin/activate

This will create a virtual environment after installing virtualenv and activate it.

## Install Graph-Tool ##
- sudo apt-get install -y expat
- sudo apt-get install -y libsparsehash-dev
- sudo apt-get install -y gtk+3
- sudo apt-get install -y libboost-all-dev
- sudo apt-get install -y libcairo2-dev
- sudo apt-get install -y gfortran libopenblas-dev liblapack-dev
- sudo apt-get install -y libcgal-dev
- sudo apt-get install -y graphviz graphviz-dev libgraphviz-dev pkg-config
- pip3 install pycairo  
- echo 'deb http://downloads.skewed.de/apt/xenial xenial universe' | sudo tee -a  /etc/apt/sources.list
- echo 'deb-src http://downloads.skewed.de/apt/xenial xenial universe' | sudo tee -a  /etc/apt/sources.list
- @@ -46,13 +46,11 @@ cd examples/python
- make python3
- python3 example-networkx.py

## Install nltk corpus wordnet ##

- python3 -m nltk.downloader wordnet
 
## Install python packages ##

Go to the folder containing the project:

- cd "$PROJECT_PATH"
- cd ..
- pip3 install -r requirements.txt
- deactivate