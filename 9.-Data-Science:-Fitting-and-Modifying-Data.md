# Introduction

## Polyfit From Random Data

Simple example of how to use perform a polynomial fit on data. See the code below:

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(12)

x = np.linspace(0, 1, 20)
y = np.cos(x) + 0.3*np.random.rand(20)
p = np.poly1d(np.polyfit(x, y, 3))

t = np.linspace(0, 1, 200)
plt.plot(x, y, 'o', t, p(t), '-')
plt.show()
```

## Normalised Data

```python
import numpy as np
import matplotlib.pyplot as plt

min_max_of_day = 1440
time_of_day_min = list(range(min_max_of_day))


# y = np.cos(x) + 0.3*np.random.rand(20) 
y = [0.09954751131,0.0407239819,0.03167420814,0.02714932127,0.04524886878,0.1131221719,0.3122171946,0.4705882353,
0.6968325792,0.7013574661,0.7285067873,0.7692307692,0.8597285068,0.8325791855,0.814479638,0.8054298643,0.8280542986,
0.8461538462,0.8733031674,0.7918552036,0.6787330317,0.5429864253,0.3438914027,0.1764705882]
print(max(y))
peak_prob = 0.6
norm_factor = peak_prob/max(y)
print(norm_factor)
y = [i * norm_factor for i in y]

x = np.linspace(0, len(y),24)
# print(len(x))
# print(len(y))

p = np.poly1d(np.polyfit(x, y, 4))
print(p)

t = np.linspace(0, 24, 1440)
print(t)
y_new = []

for val in t:
	y_new.append(p(val))
	# print(y_new[-1])

# plt.plot(x, y, 'o', t, p(t), '.')

plt.plot(x, y, '-',label="Actual Trends Weekday")
plt.plot(t, y_new, '.',label="Fit on actual data")
plt.xlabel('Time (Hours)')
plt.ylabel('Probability (%)')
plt.title('Actual Trend vs Fit')
plt.legend(loc="upper right")
plt.grid()
plt.show()
```

## Polyfit from coefficients

```python
# https://medium.com/@aadhil.imam/plotting-polynomial-function-in-python-361230a1e400
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 24, 1440)
fx = []
fx_inv = []

p = [0.0000233, -0.00148, 0.0245, -0.056, 0.0574]

for i in range(len(t)):
	fx.append((p[0]*t[i]**4 + p[1]*t[i]**3 + p[2]*t[i]**2 + p[3]*t[i] + p[4])*0.68)
	fx_inv.append(1 - fx[-1])

plt.plot(t,fx, '-')
plt.plot(t,fx_inv, '-')
plt.show()
```