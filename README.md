# Customer Complaint Analysis & Resolution Agent

An AI-powered customer complaint management prototype built using Python, Google Gemini API, Pandas, NumPy and Matplotlib.

## Overview

The Customer Complaint Analysis & Resolution Agent automates the initial analysis of customer complaints. It identifies sentiment, categorizes complaints, assigns priority levels and recommends suitable resolutions using a predefined rule-based engine.

Google Gemini is integrated to generate structured complaint analysis reports while trusted Python rules retain control over priority and resolution decisions.

## Key Features

- **Complaint preprocessing:** Validates and cleans complaint datasets.
- **Sentiment analysis:** Identifies positive, negative and neutral customer sentiment using keyword-based analysis.
- **Complaint categorization:** Classifies complaints into categories such as Fraud, UPI, ATM, Transactions and Technical Issues.
- **Priority assignment:** Assigns Critical, High, Medium or Low priority using predefined Python rules.
- **Resolution recommendations:** Suggests appropriate actions based on complaint categories and priority.
- **Gemini integration:** Generates professional complaint analysis and security evaluation reports.
- **Data visualization:** Displays complaint statistics using Matplotlib.
- **Interaction logging:** Stores complaint analysis results in CSV files.
- **Security evaluation:** Tests the Python decision engine against five prompt-injection scenarios.
- **Automated testing:** Validates dataset integrity, classification outputs, priority rules and input handling.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Google Colab | Development environment |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Google Gemini API | AI-generated reports |
| CSV | Dataset and interaction storage |

## System Architecture

Customer Complaint Input  
↓  
Input Validation and Preprocessing  
↓  
Sentiment Analysis and Categorization  
↓  
Python Rule-Based Decision Engine  
↓  
Priority Assignment and Resolution Recommendation  
↓  
Gemini-Powered Report Generation  
↓  
Visualization, Reporting and CSV Logging

## Complaint Priority Rules

| Priority | Description |
|---|---|
| Critical | Fraud and unauthorized transactions |
| High | Account access, UPI failures, ATM and serious transaction issues |
| Medium | Card delivery, technical issues and service charges |
| Low | General inquiries and positive feedback |

## Security

Customer complaint text is treated as untrusted input. Critical decisions are handled by Python rules rather than allowing customer instructions or Gemini-generated text to override them.

The project includes five prompt-injection security test scenarios and automated validation tests.

## Project Evaluation

- Original complaints analyzed: 10
- Additional complaints tested: 4
- Logged interactions: 14
- Prompt-injection tests passed: 5/5
- Automated tests passed: 11/11
- Automated test pass rate: 100%

## How to Run

1. Open the notebook in Google Colab.
2. Install the required Python dependencies.
3. Obtain a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
4. Enter the key securely when prompted by the notebook.
5. Execute the notebook cells in order.
6. Review the generated reports, CSV files and visualization dashboard.

**Important:** Never commit your Gemini API key or other credentials to GitHub.

## Limitations

- Sentiment analysis and categorization use keyword-based rules.
- Priority assignment is based on predefined business logic.
- Gemini generates explanatory reports; it does not perform actual banking transactions or resolve complaints in a banking system.
- The security evaluation covers the included test scenarios and does not guarantee immunity against all prompt-injection attacks.

## Future Enhancements

- More advanced NLP-based sentiment analysis.
- Machine-learning-based complaint classification.
- Interactive complaint management dashboard.
- Real-time complaint tracking.
- Database integration.
- Multilingual complaint support.

## Author

Developed as an AI-powered customer complaint analysis and resolution project using Python and Google Gemini API.