# Short notes on Probability Density Function(PDF)

# Probability Density Function (PDF)

A **Probability Density Function (PDF)** is a mathematical function used to describe the probability distribution of a continuous random variable. It shows how probability is distributed over different values of a variable.

The PDF is represented by \(f(x)\), where the total area under the curve is always equal to 1.

### Properties of PDF

1. The PDF is always non-negative: \(f(x) \geq 0\).
2. The total area under the PDF curve is equal to 1.
3. The probability of a continuous random variable taking an exact value is zero.
4. The probability of a variable lying within an interval is calculated by finding the area under the curve over that interval.

### Mathematical Formula

The probability that a random variable \(X\) lies between \(a\) and \(b\) is:

\[
P(a \leq X \leq b)=\int_a^b f(x)\,dx
\]

### Simple Example of Probability Density Function (PDF)

Suppose a continuous random variable \(X\) represents a student's waiting time at a bus stop, which is uniformly distributed between 0 and 10 minutes.

The PDF is:

\[
f(x)=
\begin{cases}
\frac{1}{10}, & 0 \leq x \leq 10\\
0, & \text{otherwise}
\end{cases}
\]

**Question:** What is the probability that a student waits between 2 and 5 minutes?

**Solution:**

Using the PDF formula:

\[
P(2 \leq X \leq 5)=\int_2^5 \frac{1}{10}\,dx
\]

\[
=\frac{1}{10}(5-2)
\]

\[
=\frac{3}{10}=0.3
\]

**Final Answer:**

\[
P(2 \leq X \leq 5)=0.3=30\%
\]

**Explanation:** There is a 30% probability that a student will wait between 2 and 5 minutes at the bus stop.

### Types of Probability Density Functions

1. **Uniform Distribution:** Every value within a specified interval has an equal probability density.
2. **Normal Distribution:** A bell-shaped distribution in which most values are concentrated around the mean.
3. **Exponential Distribution:** Commonly used to represent the time between events.
4. **Gamma Distribution:** Used to model waiting times and other continuous random variables.

### Applications of PDF

- Used in statistical analysis and data science.
- Helps calculate probabilities for continuous variables.
- Used in machine learning and probability modelling.
- Helps analyze real-world data such as height, weight, and temperature.

**Conclusion:** A Probability Density Function helps us understand how the values of a continuous random variable are distributed and calculate the probability of values falling within a particular range.
