Welcome to the EKSPLORASI-DATA-ANALYSIS wiki!

# EKSPLORASI DATA 
EDA adalah proses analisis data awal yang dilakukan untuk mengidentifikasi pola, menemukan anomali, menguji hipotesis, dan memeriksa asumsi. EDA merupakan langkah penting dalam proses ilmu data. EDA sering menggunakan metode visualisasi data untuk menganalisis dan menyelidiki kumpulan data.

## Teknik EDA
1. Secara graphical/visual --> lebih dominan
digunakan
contohnya : 
        * Histogram
        * Box Plots
        * Scater Plot
2. Teknik kuantitatif --> metode analisis yang
menggunakan angka dan statistik untuk memahami
karakteristik dan hubungan dalam data

# Library Python mendukung EDA
1. Pandas 
   Pandas digunakan untuk memanipulasi data.
2. Numpy 
   Numpy digunakan untuk numerical operations.
3. Matplotlib & Seaborn
   Matplotlib & Seaborn digunakan untuk visualisasi data.

# Contoh EDA
## IMPORT LIBRARY
``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```
## IMPORT DATA
Data diambil di kagle
``` web
https://www.kaggle.com/datasets/ardikasatria/datasettanamanpadisumatera/data
```
``` python
df= pd.read_csv('Data_Tanaman_Padi_Sumatera.csv')
df
```