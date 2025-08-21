How to run the code:
🔹 Step-by-Step Guide
1. Clone the Repository

Clone the repository to get the source code and configuration files:

git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

2. Open in Google Colab (Recommended)

Go to Google Colab
.

Click File → Open Notebook → GitHub.

Paste the repo URL and open the main .ipynb notebook.

Alternatively, run the Python script locally in your IDE (VS Code, PyCharm, etc.).

3. Install Dependencies

Make sure you have the required Python libraries installed.

pip install pandas numpy matplotlib statsmodels openpyxl


openpyxl is required for Excel export.

4. Run the Code

Execute the notebook cells step by step (or run the script):

Step 1: Generate textile sales data (with COVID dip + Diwali seasonality).

Step 2: Fit SARIMA model on the dataset.

Step 3: Forecast sales for the next 5 years (2025–2029).

Step 4: Plot historical + forecasted sales with Diwali highlights.

Step 5: Export results to an Excel file.

5. Output

📊 Plot: Historical and forecasted sales with Diwali highlighted (orange bands).

📂 Excel file: textile_sales_forecast_2025_2029.xlsx containing monthly forecasts.

✅ Console message:

Forecast exported to 'textile_sales_forecast_2025_2029.xlsx'
