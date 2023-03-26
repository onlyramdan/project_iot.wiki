**PROJECT IOT**

Skema Alat : 

![image](https://user-images.githubusercontent.com/77191112/227801153-8a947180-682b-467c-8a8b-6101f288bfed.png)

Desain 3 Alat : 

![image](https://user-images.githubusercontent.com/77191112/227801194-31a80b68-5b48-447c-8039-6948b1fdd89e.png)

Desain Website : 

![image](https://user-images.githubusercontent.com/77191112/227801220-c9b20f96-a4cc-4ada-9a68-1acaec85cf20.png)

Cara Kerja : 
Cara kerja dari alat ini yaitu untuk memberikan pakan otomatis dimana kita dapat memberikan pakan otomatis melalui sebuah website. Untuk memberikan pakan kita mengatur waktu pakan pada webset dengan dengan menggunnakkan Api kita dapat dapat menggunnkakkan HTTP Get untuk mendapatkan data Api berupa waktu pakan.Pada ESP 32 sendiri untuk menyesuakan waktunya dengan waktu yang telah kita inputkan dengan menggunnkkan protokol NTP. Terdapat sensor ph dan temperatur untuk mengetahui kondisi kolam dimana kita dapat memberikkan pakan jika kondisi air kolam tersebut sesuai dengan perilaku ikan yang akan kita beri pakan.Jika kondisi air kolam tidak sesuai maka tidak akan memberikkan pakan. Untuk mengetahui prilaku secara fisik ikannya kita juga menggunnakkan esp 32 cam dengan menggunakan machine learning untuk menditeksi kapan biasanya ikan makan. Sehingga kita dapat mengetahui waktu yang tepat untuk memberikan pakan guna esfiensi pakan. Adapun sensor lain seperti ultrasonik untuk mengetahui jumlah pakan dengan menggunnkkan jarak pakan pada wadah pakan sebagai indikator.
