# Lab 1 - Data Science Project

This repository contains Lab 1 for DS551, focusing on web scraping and data analysis.

## Project Overview

This project demonstrates:
- Web scraping using BeautifulSoup and requests
- Data processing with pandas and numpy
- Database operations with SQLite
- Image downloading and handling

## Setup Instructions

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd lab1
```

### 2. Create and activate virtual environment
```bash
python3 -m venv lab1_env
source lab1_env/bin/activate  # On Windows: lab1_env\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Install Jupyter kernel
```bash
python -m ipykernel install --user --name lab1_env --display-name "Python (lab1)"
```

### 5. Start Jupyter
```bash
jupyter notebook
```

## Usage

1. Open `lab01.ipynb` in Jupyter Notebook
2. Select the "Python (lab1)" kernel
3. Run the cells sequentially

## Project Structure

- `lab01.ipynb` - Main notebook with web scraping and analysis code
- `requirements.txt` - Python dependencies
- `sample_html.html` - Sample HTML file for parsing practice
- `population.db` - SQLite database with population data
- `temp_img.jpg` - Downloaded image file

## Data Sources

- Box Office Mojo - Movie box office data
- Wikipedia - Country population data
- Sample HTML - For parsing practice

## Dependencies

- requests - HTTP library
- beautifulsoup4 - HTML parsing
- pandas - Data manipulation
- numpy - Numerical computing
- scipy - Scientific computing
- scikit-learn - Machine learning
- torch/torchvision/torchaudio - Deep learning (PyTorch)
