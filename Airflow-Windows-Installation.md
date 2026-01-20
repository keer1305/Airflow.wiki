Welcome to the Airflow wiki!

Windows subsystem for Linux

Run this in windows search

Turn Windows features on or off

Run this in command prompt

wsl --install

Step 1: Update Your System

sudo apt update

Step 2: Install Python and Virtual Environment

sudo apt install python3 python3-pip

Install virtualenv:

sudo pip3 install virtualenv

Step 3: Create and Activate a Virtual Environment

mkdir airflow_project

cd airflow_project

Create a virtual environment:

virtualenv airflow_venv(once install)

source airflow_venv/bin/activate (Everytime we need to start with this)

Step 4: Install Apache Airflow with Constraints

Set Airflow constraints:

AIRFLOW_VERSION=2.6.2

PYTHON_VERSION="$(python --version | cut -d " " -f 2 | cut -d "." -f 1-2)"

CONSTRAINT_URL="[https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt](https://raw.githubusercontent.com/apache/airflow/constraints-$%7BAIRFLOW_VERSION%7D/constraints-$%7BPYTHON_VERSION%7D.txt)"

Install Apache Airflow using constraints:

pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"

Step 5: Initialize the Database

Set the Airflow home directory:

export AIRFLOW_HOME=~/airflow (everytime after source env)

Initialize the database:

airflow db init

Step 6: Start Airflow

Start the web server:

airflow webserver --port 8085

source ~projects/airflow_project/airflow_venv/bin/activate

cd projects/airflow_project/airflow_venv/bin
source activate

airflow scheduler

Accessing Airflow

http://localhost:8085/

Additional Steps

Set up the Airflow user (Optional):

 airflow users create \
  --username admin \
  --firstname keer \
  --lastname s \
  --role Admin \
  --email test@admin.com \
  --password root