# Welcome to the hamming-digital-filters wiki!

## Examples

### Module gradient. Differentiation Filters.

#### gradient.gradient_nr

Reference: Chapter 6.4 A Differentiation Filter. Nonrecursive.

```python
# All rights reserved (c) 2022, Vladimir Botka <vbotka@gmail.com>
# Simplified BSD License, https://opensource.org/licenses/BSD-2-Clause

from hamming_digital_filters import gradient as hdfg

import numpy as np
import matplotlib.pyplot as plt
import math
import random
import io


def print_to_string(x):
    output = io.StringIO()
    print("%.3f" % x, file=output, end='')
    contents = output.getvalue()
    output.close()
    return contents


def distance(x, y):
    s = sum([(xi - yi) ** 2 for xi, yi in zip(x, y)])
    return round(s / len(x) * 1000, 3)


noise = 1 / 100

dx = 0.01
x = np.array([i * dx for i in range(2 * 314)])
y = np.array([math.sin(xi) for xi in x])
z = np.array([math.cos(xi) for xi in x])

dydx_5 = hdfg.gradient_nr(y, dx, 0.1, 5)
dydx_7 = hdfg.gradient_nr(y, dx, 0.1, 7)
dydx_9 = hdfg.gradient_nr(y, dx, 0.1, 9)

r = np.array([yi + (random.random() - 0.5) * noise for yi in y])
dist_r = distance(y, r)

drdx_7 = hdfg.gradient_nr(r, dx, 0.1, 7)
dist_d = distance(z[7:-7], drdx_7[7:-7])

drdx_n = np.gradient(r, dx)
```

##### Compare results for various lengths of the filter. Differentiate smooth sin(x).

```python
plt.title("gradient_nr fc=0.1, N=5,7,9")
plt.xlabel("x")
plt.ylabel("sin(x), cos(x),  d(sin(x))/dx")
plt.plot(x, y, x[5:-5], dydx_5[5:-5], x[7:-7], dydx_7[7:-7], x[9:-9], dydx_9[9:-9])
plt.show()
```
![Figure. 1.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_1.png)

##### Result for N=7. Differentiate smooth sin(x).

```python
plt.title("gradient_nr fc=0.1, N=7")
plt.xlabel("x")
plt.ylabel("sin(x), cos(x),  d(sin(x))/dx")
plt.plot(x, y, x, z, x[7:-7], dydx_7[7:-7])
plt.show()
```
![Figure 2.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_2.png)

##### Result for N=7. Differentiate sin(x) with random noise.

```python
plt.title("gradient_nr fc=0.1, N=7, dist f="
          + print_to_string(dist_r) + ", dist df="
          + print_to_string(dist_d))
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, r, x, z, x[7:-7], drdx_7[7:-7])
plt.show()
```
![Figure 3.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_3.png)


##### Result of numpy.gradient. Differentiate sin(x) with random noise.

```python
plt.title("NumPy gradient filter")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, r, x, z, x, drdx_n)
plt.show()
```
![Figure 4.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_4.png)


### Module lowpass. Low-Pass Filters.

#### lowpass.lowpass_nr

Reference: Chapter 6.2 A Low-Pass Filter Design. Nonrecursive.

```python
# All rights reserved (c) 2022, Vladimir Botka <vbotka@gmail.com>
# Simplified BSD License, https://opensource.org/licenses/BSD-2-Clause

from hamming_digital_filters import gradient as hdfg
from hamming_digital_filters import lowpass as hdfl

import numpy as np
import matplotlib.pyplot as plt
import math
import random
import io


def print_to_string(x):
    output = io.StringIO()
    print("%.3f" % x, file=output, end='')
    contents = output.getvalue()
    output.close()
    return contents


def distance(x, y):
    s = sum([(xi - yi) ** 2 for xi, yi in zip(x, y)])
    return round(s / len(x) * 1000, 3)


fc = 0.1
nfp = 7
nnfp = (2 * nfp)
noise = 1 / 100

dx = 0.01
x = np.array([i * dx for i in range(2 * 314)])
y = np.array([math.sin(xi) for xi in x])
z = np.array([math.cos(xi) for xi in x])

r = np.array([yi + (random.random() - 0.5) * noise for yi in y])
dist_r = distance(y, r)

drdx = hdfg.gradient_nr(r, dx, fc, nfp)
dist_d = distance(z[nfp:-nfp], drdx[nfp:-nfp])

s1 = hdfl.lowpass_nr(r, fc, nfp)
dist_s1 = distance(y, s1)

ds1dx = hdfg.gradient_nr(s1, dx, fc, nfp)
dist_d1 = distance(z[nnfp:-nnfp], ds1dx[nnfp:-nnfp])

s2 = hdfl.lowpass_nr(s1, fc, nfp)
dist_s2 = distance(y, s2)
ds2dx = hdfg.gradient_nr(s2, dx, fc, nfp)
dist_d2 = distance(z[nnfp:-nnfp], ds2dx[nnfp:-nnfp])
```

##### Differentiate sin(x) with random noise.

```python
plt.title("gradient_nr fc=0.1, N=7, dist f="
          + print_to_string(dist_r) + ", dist df="
          + print_to_string(dist_d))
plt.xlabel("x")
plt.ylabel("sin(x)+random()/100, cos(x), d(sin(x))/dx")
plt.plot(x, r, x, z, x[nfp:-nfp], drdx[nfp:-nfp])
plt.show()
```
![Figure 5.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_5.png)


##### Hamming Low-Pass filter fc=0.1 N=7. Reduce noise.

```python
plt.title("lowpass_nr fc=0.1, N=7, dist f="
          + print_to_string(dist_s1))
plt.xlabel("x")
plt.ylabel("sin(x)+random()/100")
plt.plot(x, r, x[nfp:-nfp], s1[nfp:-nfp])
plt.show()
```
![Figure 6.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_6.png)


##### Differentiate sin(x) with random noise. Noise is reduced by the lowpass_nr filter.

```python
plt.title("gradient_nr fc=0.1, N=7, dist f="
          + print_to_string(dist_s1) + ", dist df="
          + print_to_string(dist_d1))
plt.xlabel("x")
plt.ylabel("sin(x)+random()/100, cos(x), d(sin(x))/dx")
plt.plot(x[nfp:-nfp], s1[nfp:-nfp], x, z, x[nnfp:-nnfp], ds1dx[nnfp:-nnfp])
plt.show()
```
![Figure 7.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_7.png)


##### Differentiate sin(x) with random noise. Noise is reduced twice by the lowpass_nr filter.

```python
plt.title("gradient_nr fc=0.1, N=7, dist f="
          + print_to_string(dist_s2) + ", dist df="
          + print_to_string(dist_d2))
plt.xlabel("x")
plt.ylabel("sin(x)+random()/100, cos(x), d(sin(x))/dx")
plt.plot(x[nfp:-nfp], s2[nfp:-nfp], x, z, x[nnfp:-nnfp], ds2dx[nnfp:-nnfp])
plt.show()
```
![Figure 8.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_8.png)

