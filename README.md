# NFL Big Data Bowl 2026 — Modular Pipeline

## Disclaimer
This project was exported directly from Google Colab, so some parts of the code (like Google Drive imports, directory structure, or Kaggle API paths) are personalized to my environment and may require adjustments before running locally.

## About the Project
This is my first attempt at building a **modular pipeline** for the **NFL Big Data Bowl 2026**.  
The core idea was to see how far I can get using **XGBoost** and other **tree-based models**, and to use this competition as an excuse to dive deeper into feature engineering and a clean, modular workflow.

The project is split into three Jupyter notebooks:

- **`1_eda.ipynb`** - a brief exploration of the data  
- **`2_feature_engineering_preprocessing.ipynb`** - broad and extensive feature engineering + preprocessing  
- **`3_modeling.ipynb`** - experimenting with XGBoost, LightGBM, and CatBoost

## The Challenge
The task for this year’s Big Data Bowl is to **predict the movement of a football player while the ball is in the air**, based only on pre-throw information.

Realistically, because this is essentially a **kinematics** problem, the best-performing solutions will probably revolve around **neural networks**, especially those that exploit spatial structure or interactions between players.

But that wasn’t the point of this project.

My goal here was to:
- explore how far decision trees can be pushed in this context,  
- build a strong feature engineering foundation,  
- and structure everything in a way that’s easy to expand later.

## Results
Surprisingly, this early tree-based pipeline managed to reach **20th place on the public Kaggle leaderboard** at the very start of the competition (out of ~400 participants).

Of course, it didn’t stay there for long — once people started adding things like:  
- neighborhood information about surrounding players (in decision trees implementations),  
- and especially **neural networks architectures**,  

more advanced solutions quickly took over.

Still, this project represents a solid starting point and a foundation for future iterations with richer features and potentially neural architectures.

