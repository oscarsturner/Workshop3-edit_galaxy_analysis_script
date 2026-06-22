# Data Directory

This directory contains the dataset used by `galaxies_analysis.py` for analyzing galaxy properties.

## Contents

This folder includes data files from the Sloan Digital Sky Survey (SDSS) containing measurements and properties of galaxies, including:

- **Distance measurements** - Spectroscopic redshift data used to estimate distances
- **Star formation rates** - Derived properties indicating the rate of star formation in each galaxy
- **Galaxy properties** - Additional spectrophotometric data for each object in the survey

## Data Format

The data files are provided in a tabular format compatible with Python's data analysis libraries (e.g., pandas, astropy.table).

## Usage

To use this data with `galaxies_analysis.py`, ensure this Data folder is in the same directory as the script, or update the file path in the code to point to this directory's location.

## Data Source

This data is sourced from the Sloan Digital Sky Survey (SDSS). For more information about SDSS, visit [https://www.sdss.org/](https://www.sdss.org/).

## Notes

- Do not modify the original data files to preserve data integrity
- Ensure proper citations of SDSS when using this data in publications
- See the main repository README for usage instructions and author information
