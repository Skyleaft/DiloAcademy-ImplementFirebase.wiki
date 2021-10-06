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

- Upgrade level
- Auto-collect system
- Unlock resources
- Achievement
- Load from local
- Load from cloud (firebase)

# 2	Technical Overview

## 2.1	Target System Requirements

|       Platform/OS        |  Ram  |
| :----------------------: | :---: |
| Android 4.4 API Level 19 | 512MB |
|                          |       |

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

## 3.1	Fitur A

Penjelasan fitur dan problem yang dihadapi, dan solusinya

### 3.1.1	Solution 1  

### 3.1.2	Solution 2

### 3.1.3	Selected Implementation

Solusi yang dipilih dan alasannya

## 3.2	Fitur B

Penjelasan fitur dan problem yang dihadapi, dan solusinya

### 3.2.1	Solution 1  

### 3.2.2	Solution 2

### 3.2.3	Selected Implementation

Solusi yang dipilih dan alasannya


# 4	Technical Design

## 4.1	Class Diagram


## 4.2	Activity Diagram

# 5	Administrative Data

## 5.1	Server

using Google Firebase Server

## 5.2	Database

| Storage Type   | Firebase Storage                                             |
| -------------- | ------------------------------------------------------------ |
| Storage Bucket | dilo---increment-game.appspot.com                            |
| project_id     | dilo---increment-game                                        |
| project_number | 936638620639                                                 |
| client_id      | 936638620639-sf1rvumq4pb4hu5jpsckbpksvl5g341s.apps.googleusercontent.com |
| api_key        | AIzaSyDXtPSybMH8TLNST5IAX7sKWirSBkp2sFE                      |



## 5.3	Other

​	

[google-services.json]: https://github.com/Skyleaft/DiloAcademy-ImplementFirebase/blob/setup-and-fire-analytics-(step-2)/Assets/google-services.json



# 6	Reusable Codes

Dokumentasikan seluruh reusable code dalam project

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


 