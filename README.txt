PhishShield AI

PhishShield AI is an AI-assisted phishing email detection and cybersecurity analysis system.

The project combines Machine Learning, Natural Language Processing (NLP), and cybersecurity analysis techniques to detect phishing attempts and identify malicious social engineering patterns in emails.

___________________________________________________

Project Objectives

- Detect phishing emails using Machine Learning
- Analyze suspicious email behavior
- Identify social engineering techniques
- Classify phishing attack types
- Generate AI-based threat levels
- Provide explainable phishing analysis

___________________________________________________

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- BeautifulSoup
- Matplotlib
- TF-IDF Vectorization
- Logistic Regression

___________________________________________________


Machine Learning Pipeline

1. Data Cleaning
- Remove unnecessary columns
- Rename dataset fields
- Prepare structured data

2. Text Preprocessing
- Convert text to lowercase
- Remove HTML tags
- Remove URLs
- Remove email addresses
- Remove special characters
- Remove extra spaces

3. Feature Extraction
- TF-IDF vectorization
- Convert text into numerical vectors

4. Model Training
- Logistic Regression classifier
- Train/Test split evaluation

5. Model Evaluation
- Accuracy analysis
- Classification report
- Confusion matrix visualization

___________________________________________________


Advanced Security Features

- Threat level scoring
- Explainable phishing analysis
- Social engineering detection
- Credential harvesting detection
- Financial scam detection
- Business Email Compromise (BEC) detection
- Suspicious indicator analysis
- AI-based threat evaluation

___________________________________________________


Attack Types Detected

- Credential Harvesting
- Financial Scam
- Fear/Urgency Manipulation
- Business Email Compromise (BEC)
- General Phishing Attempts

___________________________________________________


System Features

- Detect phishing emails
- Detect social engineering indicators
- Generate AI-based threat levels
- Analyze suspicious content
- Display phishing attack categories
- Generate security reports
- Interactive Streamlit interface

___________________________________________________


Performance

- Accuracy: ~96%
- Precision: High phishing detection performance
- Recall: Effective malicious email identification

___________________________________________________


How To Run

1. Install required libraries

py -m pip install -r requirements.txt

2. Run the Streamlit application

py -m streamlit run app.py


___________________________________________________

Future Improvements

- Real-time email scanning
- Browser extension integration
- Deep Learning implementation
- Multi-language phishing detection
- Advanced URL reputation analysis
