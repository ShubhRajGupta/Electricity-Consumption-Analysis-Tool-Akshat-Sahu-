# Electricity Consumption Analysis Tool

## Project Overview

This project is about electricity consumption analysis, mainly focused on household usage, peak hours, and daily trends, built as a minor level EDA project, not very complex, more learning oriented.  
Data used here is synthetic, created only to understand patterns, not taken from any real electricity board or source.


## Why this Project?

Electricity usage is something everyone uses daily, so analyzing it makes sense, also a good example to apply EDA concepts.  
Helps in understanding how electricity load changes during different times of the day, especially morning and evening, relates well with real life usage.


## Objectives

Main objective is analyzing electricity consumption, finding peak usage hours, visualizing trends using plots, understanding variation hour by hour and day by day, using basic statistical aggregation, without going too deep.


## Technologies Used

Python used as main language, NumPy for random data generation and calculations, Pandas for data handling, Matplotlib and Seaborn for plotting graphs, Gradio for simple interactive UI, Jupyter Notebook as execution environment.


## Dataset Description

Dataset is completely synthetic, generated inside the notebook itself, not real data.  
Contains fields like day number, hour of the day from 0 to 23, electricity usage in kWh.  
Higher consumption during morning and evening hours added intentionally to simulate realistic behavior.



## Features of the Project

Hourly electricity usage analysis, daily electricity consumption trend visualization, peak usage hour identification, line plots for better understanding, simple Gradio based interface, beginner friendly logic, no machine learning used.


## How the Project Works

First synthetic data is generated, then data is grouped by hour and by day, average hourly usage and total daily consumption calculated, plots generated to visualize patterns, peak hours extracted, final results shown using Gradio interface.



## How to Run the Project

Clone the repository, open the Jupyter notebook file, install required libraries if not already installed, run all cells in sequence, Gradio interface will open automatically in the browser.


## Project Level

College level minor project, medium difficulty, EDA focused, mainly for learning purpose, not production ready or industry level.



## Future Improvements

Can use real smart meter datasets, can add monthly or seasonal analysis, more visualizations, better UI, more statistics, maybe prediction features later.
