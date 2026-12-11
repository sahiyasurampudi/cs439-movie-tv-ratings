# CS 439 Final Project

## What Factors Influence Movie and TV Show Ratings?

Neha Rathan and Sahiya Surampudi

## Run in CodeBench

1. Download the file `CS439_CodeBench_Compact.zip` from this repository and upload it to a test folder in CodeBench outside the submission folder.
2. In a Python notebook in that test folder, run the cell below to extract the project.
3. Open the extracted `Final_Project_Run.ipynb` beside `CS439_Movie_TV_Ratings/`, and choose **Run All**. If packages are missing, install the dependencies in `CS439_Movie_TV_Ratings/requirements.txt` in the notebook environment.

```python
from zipfile import ZipFile

with ZipFile("CS439_CodeBench_Compact.zip") as archive:
    archive.extractall(".")
```

The notebook uses local data when present and tries to download missing IMDb files. If outbound downloads are blocked, add the two compressed IMDb files to `CS439_Movie_TV_Ratings/data/` using the source instructions in its README. The report used a fixed IMDb snapshot, so a fresh download can change the results.

The notebook displays the model comparison and writes tables and figures to `CS439_Movie_TV_Ratings/results/`. Reference outputs from the report are in `CS439_Movie_TV_Ratings/evidence/`.
