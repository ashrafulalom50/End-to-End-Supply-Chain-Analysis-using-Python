# End-to-End Supply Chain Analysis Using Python

An exploratory analysis of e-commerce order fulfillment, shipping delays, profitability, and late-delivery risk. The project uses the DataCo supply chain dataset and presents its findings in a Jupyter notebook and a management report.

## Key findings

The accompanying report analyzes 172,765 orders after excluding canceled shipments. It reports that 54.71% of orders shipped later than their scheduled shipping time. First Class and Second Class had the highest reported late rates (100% and 79.8%, respectively). A Random Forest classifier is reported at 74% accuracy, with 79% precision and 75% recall for late orders.

These are figures reported by the project; the dataset is not included here, so they have not been independently reproduced from this repository.

## Project contents

- `code/supply_chain_analysis.ipynb` — data cleaning, exploratory analysis, visualizations, and a late-delivery classification model.
- `Report/Global_Ecommerce_Delivery_Business_Report.docx` — business findings, recommendations, and limitations.
- `data/README.md` — instructions for placing the source dataset locally.

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- Packages listed in `requirements.txt`
- The DataCo supply chain CSV dataset, obtained from its authorized source

## Setup and run

1. Clone this repository and open a terminal in its folder.
2. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS or Linux, use `python3 -m venv .venv` and `source .venv/bin/activate`.

3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Place the source CSV at `data/DataCoSupplyChainDataset.csv`. See `data/README.md` for details. Dataset files are intentionally excluded from Git.
5. Start Jupyter and open `code/supply_chain_analysis.ipynb`:

   ```bash
   jupyter lab
   ```

Run the notebook cells from top to bottom. The notebook loads the CSV from the `data/` folder relative to the repository root.

## Analysis workflow

1. Inspect the source data and remove redundant, identifying, or constant columns; exclude canceled shipments.
2. Calculate order-to-ship time, schedule variance, delay flags, and profitability groups.
3. Compare delay rates by shipping mode, region, customer segment, department, order status, and order time.
4. Train a Random Forest classifier using frequency-encoded categorical features and SMOTE on the training split.
5. Review results and business recommendations in the report.

## Definitions and limitations

- **Delay** is order-to-shipment days minus scheduled shipment days; a positive value is counted as late. This measures fulfillment shipment timing, not final delivery to the customer.
- The dataset's `Late_delivery_risk` label differs from the notebook's delay calculation, so their late counts are not identical.
- The report describes profit on delayed orders as profit exposed to delivery problems, not as a loss caused by delay.
- Model results come from one train/test split. The report recommends further validation before operational use.
- The notebook's frequency encoding is calculated before the train/test split. For rigorous evaluation, fit encodings on training data only and apply them to held-out data.
- The report's regional root-cause example focuses on Central Africa; it should not be treated as a complete comparison of all regions.

## Data and privacy

The source dataset is not bundled with this repository. Obtain it only from an authorized source and follow its terms. The notebook drops several customer identifiers and contact fields during cleaning, but the raw dataset can contain sensitive information. Do not commit raw or processed data files.

