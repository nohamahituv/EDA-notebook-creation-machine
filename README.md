# EDA-notebook-creation-machine
This notebook runs a script on a folder containing CSV files or ZIP files containing CSV files.
The script creates an EDA notebook for each file individually, and displays the following information in the notebook:
-distribution plots for every numeric column
-correlation heatmap
-missing-values summary
-and a list of candidate features ranked by correlation with a chosen target column

**OPTIONAL**
-summary statistics made by LLM API (yours one) and display a textual explaination.


Key Features
The pipeline automatically scans a target directory and extracts ZIP files containing data. It uses nbformat to dynamically build custom Jupyter notebooks for each data folder.
The generated notebooks perform comprehensive visual and statistical analyses, including previewing data structure,
identifying missing values, plotting distribution histograms with KDE curves, and rendering correlation heatmaps.
It also includes a feature ranking mechanism relative to a defined target variable. The system executes these notebooks in the background via nbconvert and saves them fully populated with output.
Additionally, it features OpenAI API integration using gpt-4o-mini to generate concise verbal summaries of the dataset statistics.

Tech Stack
The project relies on Python 3.12 along with pandas, seaborn, and matplotlib for data analysis and visualization.
Notebook generation and background execution are managed using nbformat and nbconvert.
AI integration is handled via the openai and getpass libraries, all running within Google Colab and Google Drive.

Prerequisites
Before running the notebook, ensure you have mounted Google Drive in your Colab environment.
You will also need an OpenAI API key if you want to generate LLM insights, as well as an updated path to your parent data directory.

How to Use
Load the notebook into Google Colab and set your parent directory path in the code. When prompted, enter your OpenAI API key to enable automated text summaries,
or skip this step if not needed. Run all cells in the notebook. The pipeline will process the directories, create an EDA notebook named after each folder,
execute it in the background, and save the completed notebook directly to your drive.
