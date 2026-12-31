# Android Project Template

Template dasar Android Studio menggunakan Kotlin dan Jetpack Compose.

## Memulai aplikasi baru

1. Gunakan repository ini sebagai GitHub Template atau clone/download repository.
2. Buka folder proyek di Android Studio.
3. Pilih **File > Sync Project with Gradle Files**.
4. Ganti `namespace` dan `applicationId` pada `app/build.gradle.kts`.
5. Ganti package folder dan deklarasi package Java/Kotlin agar sesuai dengan aplikasi.
6. Ganti nama aplikasi di `app/src/main/res/values/strings.xml`.
7. Ganti ikon aplikasi pada `app/src/main/res/mipmap-*`.

## Struktur penting

- `app/src/main/java` - kode aplikasi Kotlin.
- `app/src/main/res` - resource aplikasi.
- `app/build.gradle.kts` - konfigurasi module aplikasi.
- `gradle/libs.versions.toml` - versi dependency.
- `settings.gradle.kts` - konfigurasi Gradle dan module.

File `local.properties` dan konfigurasi lokal Android Studio tidak disertakan agar aman dan portable.

## Catatan Belajar GitHub

Saya sedang belajar menggunakan GitHub melalui HP Android.
Proyek ini akan saya kembangkan dengan bantuan AI.
ini kali ke 2 saya edit