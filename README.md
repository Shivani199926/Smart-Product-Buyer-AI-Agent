Smart Product Buyer AI Agent

An AI-powered Product Recommendation System built using Generative AI (GPT-4) that helps users find the best products based on their queries.
The system combines intelligent LLM-based reasoning with fallback rule-based logic to ensure accurate, consistent recommendations.

🚀 Features

🧩 AI + Rule-based Recommendations — Uses GPT-4 for context-aware suggestions and traditional logic when AI is unavailable.

📊 Visual Insights — Displays charts of product distribution, price trends, and category analysis using Matplotlib & Seaborn.

🛒 Dynamic Dataset — Contains product details such as category, brand, price, stock, and rating.

🔍 Interactive Search — Easily modify prompts to test product recommendations.

💾 Fallback Handling — If LLM response fails, rule-based recommendation ensures continuity.

🧰 Tech Stack

Language: Python

Libraries: Pandas, Matplotlib, Seaborn

AI Framework: OpenAI GPT (LLM)

Environment: Jupyter Notebook

📈 Visualizations

Total stock per category

Price distribution across products

Average ratings per brand

Product count by category

📂 Project Structure
SmartProductBuyer/
│
├── product_dataset.csv       # Dataset file
├── product_recommendation.ipynb  # Main Jupyter Notebook
├── README.md                 # Project documentation
└── visuals/                  # Folder for generated plots (optional)

🧮 How It Works

Load the product dataset using Pandas.

Preprocess the data (handle missing values, normalize text).

Generate AI-based recommendations using GPT prompts.

Apply rule-based fallback for offline predictions.

Create visual insights to explore data trends.

📊 Example Output
Top Recommended Products:
1. Nike Running Shoes (₹3,499)
2. Puma Sports Shoes (₹2,999)
3. Adidas Training Shoes (₹3,899)

💡 Future Enhancements

Add user purchase history–based personalization

Integrate real-time API for live product data

Deploy as a Streamlit or Flask web app


Shivani Dalvi
Data Analyst & Aspiring Data Scientist
📍 Pune, India
