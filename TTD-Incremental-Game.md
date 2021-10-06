# **Technical Design Document**
## **[Coin Clicker]**


# **Content version history**

|**Time**|**Ver**|**Author**|**Changes/improvement**|
| :- | :- | :- | :- |
|**10-09-2021**|0.0|Bagas|Initial Document|
|**12-09-2021**|1.0|Bagas|Pembuatan Incremental game|
|**03-10-2021**|2.0|Bagas|Penerapan Firebase|


# **Table of Content**
[Template Version history](#_Technical_Design_Document) [1](about:blank)									

[Content version history](#_Content_version_history) [2](about:blank)										

[Table of Content](#_Table_of_Content) [3](about:blank)										

[1. Introduction](#_Introduction) [4](about:blank)											

[1.1 Purpose & Objective](#_Purpose_&_Objective) [5](about:blank)

[1.2 Project Scope](#_Project_Scope) [5](about:blank)

[2. Technical Overview](#_Technical_Overview) [5](about:blank)

[2.1 Target System Requirements](#_Target_System_Requirements) [5](about:blank)

[2.2 Tools Used](#_Tools_Used) [5](about:blank)

[2.3 Engines & Middleware](#_Engines_&_Middleware) [5](about:blank)

[2.4 File Format](#_File_Format) [5](about:blank)

[2.5 Technical Code](#_Technical_Code) [5](about:blank)

[2.5.1 Technical Spesification](#_Technical_specification) [5](about:blank)

[3. Technical Feature](#_Technical_Feature) [5](about:blank)

[3.1 Animasi Coin](#_Rotasi_Perputaran_Coin) [5](about:blank)										

[3.2 Upgrade & Unlock Resource](#_Upgrade_dan_Unlock_Resource) [6](about:blank)

[4. Technical Design](#_Technical_Design) [6](about:blank)										

[4.1 Class Diagram](#_Class_Diagram) [6](about:blank)

[4.2 Activity Diagram](#_Activity_Diagram) [7](about:blank)										

[5. Administrative Data](#_Administrative_Data) [8](about:blank)

[5.1 Server](#_Server) [8](about:blank)

[5.2	 Database](#_Database) [8](about:blank)

[5.3 Other](#_Other) [8](about:blank)

[6. Reusable Codes](#_Reusable_Codes) [8](about:blank)

[6.1 Module A](#_Modul_A) [8](about:blank)

[6.1.1 Description](#_Description) [8](about:blank)

[6.1.2 How to use](#_How_to_Use) [8](about:blank)								

[7. Other Notes](#_Other_Notes) [9](about:blank)


# **Introduction**
Coin Clicker merupakan casual idle game di mana *player* diharuskan mengumpulkan gold dengan click atau tap layar dan meng-*upgrade* untuk mempercepat pengumpulan gold. Game ini akan menerapkan sistem incremental dan idle auto collect untuk pengumpulan gold per detik.

   ### **Purpose & Objective**
Coin Clicker ditargetkan untuk pemain casual, terutama penggemar game idle clicker agar dapat dimainkan di waktu senggang para pemain.
Target utama dalam game ini adalah mengumpulkan gold sebanyak mungkin. Pemain dapat melakukan tap atau click layar untuk mengumpulkan gold dan melakukan *upgrade* untuk mempercepat pendapatan per detiknya.

   ### **Project Scope**
Pada game ini akan diimplementasikan fitur – fitur berikut:
- Menerapkan Auto Collect sistem
- Menerapkan sistem click atau tap dan menampilkan goldnya
- Menggambarkan coin berputar dan bergerak saat di tap
- Menerapkan sistem Unlock dan Upgrade Resource
- Memunculkan Achievement


# **Technical Overview**
   ### **Target System Requirements**
**Platform/OS**: Android 4.1 API level 16
**RAM**: 512MB

   ### **Tools Used**
|**Users**|**Tool**|**Use**|
| :-: | :-: | :-: |
|**Prog**|Android SDK dan NDK|**Sdk 2020.3.1.24 and Ndk r16b**|
|**Prog**|Unity|**Ver 2018.3.3f1**|
|**Prog**|Firebase|**Ver 8.3**|

   ### **Engines & Middleware**
Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan
menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan.

   ### **File Format**
|**File type**|**Extension**|**Description**|
| :- | :- | :- |
|**Assets**|.png|Image used in game|
|**Code Script**|.cs|Game Script|

### **Technical Code**
   ### **Technical specification**
|**Type**|**Description**|
| :- | :- |
|**Platform :**|Android Mobile|
|**Programming language :**|C#|


# **Technical Feature**
   ### **Rotasi Perputaran Coin Selama Idle dan Coin Seperti Di Tekan**
Pada game ini coin dibuat berputar searah jarum jam agar game terasa hidup dalam keadaan idle, supaya pemain tidak bosan karena game terlalu monoton

### **Implementation 1 – Inisiasi manual menggunakan script**
Membuat script yang akan mengatur transform perputaran coin per framenya dan menginisiasi gambar koin seperti di tekan.

### **Implementation 2 – Inisiasi menggunakan animation**
Menggunakan animasi untuk mengatur perputaran koin dan efek trigger pada koin.

### **Selected Implementation**
Karena untuk memudahkan penerapan disini saya sekaligus menggunakan script di GameManager.

### **Upgrade dan Unlock Resource**
Pada game ini tentu akan membosankan jika game hanya tap atau click saja maka dari itu ditambahkan fitur Upgrade dan Unlock untuk meningkatkan kualitas bermain si pemain.

### **Implementation 1 -  Inisiasi dua UI**
Menggunakan 2 UI yang saling bergantian yang diatur melalui script pada GameManager.

### **Implementation 2 – Menggunakan Transform UI**
Menggunakan 1 UI saja dan dapat berubah yang diatur melalui script pada GameManager.

### **Selected Implementation**
Karena dapat lebih memudahkan dan tidak memperbanyak game object untuk di read maka menggunakan trasnform UI.


# **Technical Design**
   ### **Class Diagram**
![](https://github.com/Cuitsu/ImplementasiFirebase-AGATE/blob/8afb62aec21476d89ffeab8282517fbb82f3d94c/Class%20Diagram.drawio.png)
   ### **Activity Diagram**
![](https://github.com/Cuitsu/ImplementasiFirebase-AGATE/blob/8afb62aec21476d89ffeab8282517fbb82f3d94c/Activity%20Diagram.drawio.png)

# **Administrative Data**
   ### **Server**
|Item|Value|Note|
| :- | :- | :- |
|Host IP|||
|Domain name|||
|Username|||
|Password|||

   ### **Database**
|Item|Value|Note|
| :- | :- | :- |
|Host IP|||
|Domain name|||
|Server username|||
|Server password|||
|DB username|||
|DB password|||

   ### **Other**

|Item|Value|Note|
| :- | :- | :- |
|Google store account|||
|Apple developer id|||
|Username|||
|Password|||

# **Reusable Codes**
   ### **Modul A**
   ### **Description**
   ### **How to Use**

# **Other Notes**
