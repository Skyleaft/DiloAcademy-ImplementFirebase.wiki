Welcome to the DiloAcademy-ImplementFirebase wiki!

### Content version history

| Time       | Ver  | Author | Changes/improvement |
| ---------- | ---- | ------ | ------------------- |
| 05-10-2021 | 0.0  | Milzan | Initial Document    |
| 05-10-2021 | 0.1  | Milzan | Revision            |

# 1	Introduction

Incremental Game adalah sebuah idle-tap game dimana player mendapatkan koin dengan hanya meng-click/tap ataupun hanya dengan meninggalkannya. Player juga dapat menaikkan koin yang didapatkan per klik/tap atapun per detik dengan meng-upgrade resources yang ada. Pada game ini sudah menggunakan sistem online cloud save ke dalam Firebase


## 1.1	Purpose & Objective

Incremental Game ditujukan kepada player casual yang ingin mengisi waktu luang. pada game ini memiliki objective untuk mendapatkan koin sebanyak mungkin agar player dapat mengupgrade resource untuk menambahkan banyak koin yang didapatkan.

## 1.2	Project Scope

Pada game ini akan diimplementasikan fitur=fitur sebagai berikut

- Unlock resources
- Upgrade level
- Auto-collect system
- Currency Format Prefix
- Achievement
- Load from local
- Load from cloud (firebase)

# 2	Technical Overview

## 2.1	Target System Requirements

|       Platform/OS        |  Ram  |
| :----------------------: | :---: |
| Android 4.4 API Level 19 | 512MB |

## 2.2	Tools Used

| Users | Tool           | Use            |
| ----- | -------------- | -------------- |
| Prog  | Java SDK       | Jdk_v1.8.0     |
| Prog  | Unity          | Ver 2018.3.3   |
| Prog  | Android Studio | Android SDK 30 |

## 2.3	Engines & Middleware

Game ini akan dibuat dengan menggunakan Unity2D game engine. 

## 2.4	File Format

| File type   | Extension      | Description        |
| ----------- | -------------- | ------------------ |
| Assets      | .png           | Image used in game |
| Code Script | .cs            | Game Script        |
| Sounds      | .wav/.ogg/.mp3 | Audio used in game |

## 2.5	Technical Code

## 2.5.1	Technical specification

| Type                 | Description    |
| -------------------- | -------------- |
| Platform             | Android Mobile |
| Programming Language | C#             |

# 3	Technical Feature

## 3.1	Unlock Resource

Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.

### 3.1.1	Implementation 1 – Active/Deadactive Game Object

Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.

### 3.1.2	Selected Implementation

Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

## 3.2	Upgrade Resource

Ketika koin yang dimiliki player sudah cukup untuk mengeupgrade, maka player dapat menaikan level resource tersebut

### 3.2.1	Implementation 1 – Resource Manager

ResourceManager akan mengatur jumlah pendapatan gold pada setiap level nya dimana setiap level upgrade cost dan collect gold akan selalu meningkat

### 3.2.2	Selected Implementation

## 3.3	Auto Collect Gold

Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

### 3.3.1	Implementation 1 – Game Manager

Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager

### 3.3.2	Selected Implementation

Selected Implementation 1 yaitu game manager karena belum ada solusi lain

## 3.4. save data cloud/local

Load data dari storage cloud

### 3.4.1. Implementation 1 – FireBase/playerPrefs

jika local:

Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

jika cloud:

Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

### 3.5.2. Selected Implementation


# 4	Technical Design

## 4.1	Class Diagram

![Class Diagram](https://github.com/Skyleaft/DiloAcademy-ImplementFirebase/blob/setup-and-fire-analytics-(step-2)/Class%20diagram.jpg)

## 4.2	Activity Diagram

![Activity Diagram](https://github.com/Skyleaft/DiloAcademy-ImplementFirebase/blob/setup-and-fire-analytics-(step-2)/activity%20tdd%20(1).jpg)

# 5	Administrative Data

## 5.1	Server

using Google Firebase Server

## 5.2	Database

|                |                                                              |
| -------------- | ------------------------------------------------------------ |
| Storage Type   | Firebase Storage                                             |
| Storage Bucket | dilo---increment-game.appspot.com                            |
| project_id     | dilo---increment-game                                        |
| project_number | 936638620639                                                 |
| client_id      | 936638620639-sf1rvumq4pb4hu5jpsckbpksvl5g341s.apps.googleusercontent.com |
| api_key        | AIzaSyDXtPSybMH8TLNST5IAX7sKWirSBkp2sFE                      |

## 5.3	Other

[google-services.json](https://github.com/Skyleaft/DiloAcademy-ImplementFirebase/blob/setup-and-fire-analytics-(step-2)/Assets/google-services.json)

# 6	Reusable Codes

## 6.1	Modul Abreviation Number

### 6.1.1	Description

Modul ini digunakan untuk mengimplementasikan format penomoran angka dalam satuan prefix.

contoh:

1000 = 1k

100000=100k

1000000=1M

### 6.1.2	How to Use

format pemanggilan function:

  `AbbreviateNumber(double number)`

input parameter harus merupakan tipe data double
output nya akan mengeluarkan format String dengan prefix


# 7	Other Notes


 