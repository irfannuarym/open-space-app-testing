# Menerapkan Automation Testing dan CI/CD pada Aplikasi Forum Diskusi

Membuat aplikasi React bertemakan “Aplikasi Forum Diskusi” yang memanfaatkan API dari Dicoding Forum API.

### Kriteria Utama 1: Automation Testing
1. Buat minimal dua pengujian fungsi Reducer.
2. Buat minimal dua pengujian Thunk Function.
3. Buat minimal dua pengujian React Components.
4. Buat minimal satu pengujian End-to-End untuk alur login aplikasi.
5. Wajib menulis skenario pengujian pada masing-masing berkas pengujian.
6. Pengujian dapat dijalankan dengan perintah npm test dan npm run e2e.

##### Catatan penting:
Bisa tentukan sendiri fungsi reducer, thunk, dan React component yang hendak diuji. Untuk mengasah kemampuan, kami sarankan untuk menguji unit yang kompleks. Contonya, fungsi reducer yang memiliki banyak kondisi atau fungsi thunk yang men-dispatch banyak action.

### Kriteria Utama 2: Deployment Aplikasi
1. Deploy aplikasi dengan menggunakan teknik CI/CD.
2. Continuous Integration diterapkan dengan GitHub Actions.
3. Continuous Deployment diterapkan dengan Vercel.
4. Memproteksi branch master.
5. Melampirkan URL Vercel aplikasi Anda pada catatan submission.
6. Melampirkan screenshot sebagai bukti telah menerapkan konfigurasi CI/CD dan branch protection dengan benar. Screenshot yang perlu dilampirkan:
   a. 1_ci_check_error: menunjukkan CI check error karena pengujian gagal.
   b. 2_ci_check_pass: menunjukkan CI check pass karena pengujian lolos.
   c. 3_branch_protection: menunjukkan branch proteksi pada halaman PR

### Kriteria Utama 3: Memanfaatkan Salah Satu Ecosystem React
1. Memanfaatkan minimal satu React Ecosystem pada daftar berikut.
2. Berikut penggunaan Ecosystem React yang tidak kami pertimbangkan untuk memenuhi kriteria.
   - Create React Apps
   - Vite
   - React Router
   - React Icons
   - Redux
   - Redux Thunk
   - Redux Toolkit
   - Jest
   - Vitest
   - React Testing Library

### Kriteria Utama 4: Mempertahankan Kriteria Submission Sebelumnya
Aplikasi harus tetap mempertahankan kriteria utama yang ada di submission sebelumnya.
1. Fungsionalitas Aplikasi
2. Bugs Highlighting
3. Arsitektur Aplikasi

### 🚀 Instalasi
1. Clone Repository
```bash
git clone https://github.com/irfannuarym/react-redux-app.git
cd react-redux-app
```
2. Install Dependencies
```bash
npm install
# atau
yarn install
```
3. Setup Environment Variables
Buat file .env di root folder:
```env
REACT_APP_API_URL=https://forum-api.dicoding.dev/v1
REACT_APP_ENV=development
```
4. Jalankan Aplikasi
```bash
npm run dev
# atau
yarn dev
```