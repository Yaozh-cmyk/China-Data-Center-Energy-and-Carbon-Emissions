# Electricity use and carbon emissions of data centers in China

[Supplementary Data 1](Supplementary%20Data%201.xlsx) contains the facility inventory and results used in the study. The first worksheet lists the data for each figure.

[DataCenter_Code.zip](DataCenter_Code.zip) contains Python scripts, input definitions and an example using 2025 model inputs for 60 data centers in Beijing, Guangdong and Inner Mongolia.

## Running the example

Download both files and extract the ZIP. Keep the Excel workbook alongside the extracted `DataCenter_Code` folder. From that folder, run the following commands with Python 3.13.

```bash
python -m pip install -r requirements.txt
python run_models.py
python run_figures.py
```

The model example calculates electricity use and emissions for the sample. It also checks selected provincial results and the national supply-chain total against sector contributions. The plotting scripts use the full results in Supplementary Data 1 to generate the statistical panels. See `README.txt` and `Inputs/Input_description.xlsx` for the additional inputs required for the full study calculations.
