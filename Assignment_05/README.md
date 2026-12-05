# Probability Distributions

## 1. Binomial Distribution

**Definition:**

Binomial Distribution is a discrete probability distribution that represents the number of successes in a fixed number of independent trials, where each trial has only two possible outcomes: success or failure.

**Conditions of Binomial Distribution:**
1. The number of trials is fixed.
2. Each trial has two possible outcomes (success or failure).
3. All trials are independent.
4. The probability of success remains constant in every trial.

**Formula:**

\[
P(X=x)=\binom{n}{x}p^x(1-p)^{n-x}
\]

Where:
- `n` = Total number of trials
- `x` = Number of successes
- `p` = Probability of success
- `1-p` = Probability of failure

**Mean and Variance:**
- Mean = `np`
- Variance = `np(1-p)`

**Example:**

Tossing a coin 5 times and calculating the probability of getting exactly 3 heads is an example of Binomial Distribution.

**Applications:**
- Quality control in industries.
- Medical research.
- Survey analysis.
- Probability of passing or failing an examination.

---

## 2. Normal Distribution

**Definition:**

Normal Distribution is a continuous probability distribution in which data is distributed symmetrically around the mean, forming a bell-shaped curve. Most values are concentrated near the mean.

**Characteristics of Normal Distribution:**
1. It has a bell-shaped curve.
2. It is symmetrical around the mean.
3. Mean, median, and mode are equal.
4. The total area under the curve is equal to 1.
5. The curve never touches the horizontal axis.

**Formula:**

\[
f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}
\]

Where:
- `μ` = Mean
- `σ` = Standard deviation
- `x` = Observed value

**Empirical Rule:**
- 68% of data lies within 1 standard deviation.
- 95% of data lies within 2 standard deviations.
- 99.7% of data lies within 3 standard deviations.

**Example:**

The distribution of students' heights, examination marks, and human body measurements can approximately follow a Normal Distribution.

**Applications:**
- Statistical data analysis.
- Examination result analysis.
- Scientific research.
- Quality control.

---

## 3. Exponential Distribution

**Definition:**

Exponential Distribution is a continuous probability distribution used to calculate the waiting time between events that occur independently at a constant average rate.

**Characteristics of Exponential Distribution:**
1. It is a continuous probability distribution.
2. It is commonly used to model waiting time.
3. It is defined for non-negative values.
4. It has a constant event rate (λ).
5. It has the memoryless property.

**Formula:**

\[
f(x)=\lambda e^{-\lambda x}, \quad x\geq 0
\]

Where:
- `λ` = Rate of occurrence of events.
- `x` = Waiting time.
- `e` = Euler's number (approximately 2.718).

**Mean and Variance:**
- Mean = `1/λ`
- Variance = `1/λ²`

**Example:**

The time between two consecutive customer arrivals at a bank or the time between phone calls can be modeled using Exponential Distribution when the assumptions of a constant-rate Poisson process hold.

**Applications:**
- Queue management systems.
- Reliability analysis.
- Customer arrival time prediction.
- Telecommunication systems.
- Waiting-time analysis.

---

## Conclusion

Binomial, Normal, and Exponential Distributions are important probability distributions used in statistics and data science. Binomial Distribution deals with the number of successes in fixed trials, Normal Distribution represents continuous data around a mean, and Exponential Distribution measures the waiting time between events.
