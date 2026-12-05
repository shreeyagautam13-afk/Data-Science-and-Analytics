# Point-Biserial Correlation
## 1. Definition
Point-Biserial Correlation is a statistical method used to measure the relationship between one continuous variable and one binary (two-category) variable.

A continuous variable is a numerical value that can have different measurements, such as marks, height, weight, or income. A binary variable has only two possible categories, such as Male/Female, Pass/Fail, or Yes/No.

It helps us understand whether the two categories of a binary variable are associated with higher or lower values of a continuous variable.

### Example: We can use Point-Biserial Correlation to find out whether students who attend classes regularly score higher marks than students who do not attend classes regularly.
## 2. Characteristics of Point-Biserial Correlation
The main characteristics are:
1. Two Types of Variables: It is used when one variable is continuous and the other variable is binary.
2. Correlation Measurement: It measures the strength and direction of the relationship between two variables.
3. Value Range: Its value ranges from -1 to +1.
4. Positive Correlation: A positive value indicates that one category is associated with higher average values of the continuous variable.
5. Negative Correlation: A negative value indicates that one category is associated with lower average values of the continuous variable.
6. No Correlation: A value close to zero indicates little or no linear relationship.
7. Special Case of Pearson Correlation: It is mathematically equivalent to Pearson's correlation when the binary variable is coded as 0 and 1.
3. Formula of Point-Biserial Correlation
## The formula is:
\[
r_{pb}=\frac{M_1-M_0}{S_y}
\sqrt{pq}
\]

Where:
- \(r_{pb}\) = Point-Biserial Correlation coefficient
- \(M_1\) = Mean of the continuous variable for group 1
- \(M_0\) = Mean of the continuous variable for group 0
- \(S_y\) = Standard deviation of the continuous variable
- \(p\) = Proportion of observations in group 1
- \(q\) = Proportion of observations in group 0
Here,
\[
p+q=1
\]

### 4. How to Calculate Point-Biserial Correlation
We can calculate Point-Biserial Correlation by following these steps:
1. Identify the continuous variable and binary variable.
2. Divide the observations into two groups based on the binary variable.
3. Calculate the mean of the continuous variable for both groups.
4. Calculate the overall standard deviation of the continuous variable.
5. Calculate the proportion of observations in both groups.
6. Substitute all the values into the formula.
7. Interpret the final correlation coefficient.
5. Numerical Problems with Solutions
## Problem 1: Calculate Point-Biserial Correlation
### Suppose a teacher wants to find out whether students who attend regular classes perform better in an examination.

The following data is collected from 10 students:
Student	Regular Attendance (X)	Marks (Y)
1	1	80
2	1	75
3	1	85
4	1	70
5	1	90
6	0	60
7	0	55
8	0	65
9	0	50
10	0	70

Here:
- 1 = Regular attendance
- 0 = Irregular attendance
- Y = Examination marks
## Step 1: Calculate the mean of both groups.

Mean of Group 1:
\[
M_1=\frac{80+75+85+70+90}{5}
\]

\[
M_1=\frac{400}{5}=80
\]

Mean of Group 0:
\[
M_0=\frac{60+55+65+50+70}{5}
\]

\[
M_0=\frac{300}{5}=60
\]

## Step 2: Calculate the overall mean.
\[
\bar{Y}=\frac{400+300}{10}
\]

\[
\bar{Y}=70
\]

## Step 3: Calculate the standard deviation.

### Using the population standard deviation:
\[
S_y=\sqrt{\frac{\sum(Y-\bar{Y})^2}{N}}
\]

\[
S_y=\sqrt{\frac{1500}{10}}
\]

\[
S_y=\sqrt{150}=12.247
\]

### Step 4: Calculate p and q.
\[
p=\frac{5}{10}=0.5
\]

\[
q=\frac{5}{10}=0.5
\]

### Step 5: Apply the Point-Biserial Correlation formula.
\[
r_{pb}=\frac{M_1-M_0}{S_y}\sqrt{pq}
\]

\[
r_{pb}=\frac{80-60}{12.247}\sqrt{0.5\times0.5}
\]

\[
r_{pb}=\frac{20}{12.247}\times0.5
\]

\[
r_{pb}=0.816
\]

### Final Answer:
\[
\boxed{r_{pb}=+0.816}
\]

### Interpretation: The result shows a strong positive correlation between regular class attendance and examination marks. In this example, students with regular attendance have higher average marks than students with irregular attendance.
