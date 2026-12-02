# 📂 Pandas – Data Import & Export
(practice)

A collection of hands-on Python exercises focused on importing, exporting, and handling data in different file formats using Pandas. This notebook explores CSV, JSON, Excel, and HTML data operations.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and file handling
- **JSON** – Structured data exchange
- **Jupyter Notebook** – Interactive coding environment

## 📚 Topics Covered

### 1. CSV File Operations
- Creating CSV files using Pandas
- Reading CSV files using `read_csv()`
- Displaying data using `head()` and `info()`
- Assigning custom column names using `names`
- Using `header=None` and `index_col`
- Handling missing values using `na_values`
- Selecting specific columns using `usecols`
- Reading limited rows using `nrows`
- Exporting DataFrames using `to_csv()`

### 2. JSON File Operations
- Loading JSON data using `json.loads()`
- Converting JSON data into DataFrames
- Exporting DataFrames using `to_json()`
- Working with `orient="records"`

### 3. Large CSV Processing
- Reading large files using `chunksize`
- Processing data in chunks
- Calculating averages across multiple chunks

### 4. Excel File Operations
- Creating Excel files using `ExcelWriter`
- Writing multiple sheets using `to_excel()`
- Reading Excel files using `read_excel()`
- Accessing sheet names using `ExcelFile`
- Reading multiple sheets from one workbook

### 5. HTML Table Extraction
- Reading HTML tables using `read_html()`
- Extracting tables from web pages
- Counting extracted tables
- Displaying specific tables using Pandas

## 📁 Repository Structure

```text
pandas-data-import-export-practicals/
│
├── LabQuestion.ipynb
└── README.md
```

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/pandas-data-import-export-practicals.git
   ```

2. Install the required libraries:

   ```bash
   pip install pandas openpyxl lxml html5lib jupyter
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `LabQuestion.ipynb` and run the cells.

## 🎯 Objective

To develop practical knowledge of data importing, exporting, and file handling using Pandas across different formats such as CSV, JSON, Excel, and HTML.

---

⭐ If you find this repository useful, feel free to star it!
