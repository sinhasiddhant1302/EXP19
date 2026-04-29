## Experiment 19: Real World Visualization Techniques

### **Aim:**

To study and implement real-world data visualization techniques using Python libraries such as **Matplotlib**, **Plotly**, **Pandas**, **NumPy**, and **SciPy** for representing hierarchical, comparative, flow-based, and multidimensional data.

---

## **Theory:**

Data visualization plays an important role in real-world analytics because complex datasets become easier to understand when represented graphically. Specialized charts are used when basic graphs such as bar charts or line charts are not sufficient.

Python provides powerful visualization libraries:

* **Matplotlib** – Used for static plotting and scientific graphs.
* **Plotly** – Used for interactive and advanced visualizations.
* **Pandas** – Used for data storage and manipulation.
* **NumPy** – Used for numerical arrays and calculations.
* **SciPy** – Used for clustering and advanced mathematics.

### **Visualizations Used in This Experiment:**

---

### **1. Treemap**

A treemap displays hierarchical data using nested rectangles. The size of each rectangle is proportional to the value it represents.

**Uses:**

* Budget allocation
* Department expenses
* Market share comparison
* Resource distribution

---

### **2. Dendrogram**

A dendrogram is a tree-like diagram used in hierarchical clustering. It groups similar data points together based on distance.

**Uses:**

* Customer segmentation
* Student grouping
* Pattern recognition
* Machine learning clustering

---

### **3. Venn Diagram**

A Venn diagram shows relationships between sets using overlapping circles.

**Uses:**

* Common elements between groups
* Set theory
* Survey comparisons
* Logical relationships

---

### **4. Sankey Diagram**

A Sankey diagram represents flow from one stage to another. The width of arrows indicates quantity or volume.

**Uses:**

* Student progression
* Energy flow
* Website traffic movement
* Process tracking

---

### **5. 3D Scatter Plot**

A 3D scatter plot displays three numerical variables using X, Y, and Z axes.

**Uses:**

* Performance analysis
* Business metrics comparison
* Scientific measurements
* Multivariable data analysis

---

These real-world charts are highly useful in education, business intelligence, machine learning, finance, operations, and analytics.

---

# Algorithms

---

## **1. Import Required Libraries**

### Algorithm:

1. Start Jupyter Notebook or Python environment.
2. Import Pandas for datasets.
3. Import Matplotlib for graphs.
4. Import Plotly for interactive charts.
5. Import NumPy for numerical arrays.
6. Import SciPy for clustering methods.

---

## **2. Treemap**

### Algorithm:

1. Create dataset containing departments and budgets.
2. Store data in DataFrame format.
3. Select department names as categories.
4. Select budget column as size values.
5. Use treemap function to generate rectangles.
6. Display chart with title.

---

## **3. Dendrogram**

### Algorithm:

1. Create numerical data points in array form.
2. Apply hierarchical clustering method using linkage.
3. Measure similarity between data points.
4. Merge nearest clusters step by step.
5. Use dendrogram function to plot cluster tree.
6. Add labels and title.
7. Display graph.

---

## **4. Venn Diagram**

### Algorithm:

1. Define Set A with elements.
2. Define Set B with elements.
3. Compare common and unique values.
4. Use venn diagram function.
5. Show overlapping region for common elements.
6. Add set labels and title.
7. Display graph.

---

## **5. Sankey Diagram**

### Algorithm:

1. Define nodes such as Admission, First Year, Second Year, Placed.
2. Define source nodes where flow starts.
3. Define target nodes where flow ends.
4. Assign flow values between nodes.
5. Use Sankey chart function.
6. Draw directional flow links.
7. Display diagram.

---

## **6. 3D Scatter Plot**

### Algorithm:

1. Create dataset containing Study Hours, Marks, and Attendance.
2. Store data in DataFrame.
3. Assign Study Hours to X-axis.
4. Assign Marks to Y-axis.
5. Assign Attendance to Z-axis.
6. Plot each record as a 3D point.
7. Add title and labels.
8. Display graph.

---

# Conclusion:

Thus, real-world visualization techniques such as **Treemap, Dendrogram, Venn Diagram, Sankey Diagram, and 3D Scatter Plot** were successfully studied and implemented using Python. These advanced charts help in analyzing hierarchical data, clustering patterns, set relationships, process flow, and multidimensional data effectively. They are widely used in business analytics, education systems, finance, and data science applications.
