# Exno:1
Data Cleaning Process

# AIM
To read the given data and perform data cleaning and save the cleaned data to a file.

# Explanation
Data cleaning is the process of preparing data for analysis by removing or modifying data that is incorrect ,incompleted , irrelevant , duplicated or improperly formatted. Data cleaning is not simply about erasing data ,but rather finding a way to maximize datasets accuracy without necessarily deleting the information.

# Algorithm
STEP 1: Read the given Data

STEP 2: Get the information about the data

STEP 3: Remove the null values from the data

STEP 4: Save the Clean data to the file

STEP 5: Remove outliers using IQR

STEP 6: Use zscore of to remove outliers

# Coding and Output
```
import pandas as pd
df=pd.read_csv("SAMPLEIDS.csv")
print(df)
```
<img width="777" height="482" alt="Screenshot 2026-07-24 184900" src="https://github.com/user-attachments/assets/5de45a9e-0a55-48a0-b28b-bc28a90a5ff9" />

```
df.head(7)
```
<img width="877" height="265" alt="Screenshot 2026-07-24 185011" src="https://github.com/user-attachments/assets/eac9fc5e-6577-4615-aa31-9d4ab775a4eb" />

```
df.tail()
```
<img width="882" height="202" alt="image" src="https://github.com/user-attachments/assets/c868731d-95cd-4912-a889-f49a5d79181f" />

```
df.info()
```
<img width="386" height="410" alt="image" src="https://github.com/user-attachments/assets/fe9dec7f-1d62-4b69-9d57-86f3898cc0af" />

```
df.describe()
```

<img width="800" height="305" alt="image" src="https://github.com/user-attachments/assets/f50bdb78-ba92-47cc-aa09-f5c3b7608138" />

```
df.isnull().sum()
```
<img width="186" height="286" alt="image" src="https://github.com/user-attachments/assets/5e39093f-ce9e-4a6c-aacd-66ea0fa21951" />

```
df.isnull().any()
```
<img width="237" height="282" alt="image" src="https://github.com/user-attachments/assets/713f6119-4d84-4980-a387-44634d9b670e" />

```
df.dropna()
```
<img width="896" height="453" alt="image" src="https://github.com/user-attachments/assets/8b8b068f-0ceb-48a1-b20f-17ab1a1cf557" />

```
df.fillna(8)
```
<img width="886" height="707" alt="image" src="https://github.com/user-attachments/assets/dc545e7e-cd5a-4255-9064-35c6a8b9d747" />

```
df.fillna(method='ffill')
```
<img width="890" height="707" alt="image" src="https://github.com/user-attachments/assets/09333d4a-b9f6-407a-abf7-0327adcbb4a6" />

```
df.fillna({'GENDER':'FEMALE','NAME':'SAKTHI'})
```
<img width="887" height="712" alt="image" src="https://github.com/user-attachments/assets/00e0d2eb-45d0-46da-8d69-cc14a6149000" />

```
ir=pd.read_csv("iris.csv")
print(ir)
```
<img width="666" height="302" alt="image" src="https://github.com/user-attachments/assets/1371f8c7-ee31-4772-9a95-f7adf9827b4b" />

```
import seaborn as sns
sns.boxplot(x='sepal_width',data=ir)
```
<img width="667" height="570" alt="image" src="https://github.com/user-attachments/assets/e7063363-434e-4641-8780-9d8c6cf241bf" />

```
Q1=ir.sepal_width.quantile(0.25)
Q3=ir.sepal_width.quantile(0.75)
(IQR)=Q3-Q1
print(IQR)
```
<img width="471" height="27" alt="image" src="https://github.com/user-attachments/assets/6c0a249f-7fbd-4b20-8c6b-bf18aa02078b" />

```
ran=ir[((ir.sepal_width<(Q1-1.5*IQR))|(ir.sepal_width>(Q3+1.5*IQR)))]
ran['sepal_width']
```
<img width="332" height="110" alt="image" src="https://github.com/user-attachments/assets/fc65c814-5cd2-4bea-bbb9-7dfd6425e263" />

```
ran=ir[~((ir.sepal_width<(Q1-1.5*IQR))|(ir.sepal_width>(Q3+1.5*IQR)))]
ran['sepal_width']
```

<img width="456" height="260" alt="image" src="https://github.com/user-attachments/assets/81d3a451-c1b1-4732-9de3-3d8ee1064b4a" />

```
import numpy as np
import scipy.stats as stats
z=np.abs(stats.zscore(ir['sepal_width']))
print(z)
```

<img width="462" height="262" alt="image" src="https://github.com/user-attachments/assets/25bf0681-b571-4f09-8185-27208b5bad84" />

```
ir1=ir[z<3]
ir1
```

<img width="525" height="428" alt="image" src="https://github.com/user-attachments/assets/e8b44e09-cf64-45de-96cd-bcdaa5977ddf" />

# Result
Thus,the the given data is cleaned and saved successfully.




