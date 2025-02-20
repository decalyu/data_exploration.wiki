📊 **Data Exploration & Management** 📂

Welcome to the next workshop of your AI journey! 🚀 In this workshop, you’ll learn how to explore and manage data using Jupyter Notebooks. Data is the foundation of AI, and understanding how to work with it is a key skill. Let’s dive in! 🌊

---

🖥️ **What You’ll Learn** 🎓

- How to load and explore data in Jupyter Notebooks.
- How to clean and organize data for AI projects.
- How to visualize data to uncover patterns and insights.

---

🚀 **Why is Data Important?** 🌟

- Data is like the fuel for AI. Without data, AI can’t learn or make decisions.
- By exploring and cleaning data, you can make sure your AI projects work well. ✅

---

🛠️ **What You’ll Need** 🧰

- A running Jupyter Notebook (see the previous section if you need help setting it up).
- A sample dataset (we’ll provide one for you).

---

📝 **Step-by-Step Guide** 📚

### 1. What is a Dataset? 🤔

A dataset is a collection of information, like a table with rows and columns. Each row is a single piece of data, and each column is a specific type of information.
For example, a dataset about flowers might have columns like sepal length, sepal width, and species.

---

### 2. Load a Dataset 📂

We’ll use a sample dataset called **Iris**. This dataset contains information about 150 flowers, including their sepal length, sepal width, petal length, petal width, and species.

#### **Import Libraries**

```python
# Import pandas to work with tables of data
import pandas as pd

# Import load_iris to load the Iris dataset
from sklearn.datasets import load_iris

# Print a confirmation message
print("Libraries imported successfully! 🎉")
```

Press **Shift + Enter** to run the code.

#### **Load the Dataset**

```python
# Load the Iris dataset
iris = load_iris()

# Turn the dataset into a table (called a DataFrame)
data = pd.DataFrame(iris.data, columns=iris.feature_names)

# Add a column for the flower species
data['species'] = iris.target

# Print a confirmation message
print("Dataset loaded successfully! 🎉")
```

Press **Shift + Enter** to run the code.

#### **View the Data**

```python
# Show the first 5 rows of the dataset
display(data.head())

# Print a confirmation message
print("First 5 rows of the dataset displayed! 🎉")
```

---

### 3. Explore the Data 🔍

#### **Check the Size**

```python
# Check the number of rows and columns in the dataset
print("Number of rows and columns:", data.shape)

# Print a confirmation message
print("Dataset size checked! 🎉")
```

#### **Get Summary Statistics**

```python
# Get statistics like mean, min, max, and more for each column
print("Summary statistics:")
print(data.describe())

# Print a confirmation message
print("Summary statistics displayed! 🎉")
```

---

### 4. Visualize the Data 📊

#### **Import Visualization Libraries**

```python
# Import matplotlib to create basic plots
import matplotlib.pyplot as plt

# Import seaborn to make plots look nicer
import seaborn as sns

# Print a confirmation message
print("Visualization libraries imported successfully! 🎉")
```

#### **Create a Scatter Plot**

```python
# Create a scatter plot of sepal length vs. sepal width, colored by species
sns.scatterplot(x='sepal length (cm)', y='sepal width (cm)', hue='species', data=data)

# Show the plot
plt.show()

# Print a confirmation message
print("Scatter plot created successfully! 🎉")
```

#### **Create a Bar Chart for Species Count**

```python
# Count different species
data['species_name'] = data['species'].map({0: 'Setosa', 1: 'Versicolor', 2: 'Virginica'})
species_counts = data['species_name'].value_counts()

# Create a bar chart
plt.figure(figsize=(6,4))
sns.barplot(x=species_counts.index, y=species_counts.values)

# Set titles and labels
plt.xlabel("Species")
plt.ylabel("Count")
plt.title("Distribution of Iris Species")
plt.show()

# Print a confirmation message
print("Bar chart for species distribution created successfully! 🎉")
```

---

🔧 **Troubleshooting Tips** 🔨

- **Plot Not Showing?** Make sure you’ve imported matplotlib and seaborn.
- **Dataset Not Loading?** Ensure the necessary libraries are installed.

---

📚 **Additional Resources**

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Tutorial](https://matplotlib.org/stable/contents.html)
- [Seaborn Documentation](https://seaborn.pydata.org/)

---

🚀 **Next Steps**

Ready for more? Head over to the next section: **🤖 Simple ML Model**


