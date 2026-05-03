# Game-Winner-Prediction
Machine learning project to predict player performance and winning probability in PUBG using gameplay statistics and advanced data analysis.
#  PUBG Game Winner Prediction System

##  Project Overview
The **PUBG Game Winner Prediction System** is a machine learning project designed to predict a player’s final rank (`winPlacePerc`) based on in-game performance metrics.

By analyzing large-scale gameplay data, this system identifies patterns that contribute to winning strategies and helps players understand how different actions impact their performance.

##  Objective
- Predict player ranking (win percentage placement)
- Analyze gameplay behavior and performance metrics
- Identify key factors influencing match outcomes
- Support strategy improvement using data insights

##  Dataset
-  Total Records: ~4.4 million rows
-  Features: 29 attributes
-  Target Variable: `winPlacePerc`

### Key Features:
- Kills, Damage Dealt, Headshots
- Walk Distance, Ride Distance, Swim Distance
- Boosts, Heals
- Match Type (Solo/Duo/Squad)
- Kill Streaks, Longest Kill
- Team interactions (Revives, Assists)

##  Domain Understanding
The dataset represents real PUBG match data where:
- Player performance metrics act as KPIs
- Movement & survival influence ranking
- Combat stats reflect skill level
- Teamplay features impact squad performance

##  Tech Stack
- **Programming Language:** Python 🐍
- **Libraries:**
  - Pandas (Data Processing)
  - NumPy (Numerical Operations)
  - Matplotlib / Seaborn (Visualization)
  - Scikit-learn (Machine Learning)

##  Workflow
1. **Data Collection**
2. **Data Cleaning**
   - Handling missing values
   - Removing outliers
3. **Exploratory Data Analysis (EDA)**
   - Feature relationships
   - Correlation analysis
4. **Feature Engineering**
   - Creating meaningful gameplay metrics
5. **Model Building**
   - Regression models to predict `winPlacePerc`
6. **Model Evaluation**
   - Accuracy metrics (MAE, RMSE)
   - 
##  Key Insights
- High **damage dealt** strongly correlates with better ranking
- **Walk distance** indicates survival and positioning strategy
- **Boosts and heals** improve survival chances
- Balanced gameplay (combat + movement) leads to better outcomes
  
##  Results
- Built predictive model for player ranking
- Identified key gameplay factors affecting performance
- Created a scalable pipeline for large datasets
  
##  Use Cases
-  Player performance analysis
-  Game strategy improvement
-  Esports analytics
-  Data science portfolio project
  
##  Future Improvements
- Use Deep Learning models for better accuracy
- Real-time prediction system
- Deploy as a web application
- Add player recommendation system
  
##  Project Structure

├── dataset
├── Gamewinner.ipynb
├── outputs
└── README.md

##  Conclusion
This project demonstrates how machine learning can be applied to gaming analytics to extract meaningful insights and improve performance strategies.

##  Contact
- Name: Bhavesh Patil
- Email: bp012114@gmail.com
- LinkedIn: www.linkedin.com/in/bhaveshpatil0001
