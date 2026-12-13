* Customer Feedback Analyzer

An interactive Python tool that sorts customer reviews into themes and summarizes recurring trends to support customer service decisions.

What it does:

* Categorizes reviews by shipping, product quality, pricing, and support
* Calculates average ratings
* Summarizes recurring trends across the reviews
* Presents the results in an interactive Streamlit dashboard\
  
Why it matters:

Businesses collect large amounts of customer feedback but rarely have time to read all of it. This project turns unstructured reviews into clear, data-driven takeaways that show where a company is doing well and where customers are running into problems.

Data note: The reviews in this project are sample data created for demonstration. No real customer information is used.

Tools:

Python, pandas, Streamlit

How to run:

1. Clone this repo
3. Install the dependencies: pip install -r requirements.txt
5. Start the app: streamlit run customer-feedback-analyzer/customer_feedback_analyzer.py

What I learned:

* How to categorize text data into themes so patterns are easier to see
* How to summarize ratings and trends in a way that supports business decisions
Possible next steps
* Add sentiment scoring to each review
* Chart the number of reviews per category
