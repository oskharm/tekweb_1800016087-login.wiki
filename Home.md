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

Langkah - langkah untuk membuat view untuk halaman login form adalah membuat file pada direktori ``` Views ```. Disini saya membuat file ``` user_form.php ```. 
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
Pada tag html form saya menggunakan method  ``` POST  ``` yang berfungsi untuk mengirimkan data atau nilai langsung ke action untuk ditampung, tanpa menampilkan pada URL. 
Apabila kita mengunakan file eksternal seperti image, bootstrap, css, dll, kita dapat menempatkan file eksternal yang akan kita panggil di direktori public di dalam direktori project CI 4 kita . Untuk memanggil file eksternal kita, dapat menggunakan code  ```<?= base_url('lokasi_ file_eksternal') ```.

### 6. Membuat Model

Model berfungsi untuk mengambil data yang ada didalam ditabase. Buatlah file baru didalam direktori  ``` App/Models ``` dengan nama  ```M_user.php ```
Berikut adalah kodenya :
 ```
<?php namespace App\Models;

use CodeIgniter\Model;

class M_user extends Model
{
    public function get_data($email, $password)
    {
        return $this->db->table('user')
        ->where(array('user_email' => $email, 'user_password' => $password))
        ->get()->getRowArray();
        }
}
 ```
Pada kode diatas terdapat function  ```get_data ``` yang berfungsi untuk mengambil data dari database dengan parameter data  yang diambil adalah kolom  ```user_email  ```dan ``` user_password ``` yang digunakan pada form login.

### 7. Membuat Controllers login

Controller  berfungsi untuk memproses request yang datang dari user melewati browser yang dimana controller akan mengambil data dari informasi melalui model.
Langkah untuk membuat controller adalah masuk ke dalam direktori  ``` Controllers ``` lalu membuat file  ``` Login.php  ```.
Berikut adalah kode nya:
 ```
<?php namespace App\Controllers;

use App\Models\M_user;

class Login extends BaseController
{
	public function index()
	{
		return view('user_form');
	}


	public function login_action()
	{
		$muser = new M_user();

		$email = $this->request->getPost('email');
		$password = $this->request->getPost('password');
		
		$cek = $muser->get_data($email, $password); 

		if (($cek['user_email'] == $email) && ($cek['user_password'] == $password))
		{
			session()->set('user_email', $cek['user_email']);
			session()->set('user_nama', $cek['user_nama']);
			session()->set('user_id', $cek['user_id']);
			return redirect()->to(base_url('user'));
		} else {
			session()->setFlashdata('gagal', 'Username / Password salah');
			return redirect()->to(base_url('login'));
		}
	}

	public function logout()
	{
		session()->destroy();
		return redirect()->to(base_url('login'));
	}
}
?>

 ```
Pada kode diatas berfungsi untuk mengatur alur tampilan yang akan ditampilkan pada halaman browser.  Pada kode menampilkan halaman  ``` user_form  ``` kemudian user melakukan login. Function login_action berfungsi untuk menyaring email dan password dari inputan user pada form login apakah sesuai dengan data pada database atau tidak. Jika  inputan data user sesuai dengan isi pada data database maka akan menuju ke halaman user, dan apabila  inputan data user tidak sesuai dengan isi pada data database maka akan menuju ke login form dan akan ada alert bahwa email/password salah.
Lalu, ada function logout yang berfungsi untuk ketika user berhasil login, maka akan masuk kedalam halaman user, disana user dapat melakukan logout.

### 8. Membuat View user
Kita akan membuat view user untuk tampilan ketika user telah berhasil melakukan login. Buatlah file  view user di direktori ``` Views ```.
Berikut adalah kode nya:
 ```
<!doctype html>
<html lang="en">
  <head>
      <meta charset="utf-8">
          <title>Login form</title>
          <link rel="stylesheet" href="<?= base_url('css/view.css')?>">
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
        
  </head>
  <body>
    <div class="jumbotron jumbotron-fluid pl">
    <h1 class="display-4">Hello, <?= session()->get('user_nama');?>!</h1>
    <p class="lead">Welcome to BMW Motorrad.</p>
    <hr class="my-4">
    <p></p>
    <a class="btn btn-primary btn-lg" href="<?= base_url('login/logout');?>" role="button">Logout</a>
    </div>

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
 ``` 

### 9. Membuat Controller user
Buatlah file  ``` User.php  ``` pada direktori  ``` Controllers  ```
Berikut adalah isi kode nya : 
 ```
<?php namespace App\Controllers;

class User extends BaseController
{
	public function index()
	{
		return view('user_view');
	}

	//--------------------------------------------------------------------

}

 ```
### 10. Demo project

berikut adalah halaman login form 

![3](https://user-images.githubusercontent.com/62317015/87126053-ba60da00-c2b5-11ea-8762-01e79bcee30d.PNG)

Berikut adalah alert ketika user telah menginputkan email dan password yang tidak sesuai pada database

![4](https://user-images.githubusercontent.com/62317015/87126057-baf97080-c2b5-11ea-9c8d-03227a68f255.PNG)

Berikut adalah ketika user berhasil melakukan login dengan menginputkan email dan password yang sesuai yang terdapat pada database

![4](https://user-images.githubusercontent.com/62317015/87126057-baf97080-c2b5-11ea-9c8d-03227a68f255.PNG)

Berikut adalah tampilan jika user melakukan logout 

![3](https://user-images.githubusercontent.com/62317015/87126053-ba60da00-c2b5-11ea-8762-01e79bcee30d.PNG)