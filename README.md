# Data Processing Pipeline

Python pipeline that reads raw data from CSV/JSON/API, cleans it, handles missing values, type conversions, and edge cases.

## Features
- **Input Sources**: CSV, JSON, API
- **Data Cleaning**: Handles missing values, duplicates, type conversions
- **Logging**: Detailed logs saved to `logs/` folder
- **Configuration**: `.env` file for managing paths and settings

## Setup Instructions
1. Clone repo: `git clone https://github.com/your-username/data-processing-pipeline.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run pipeline: `python main.py --source csv`

## Key Libraries
- **pandas**: Data manipulation and cleaning
- **logging**: Error tracking and monitoring  
- **python-dotenv**: Environment config management
- **requests**: API data fetching

## Design Decisions
1. Used modular structure for easy testing and maintenance
2. Centralized config for changing paths without code changes
3. Comprehensive logging for debugging production issues
4. Handled edge cases: empty files, API timeouts, invalid types

## Output
Processed data saved to `data/output/processed_data.json`
