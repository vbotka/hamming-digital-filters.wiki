# Welcome to the hamming-digital-filters wiki!

## Examples

### gradient.gradient_nr

Reference: Chapter 6.4 Differentiation filter nonrecursive

```python
 All rights reserved (c) 2022, Vladimir Botka <vbotka@gmail.com>
# Simplified BSD License, https://opensource.org/licenses/BSD-2-Clause

from hamming_digital_filters import gradient as hdfg

import numpy as np
import matplotlib.pyplot as plt
import math
import random

dx = 0.01
x = np.array([i * dx for i in range(2 * 314)])
y = np.array([math.sin(xi) for xi in x])
z = np.array([math.cos(xi) for xi in x])

dydx_5 = hdfg.gradient_nr(y, dx, 0.1, 5)
dydx_7 = hdfg.gradient_nr(y, dx, 0.1, 7)
dydx_9 = hdfg.gradient_nr(y, dx, 0.1, 9)

r = np.array([yi + (random.random() - 0.5) / 50 for yi in y])
drdx_7 = hdfg.gradient_nr(r, dx, 0.1, 7)
drdx_n = np.gradient(r, dx)
```

#### Compare results for various lengths of the filter. Differentiate smooth sin(x).

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=5,7,9")
plt.xlabel("x")
plt.ylabel("sin(x), cos(x),  d(sin(x))/dx")
plt.plot(x, y, x[5:-5], dydx_5[5:-5], x[7:-7], dydx_7[7:-7], x[9:-9], dydx_9[9:-9])
plt.show()
```
![Figure. 1.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_1.png)

#### Result for N=7. Differentiate smooth sin(x).

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x), cos(x),  d(sin(x))/dx")
plt.plot(x, y, x, z, x[7:-7], dydx_7[7:-7])
plt.show()
```

![Figure 2.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_2.png)

#### Result for N=7. Differentiate sin(x) with random noise.

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, r, x, z, x[7:-7], drdx_7[7:-7])
plt.show()
```

![Figure 3.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_3.png)


#### Result of numpy.gradient. Differentiate sin(x) with random noise.

```python
plt.title("NumPy gradient filter")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, r, x, z, x, drdx_n)
plt.show()
```

![Figure 4.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_4.png)


### lowpass.lowpass_nr

Reference: Chapter 6.2 A Low-Pass Filter Design

```python
# All rights reserved (c) 2022, Vladimir Botka <vbotka@gmail.com>
# Simplified BSD License, https://opensource.org/licenses/BSD-2-Clause

from hamming_digital_filters import gradient as hdfg
from hamming_digital_filters import lowpass as hdfl

import numpy as np
import matplotlib.pyplot as plt
import math
import random

dx = 0.01
x = np.array([i * dx for i in range(2 * 314)])
y = np.array([math.sin(xi) for xi in x])
z = np.array([math.cos(xi) for xi in x])

r = np.array([yi + (random.random() - 0.5) / 100 for yi in y])
drdx_7 = hdfg.gradient_nr(r, dx, 0.1, 7)

s1 = hdfl.lowpass_nr(r, 0.1, 7)
ds1dx_7 = hdfg.gradient_nr(s1, dx, 0.1, 7)
s2 = hdfl.lowpass_nr(s1, 0.1, 7)
ds2dx_7 = hdfg.gradient_nr(s2, dx, 0.1, 7)
```

#### Differentiate sin(x) with random noise.

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, r, x, z, x[7:-7], drdx_7[7:-7])
plt.show()
```
![Figure 5.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_5.png)


#### Hamming Low-Pass filter fc=0.1 N=7. Reduce noise.

```python
plt.title("Hamming Low-Pass filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50")
plt.plot(x, r, x, s1)
plt.show()
```
![Figure 6.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_6.png)


#### Differentiate sin(x) with random noise. Noise reduces by Low-Pass filter.

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, s1, x, z, x[7:-7], ds1dx_7[7:-7])
plt.show()
```
![Figure 7.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_7.png)


#### Differentiate sin(x) with random noise.  Noise reduces twice by Low-Pass filter.

```python
plt.title("Hamming nonrecursive differentiation filter fc=0.1 N=7")
plt.xlabel("x")
plt.ylabel("sin(x)+random()/50, cos(x),  d(sin(x))/dx")
plt.plot(x, s2, x, z, x[7:-7], ds2dx_7[7:-7])
plt.show()
```
![Figure 8.](https://github.com/vbotka/hamming-digital-filters/blob/master/doc/figures/Figure_8.png)

