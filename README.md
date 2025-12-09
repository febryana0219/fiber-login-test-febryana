# Sistem Login Go Fiber + Redis

Project ini adalah contoh sederhana sistem login menggunakan **Go Fiber** dan **Redis**.  
Data user disimpan di Redis dengan key:

`login_<username>`

Format value:

```json
{
    "realname": "Nama Lengkap",
    "email": "email@example.com",
    "password": "sha1-hash"
}
```

Password disimpan dalam bentuk **SHA1**.

## Cara menjalankan

1. Jalankan Redis
2. Install dependency:

```sh
go mod tidy
```

3. Jalankan aplikasi:

```sh
go run main.go
```

## Login

Endpoint:

`POST /login`

Body:

```json
{
    "username": "john",
    "password": "password"
}
```

Aplikasi akan:

- Mengambil data dari Redis (`login_john`)
- Melakukan hash SHA1 pada password input
- Membandingkan dengan password yang tersimpan

Jika cocok → login berhasil.