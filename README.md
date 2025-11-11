# 2020 Timecentric Twitter Analysis: An Academic Project

## Project Overview
This project provides a comprehensive toolkit for analyzing Twitter (now X) data from 2020 using various weighting schemes. It enables the collection, storage, and visualization of tweets through a multi-stage pipeline involving Elasticsearch crawling, database migration, optional API-based updates, and advanced parsing with analytical functions. The implementation emphasizes time-centric analysis, making it suitable for researching temporal patterns in social media data.

Key features include:
- Crawling historical tweets via Elasticsearch.
- Porting data to a MySQL/MariaDB database for persistent storage.
- Updating datasets using the official Twitter API.
- Parsing and analyzing tweets with customizable weighting schemes, supported by graphical visualizations.

This setup offers practical value for data science enthusiasts, demonstrating end-to-end data pipelines: from acquisition and storage to processing and insight generation. It serves as an excellent resource for exploring social media analytics, database interactions, and Python-based automation.

For detailed background and research context, refer to the original documentation: [Analyze Twitter Data with Different Weighing Schemes](https://dbsvm-hiwi.ifi.uni-heidelberg.de/wiki/index.php/Analyze_Twitter_Data_with_different_Weighing_Schemes).

## Architecture Overview
The project is divided into four modular components, each handling a distinct phase of the data workflow:

- **Elasticsearch Crawler**: Retrieves historical tweets using Elasticsearch queries.
- **Database Porter**: Transfers crawled data into a structured MySQL/MariaDB database.
- **Twitter API Recrawler**: Updates the database with fresh or additional data via the official Twitter API (optional).
- **Twitter Parser**: Performs analysis on stored data, including weighting schemes, statistics, and visualizations using Matplotlib.

### Required Python Modules
The project relies on the following standard and third-party libraries (importable via standard Python environments):
- `json`
- `os`
- `requests`
- `calendar`
- `mysql.connector`
- `re`
- `datetime`
- `tkinter`
- `matplotlib`
- `csv`
- `requests_oauthlib`
- `selenium`
- `time`
- `webdriver_manager`

## System Requirements
### General Prerequisites
- Linux-based operating system.
- Python 3.7 or higher.
- MySQL or MariaDB database server.
- Stable internet connection (required for crawling and API interactions).

## Setup and Running the Project
### Installation
1. Clone the repository from GitHub.
2. Navigate to the project directory.
3. Install any missing Python dependencies using pip (if not already present):
- pip install requests mysql-connector-python requests-oauthlib selenium webdriver-manager matplotlib
### Configuration
- Place configuration files in the same directory as the corresponding Python script.
- Edit these files to include sensitive information (e.g., database credentials, Twitter API keys, usernames, and passwords).
- Example configurations are provided within each component's subsection in the original documentation.

### Execution Order
The components follow a logical sequence, though they can be run independently where feasible:
1. **Elasticsearch Crawler** (required for initial data population).
2. **Database Porter** (transfers data to SQL; must follow Step 1).
3. **Twitter API Recrawler** (optional; for updating the database with new data).
4. **Twitter Parser** (analysis; can be run after Steps 1–2, regardless of Step 3).

#### 1. Elasticsearch Crawler
cd "elasticsearch crawler"
python3 twitterCrawler.py

#### 2. Database Porter
cd "database porter"
python3 twitterPorter.py

#### 3. Twitter API Recrawler (Optional)
cd "twitter api crawler"
python3 twitterApiCrawler.py

#### 4. Twitter Parser
cd "twitter parser"
python3 main.py

## Key Design Decisions
- **Modular Structure**: Separating crawling, porting, updating, and parsing allows for flexible execution and easier maintenance.
- **Dual Data Sources**: Combines Elasticsearch for bulk historical data with the official API for targeted updates, balancing comprehensiveness and freshness.
- **GUI Support**: Integration of Tkinter enables interactive elements in the parser for user-friendly analysis.

## Potential Enhancements
With additional development time, consider the following improvements:
- **Automation Scripts**: Create a master script to orchestrate the entire pipeline with error handling and logging.
- **Dockerization**: Containerize the application for cross-platform compatibility and simplified deployment.
- **Enhanced Security**: Implement environment variables or secret managers for credentials instead of plaintext config files.
- **Modern API Migration**: Update to the latest X API endpoints (v2) and handle rate limits more robustly.
- **Testing**: Add unit tests for data integrity and integration tests for the full pipeline.

## Reflective Insights
This project exemplifies best practices in data engineering for social media research, including scalable crawling, relational storage, and reproducible analysis. It is particularly valuable for studying 2020 events (e.g., elections, pandemics) through a temporal lens.

### Recommended Use Cases
- Academic research on tweet sentiment over time.
- Exploring weighting schemes for information retrieval.
- Learning full-stack data pipelines with Python.

### Tech Stack Rationale
Python was chosen for its rich ecosystem in data processing (Matplotlib, Selenium) and database connectivity (mysql-connector). MySQL/MariaDB provides robust querying for analytical workloads, while Elasticsearch excels in full-text search for initial data discovery.

This repository serves as a solid foundation for hands-on learning in social media data analysis, API integration, and visualization techniques. Experimentation with different weighting schemes is encouraged to derive meaningful insights from large-scale tweet datasets.
