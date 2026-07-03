jike menemukan error seperti `Pixel 7 API 29 is already running as process 38628.`

berarti Android Emulator masih berjalan di background, walaupun jendelanya mungkin sudah tertutup. Ada beberapa cara untuk menghentikannya.

# Cara 1. Menggunakan adb (Paling direkomendasikan)

Lihat emulator yang sedang aktif:
`adb devices`

Output:

`List of devices attached`
`emulator-5554 device`

Matikan emulator:
`adb -s emulator-5554 emu kill`

atau jika hanya ada satu emulator:
`adb emu kill`

# Cara 2. Kill process dari terminal

Karena error menunjukkan PID 38628, langsung hentikan prosesnya.

Windows
`taskkill /PID 38628 /F`

atau

`taskkill /IM emulator.exe /F`

Jika masih ada proses emulator lain:

`tasklist | findstr emulator`

Lalu kill semua:

`taskkill /F /IM emulator.exe`
`taskkill /F /IM qemu-system-x86_64.exe`

Linux/macOS
`kill -9 38628`

atau

`pkill emulator`
`pkill qemu-system`

# Cara 3. Dari Android Studio
1.View
2.Tool Windows
3.Device Manager
4.Klik tombol Stop (■) pada emulator yang sedang berjalan.

Jika tombol Stop tidak bekerja, gunakan Cara 2.

# Cara 4. Gunakan emulator command
Masuk ke folder emulator Android SDK.

Windows:

`cd %ANDROID_HOME%\emulator`

atau

`cd %LOCALAPPDATA%\Android\Sdk\emulator`

Lalu:

`emulator -list-avds`

dan

`emulator -avd "Pixel 7 API 29"`

Jika muncul pesan masih berjalan, kill prosesnya terlebih dahulu.

Jika emulator "ghost" (sering terjadi)

Kadang Android Studio crash sehingga file lock belum dibersihkan.
### 1.Tutup Android Studio.
### 2.Kill semua proses:
`taskkill /F /IM emulator.exe`
`taskkill /F /IM qemu-system-x86_64.exe`
`taskkill /F /IM adb.exe`

### 3.Restart adb:
`adb kill-server`
`adb start-server`
### 4.Jalankan kembali emulator.

Jika masih muncul "already running"

Biasanya ada file lock yang tertinggal.

Hapus file lock pada folder AVD:

Windows:

`C:\Users\<username>\.android\avd\Pixel_7_API_29.avd\`

Hapus semua file seperti:

`hardware-qemu.ini.lock`
`multiinstance.lock`
`*.lock`

Jangan menghapus file .img atau file konfigurasi lainnya.

Langkah diagnosis

Jalankan perintah berikut dan kirim hasilnya jika masalah tetap terjadi:

`adb devices`
`tasklist | findstr emulator`
`tasklist | findstr qemu`
`tasklist | findstr adb`

Dari output tersebut, saya bisa menentukan apakah masalahnya berasal dari proses yang masih aktif, server ADB, atau file lock pada AVD.