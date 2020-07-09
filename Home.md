# Membuat Form Login Menggunakan CodeIgniter 4 (Login & Logout) 

Pada kesempatan kali ini saya akan memberikan tutorial untuk membuat form login menggunakan CodeIgniter 4.

Alur pada form login yang saya buat ini adalah ketika user menginputkan email dan password yang benar dan sudah terdaftar di database, makan user tersebut akan masuk kedalam halaman home, dan apabila user menginputkan email dan password yang tidak sesuai dengan database, maka pada user form login tersebut akan muncul alert yang menampilkan bahwa user telah salah menginputkan email/password yang salah.

Berikut langkah - langkah nya :

### 1. Mengunduh CodeIgniter

Langkah yang sangat awal untuk membuat project CodeIgniter adalah mengunduh CodeIgniter pada website resminya yaitu ``` codeigniter.com ```. Setelah itu ekstrak file yang telah anda unduh pada direktori ``` xampp/htdocs ```. Setelah itu rename direktori yang telah dari hasil ekstrak menjadi nama project yang akan kalian buat.

### 2. Membuat database baru

Untuk membuat database, langkah pertama adalah menjalankan server pada xampp. 
Setelah itu kalian dapat menggunakan ``` phpmyadmin ``` ataupun ``` sqlyog ```

Kali ini saya menggunakan ``` sqlyog ``` untuk membuat database. 

Buatlah database ``` login ``` dengan nama tabel ``` user ``` dan atribut pada kolom seperti gambar dibawah ini : 

![1](https://user-images.githubusercontent.com/62317015/87064354-cc049c00-c239-11ea-955c-4e51606c7932.PNG)

### 3. Melakukan konfigurasi database pada CodeIgniter 4

Untuk menghubungkan database yang telah kita buat, kita harus melakukan konfigurasi file pada direktori ``` app/Config/Database.php ``` yang berada di direktori project kita. 
Berikut adalah konfigurasi nya :
 
```
public $default = [
		'DSN'      => '',
		'hostname' => 'localhost',
		'username' => 'root',
		'password' => '',
		'database' => 'login',
		'DBDriver' => 'MySQLi',
		'DBPrefix' => '',
		'pConnect' => false,
		'DBDebug'  => (ENVIRONMENT !== 'production'),
		'cacheOn'  => false,
		'cacheDir' => '',
		'charset'  => 'utf8',
		'DBCollat' => 'utf8_general_ci',
		'swapPre'  => '',
		'encrypt'  => false,
		'compress' => false,
		'strictOn' => false,
		'failover' => [],
		'port'     => 3306,
	];
``` 
Yang harus dilakukan konfigurasi pada file tersebut adalah pada ``` username :```  (disesuaikan dengan usernama pada database kita), setelah itu pada ``` database : ```  (disesuaikan dengan database yang akan kita gunakan).

### 4. Konfigurasi env

Konfigurasi pada env sangatlah penting agat suatu ketika kita mengalami masalah, maka CodeIgniter sendiri akan memberi petunjuk tentang dimana kesalah kita ketika menuliskan code. Cara konfigurasinya adalah bukalah file ``` env ```  pada project CI4 kita, setelah itu rename ``` env ```  menjadi ``` .env ```  agar file tersebut dapat menjalankan fungsinya. Lakukan konfigurasi pada ``` #CI_ENVIRONMENT = procuction ``` menjadi ``` CI_ENVIRONMENT = development ```.
![2](https://user-images.githubusercontent.com/62317015/87066462-d1afb100-c23c-11ea-8d01-6d9f0f0f3252.PNG)

### 5. Membuat View Untuk Halaman Login 

Langkah - langkah untuk membuat view untuk halaman login form adalah membuat file pada direktori ``` App/Views ```. Disini saya membuat file ``` user_form.php ```. 
Isikan kode berikut ini pada file  ```user_form.php  ```:
 ```
<!doctype html>
<html lang="en">
	<head>
    	<meta charset="utf-8">
    	<title>Login form</title>
		<link rel="stylesheet" href="<?= base_url('css/login.css')?>">
    	<link rel="canonical" href="https://getbootstrap.com/docs/4.5/examples/floating-labels/">

    	<!-- Bootstrap core CSS -->
 		<link href="<?= base_url('bootstrap/css/bootstrap.min.css')?>" rel="stylesheet" >

	 	<!-- Bootstrap core JS -->
		<link href="<?= base_url('bootstrap/js/bootstrap.min.js')?>" rel="stylesheet" >
		<link rel="apple-touch-icon" href="/docs/4.5/assets/img/favicons/apple-touch-icon.png" sizes="180x180">
		<link rel="icon" href="/docs/4.5/assets/img/favicons/favicon-32x32.png" sizes="32x32" type="image/png">
		<link rel="icon" href="/docs/4.5/assets/img/favicons/favicon-16x16.png" sizes="16x16" type="image/png">
		<link rel="manifest" href="/docs/4.5/assets/img/favicons/manifest.json">
		<link rel="mask-icon" href="/docs/4.5/assets/img/favicons/safari-pinned-tab.svg" color="#563d7c">
		<link rel="icon" href="/docs/4.5/assets/img/favicons/favicon.ico">
		<meta name="msapplication-config" content="/docs/4.5/assets/img/favicons/browserconfig.xml">
		<meta name="theme-color" content="#563d7c">
		
		<!-- Favicons -->
  </head>
  
  <body>
    <form class="form-signin card card-primary" method="POST">
  		<div class=" text-center mb-4">
    		<img class="mb-4" src="<?= base_url('img/bmw.png')?>" alt="" width="72" height="72"><br>
    		<h1 class="h3 mb-3 font-weight-normal">BMW Mottorrad</h1>
   
  		</div>
		
  		<div class="form-label-group">
    		<input type="email" id="email" class="form-control" name="email" holder="Email address" required autofocus>
    		<label for="inputEmail">Email address</label>
  		</div>
		
  		<div class="form-label-group">
    		<input type="password" id="password" name="password" class="form-control" placeholder="assword" required>
    		<label for="inputPassword">Password</label>
  		</div>

  		<div class="text-right p-t-8 p-b-31">
			<a href="#">
				Forgot password?
			</a>
 		</div>

  		<div class="checkbox mb-3">
    		<label>
      		<input type="checkbox" value="remember-me"> Remember me
    		</label>
		  </div>
		<br>  
  		<button class="btn btn-lg btn-primary btn-block" type="submit">Sign in</button>
		<br>
		
</body>
</html>

 ```
