# Ex.No: 02 LINEAR AND POLYNOMIAL TREND ESTIMATION
### AIM:
To Implement Linear and Polynomial Trend Estiamtion Using Python.

### ALGORITHM:
Import necessary libraries (NumPy, Matplotlib)

Load the dataset

Calculate the linear trend values using least square method

Calculate the polynomial trend values using least square method

End the program
### PROGRAM:
A - LINEAR TREND ESTIMATION
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

data = pd.read_csv('gld_price_data.csv')

data['Date'] = pd.to_datetime(data['Date'])

data = data.sort_values('Date')
data.reset_index(drop=True, inplace=True)

data['t'] = np.arange(len(data))

y = data['GLD']

coeffs = np.polyfit(data['t'], y, 1)
linear_trend = np.polyval(coeffs, data['t'])

plt.figure(figsize=(10,5))
plt.plot(data['Date'], y, label='Actual Data')
plt.plot(data['Date'], linear_trend, color='red', label='Linear Trend')
plt.title('Linear Trend Estimation (Gold Prices)')
plt.xlabel('Date')
plt.ylabel('Price')
plt.legend()
plt.show()
```
B- POLYNOMIAL TREND ESTIMATION
```
# Polynomial Degree
degree = 2

poly_coeffs = np.polyfit(data['t'], y, degree)
poly_trend = np.polyval(poly_coeffs, data['t'])

plt.figure(figsize=(10,5))
plt.plot(data['Date'], y, label='Actual Data')
plt.plot(data['Date'], poly_trend, color='green', label='Polynomial Trend (degree=2)')
plt.title('Polynomial Trend Estimation (Gold Prices)')
plt.xlabel('Date')
plt.ylabel('Price')
plt.legend()
plt.show()
```
### OUTPUT
A - LINEAR TREND ESTIMATION
<img width="626" height="296" alt="image" src="https://github.com/user-attachments/assets/32091967-6551-4b2c-b954-cb6c7c81da2a" />

B- POLYNOMIAL TREND ESTIMATION
<img width="588" height="293" alt="image" src="https://github.com/user-attachments/assets/bcfe0349-784d-45af-9182-972c51422c75" />

### RESULT:
Thus the python program for linear and Polynomial Trend Estiamtion has been executed successfully.
