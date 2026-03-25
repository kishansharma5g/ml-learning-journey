# ml-learning-journey
this is my second Repository<br>Creted by kishan
import numpy as np        # numpy is use to create numpy array
import pandas as pd       # pandas is use to load the data
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score 

# Loading the dataset to a pandas dataframe

sonar_data = pd.read_csv('C:\VS Code\PYTHON\machine learning\sonar.py\sonar data.csv',header=None)

# sonar_data.head()
sonar_data.shape
sonar_data.describe() 

sonar_data[60].value_counts()
sonar_data.groupby(60).mean()

# seprating data and labels

x = sonar_data.drop(columns = 60,axis = 1)
y = sonar_data[60]

print(x)
print(y)
