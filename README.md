# CSR Platform using Web Development

This is a CSR (Corporate Social Responsibility) platform built with HTML, CSS, JavaScript, Node.js, Express, and MongoDB. It allows NGOs to register, submit details, and connect with corporate partners.

## Features

- NGO registration and authentication
- Multi-step NGO details form with file uploads
- Dashboard for NGOs
- Responsive design with dark mode support

## Setup and Deployment

### Local Development

1. Clone the repository
2. Install dependencies: `npm install`
3. Create a `.env` file with the following variables:
   ```
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   ```
4. Run the development server: `npm run dev`

### Cara Menyambung Database Melalui Netlify (How to Connect Database Through Netlify)

Karena aplikasi ini menggunakan Netlify Functions untuk backend, berikut adalah cara menyambung database:

#### 1. Siapkan Database MongoDB

- **Opsi 1: MongoDB Atlas (Direkomendasikan)**
  - Kunjungi [MongoDB Atlas](https://www.mongodb.com/atlas)
  - Buat akun gratis dan cluster
  - Buat database user
  - Whitelist IP Anda (atau 0.0.0.0/0 untuk semua)
  - Dapatkan connection string dari "Connect" > "Connect your application"

- **Opsi 2: Provider Database Lain**
  - Anda bisa menggunakan layanan seperti Supabase, PlanetScale, atau database yang kompatibel dengan MongoDB

#### 2. Konfigurasi Environment Variables di Netlify

1. Buka dashboard Netlify Anda
2. Pilih situs Anda (atau buat yang baru dengan menghubungkan repo GitHub)
3. Pergi ke Site Settings > Environment Variables
4. Tambahkan variabel berikut:
   - `MONGODB_URI`: Connection string MongoDB Anda (contoh: `mongodb+srv://username:password@cluster.mongodb.net/database_name`)
   - `JWT_SECRET`: String acak yang aman untuk signing JWT (generate dengan `openssl rand -base64 32`)

#### 3. Deploy ke Netlify

1. Hubungkan repository GitHub Anda ke Netlify
2. Set build command ke: `npm run build` (jika ada build script) atau kosongkan untuk static deployment
3. Set publish directory ke: `.`
4. File `netlify.toml` sudah dikonfigurasi untuk deploy functions dari `netlify/functions`
5. Deploy situs

#### 4. Verifikasi Koneksi Database

- Setelah deployment, test fungsi registrasi dan login
- Periksa Netlify function logs untuk error koneksi
- Pastikan cluster MongoDB Anda mengizinkan koneksi dari IP ranges Netlify (atau gunakan 0.0.0.0/0)

#### Troubleshooting Koneksi Database

Jika Anda mengalami error "Failed to fetch" atau "Error loading profile data":

1. **Periksa Environment Variables**: Pastikan `MONGODB_URI` dan `JWT_SECRET` sudah di-set di Netlify
2. **Periksa MongoDB Atlas**:
   - Pastikan cluster aktif
   - Verifikasi connection string benar
   - Pastikan IP whitelist sudah benar (0.0.0.0/0 untuk testing)
3. **Periksa Netlify Function Logs**:
   - Buka Netlify dashboard > Functions
   - Klik function yang error
   - Lihat logs untuk error spesifik
4. **Test Lokal**: Jalankan `npm run dev` dan test dengan local server
5. **Redeploy**: Setelah mengubah environment variables, redeploy situs

#### Contoh Connection String MongoDB Atlas

```
mongodb+srv://myuser:mypassword@cluster0.abcde.mongodb.net/csr-platform?retryWrites=true&w=majority
```

Ganti `myuser`, `mypassword`, `cluster0.abcde.mongodb.net`, dan `csr-platform` dengan nilai Anda sendiri.

## Project Structure

- `index.html` - Landing page
- `script.js` - Frontend JavaScript
- `server.js` - Local development server
- `netlify/functions/` - Serverless functions for Netlify
  - `auth.js` - Authentication endpoints
  - `ngo.js` - NGO data management
- `routes/` - Express routes for local development
- `models/` - MongoDB schemas
- `uploads/` - File upload directory

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new NGO
- `POST /api/auth/login` - Login NGO

### NGO Management
- `GET /api/ngo` - Get NGO details
- `POST /api/ngo` - Save/update NGO details

## Technologies Used

- Frontend: HTML5, CSS3, JavaScript (ES6+)
- Backend: Node.js, Express.js
- Database: MongoDB with Mongoose
- Authentication: JWT
- File Uploads: Multer
- Deployment: Netlify (static site + serverless functions)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

## License

This project is licensed under the ISC License.
