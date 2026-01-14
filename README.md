#CodeAlpha_ EXPLORATORY-DATA-ANALYSIS
import pandas as pd
df = pd.read_csv('/content/fifa_eda.csv.zip', compression='zip')
print('FIFA dataset loaded successfully. Displaying the first 5 rows:')
display(df.head())

print('DataFrame Info:')
df.info()

print('\nDataFrame Shape:')
print(df.shape)

print('\nMissing Values:')
print(df.isnull().sum())

print('Descriptive Statistics for Numerical Columns:')
df.describe()

import matplotlib.pyplot as plt
import seaborn as sns


attributes = ['Overall', 'Potential', 'Age', 'Value', 'Wage']


fig, axes = plt.subplots(nrows=2, ncols=3, figsize=(18, 12))
axes = axes.flatten() 
for i, attribute in enumerate(attributes):
    sns.histplot(df[attribute].dropna(), kde=True, ax=axes[i], color='skyblue')
    axes[i].set_title(f'Distribution of {attribute}', fontsize=14)
    axes[i].set_xlabel(attribute, fontsize=12)
    axes[i].set_ylabel('Number of Players', fontsize=12)

for j in range(i + 1, len(axes)):
    fig.delaxes(axes[j])

plt.tight_layout()
plt.show()

import matplotlib.pyplot as plt
import seaborn as sns


categorical_attributes = ['Preferred Foot', 'Work Rate', 'Body Type', 'Position']


fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(16, 12))
axes = axes.flatten() 
    sns.countplot(data=df, x=attribute, ax=axes[i], palette='viridis')
    axes[i].set_title(f'Count of {attribute}', fontsize=14)
    axes[i].set_xlabel(attribute, fontsize=12)
    axes[i].set_ylabel('Count', fontsize=12)
    axes[i].tick_params(axis='x', rotation=45) 
plt.tight_layout()
plt.show()

import matplotlib.pyplot as plt
import seaborn as sns

categorical_attributes = ['Preferred Foot', 'Position']


fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(16, 6))
axes = axes.flatten() 
for i, attribute in enumerate(categorical_attributes):
    sns.countplot(data=df, x=attribute, ax=axes[i], palette='viridis', hue=attribute, legend=False)
    axes[i].set_title(f'Count of {attribute}', fontsize=14)
    axes[i].set_xlabel(attribute, fontsize=12)
    axes[i].set_ylabel('Count', fontsize=12)
    axes[i].tick_params(axis='x', rotation=45)

plt.tight_layout()
plt.show()

import matplotlib.pyplot as plt
import seaborn as sns

numerical_features = ['Age', 'Overall', 'Potential', 'Value', 'Wage', 
                      'International Reputation', 'Skill Moves', 'Height', 'Weight', 'Release Clause']


df_corr = df[numerical_features].dropna()


correlation_matrix = df_corr.corr()


plt.figure(figsize=(12, 10))
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', fmt=".2f", linewidths=.5)
plt.title('Correlation Matrix of Key Numerical Player Attributes', fontsize=16)
plt.xticks(rotation=45, ha='right')
plt.yticks(rotation=0)
plt.tight_layout()
plt.show()
