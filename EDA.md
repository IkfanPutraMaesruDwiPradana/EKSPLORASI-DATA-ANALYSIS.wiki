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
### sumber data
``` web
https://www.kaggle.com/datasets/ardikasatria/datasettanamanpadisumatera/data
```
### Deskripsi Data
Pengambilan data diperoleh melalui website BPS pada kategori tanaman pangan utama dari 8 provinsi di pulau Sumatera yaitu Nanggroe Aceh Darussalam (NAD), Sumatera Utara, Riau, Jambi, Sumatera Selatan, Bengkulu dan Lampung. Data yang digunakan adalah data dari tahun 1993 hingga tahun 2020 untuk dataset padi. Data memuat hasil produksi tahunan dan luas panen atau luas lahan. Kemudian data perubahan cuaca diperoleh melalui website BMKG untuk data harian curah hujan, kelembapan, dan temperatur rata-rata atau suhu rata-rata dari tahun 1993 hingga tahun 2020.

``` python
df= pd.read_csv('Data_Tanaman_Padi_Sumatera.csv')
df
```
## Informasi Data
``` python
df.info()
```
``` output
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 224 entries, 0 to 223
Data columns (total 7 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   Provinsi        219 non-null    object 
 1   Tahun           220 non-null    float64
 2   Produksi        218 non-null    float64
 3   Luas Panen      221 non-null    float64
 4   Curah hujan     220 non-null    float64
 5   Kelembapan      219 non-null    float64
 6   Suhu rata-rata  220 non-null    float64
dtypes: float64(6), object(1)
memory usage: 12.4+ KB
```
## Filter Data
cek 5 column paling atas
``` python
df.head()
```
## Cek nama column
``` python
df.columns = df.columns.str.strip()
df.columns
```
output : 
```
Index(['Provinsi', 'Tahun', 'Produksi', 'Luas Panen', 'Curah hujan',
       'Kelembapan', 'Suhu rata-rata'],
      dtype='object')
```
## Cek Missing Value
```python
df.isna().sum()
```
## Hapus Missing Value
```python
df=df.dropna()
df
```

## Rubah tipe data tahun float ke int
```python
df['Tahun'] = df['Tahun'].astype(int)
df
```

## Cek nilai duplikat
``` python
df.duplicated().sum()
```
output : 

``` output
0
```
## Cek nilai unik Provinsi dan Tahun
```python
# Memeriksa nilai unik di kolom 'Provinsi'
unique_Provinsi = df['Provinsi'].unique()
print("Nilai unik di kolom 'Provinsi':", unique_Provinsi)

## Memeriksa nilai unik di kolom 'Tahun'
unique_Tahun = df['Tahun'].unique()
print("Nilai unik di kolom 'Tahun':", unique_Tahun)
```
output : 
``` output
Nilai unik di kolom 'Provinsi': ['Aceh' 'Sumatera Utara' 'Sumatera Barat' 'Riau' 'Jambi'
 'Sumatera Selatan' 'Bengkulu' 'Lampung']
Nilai unik di kolom 'Tahun': [1993 1994 1996 1997 1998 1999 2000 2001 2004 2005 2006 2007 2008 2009
 2010 2011 2012 2013 2014 2015 2016 2017 2018 2019 2020 1995 2002 2003]
```

## Visualisasi nilai unik
``` python
# Menghitung jumlah nilai unik di kolom 'Provinsi' dan 'Tahun'
provinsi_counts = df['Provinsi'].value_counts()
tahun_counts = df['Tahun'].value_counts()

# Membuat visualisasi bar chart untuk jumlah nilai unik di kolom 'Provinsi'
plt.figure(figsize=(10, 6))
sns.barplot(x=provinsi_counts.index, y=provinsi_counts.values)
plt.xticks(rotation=90)
plt.title('Jumlah Unik Provinsi')
plt.xlabel('Provinsi')
plt.ylabel('Jumlah')
plt.show()


# Membuat visualisasi bar chart untuk jumlah nilai unik di kolom 'Tahun'
plt.figure(figsize=(17, 8))
sns.barplot(x=tahun_counts.index, y=tahun_counts.values)
plt.title('Jumlah Unik Tahun')
plt.xlabel('Tahun')
plt.ylabel('Jumlah')
plt.show()
```
## Membuat Box Plots
```python
# Set ukuran figure agar lebih mudah dibaca
plt.figure(figsize=(12, 8))

# Membuat boxplot untuk setiap kolom numerik berdasarkan kategori Provinsi
sns.boxplot(x='Provinsi', y='Produksi', data=df)
plt.xticks(rotation=90)
plt.title('Boxplot Produksi Berdasarkan Provinsi')
plt.show()

plt.figure(figsize=(12, 8))
sns.boxplot(x='Provinsi', y='Luas Panen', data=df)
plt.xticks(rotation=90)
plt.title('Boxplot Luas Panen Berdasarkan Provinsi')
plt.show()

plt.figure(figsize=(12, 8))
sns.boxplot(x='Provinsi', y='Curah hujan', data=df)
plt.xticks(rotation=90)
plt.title('Boxplot Curah Hujan Berdasarkan Provinsi')
plt.show()

plt.figure(figsize=(12, 8))
sns.boxplot(x='Provinsi', y='Kelembapan', data=df)
plt.xticks(rotation=90)
plt.title('Boxplot Kelembapan Berdasarkan Provinsi')
plt.show()

plt.figure(figsize=(12, 8))
sns.boxplot(x='Provinsi', y='Suhu rata-rata', data=df)
plt.xticks(rotation=90)
plt.title('Boxplot Suhu Rata-Rata Berdasarkan Provinsi')
plt.show()
```

## Korelasi setiap column
```python
# Membuat DataFrame dengan hanya kolom numerik yang relevan
kolom_numerik = ['Produksi', 'Luas Panen', 'Curah hujan', 'Kelembapan', 'Suhu rata-rata']
df_numerik = df[kolom_numerik]

# Menghitung matriks korelasi
corr_matrix = df_numerik.corr()

# Visualisasi korelasi menggunakan heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm', vmin=-1, vmax=1, linewidths=0.5)
plt.title('Correlation Matrix')
plt.show()
```
