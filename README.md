# Laravel for Rust — Sistem Login & Dashboard

Dokumentasi panduan lengkap mulai dari instalasi proyek, konfigurasi database SQLite, pembuatan akun awal (*seeder*), hingga implementasi sistem autentikasi (**Login & Logout**) dan halaman **Dashboard** menggunakan **Laravel for Rust v0.2.0** (Inertia v3 + React + TypeScript + Tailwind CSS).

---

## 1. Prasyarat Environment (Linux Mint / Ubuntu)

Pastikan seluruh perkakas berikut sudah terpasang di sistem sebelum memulai:

1. **System Build Tools & OpenSSL:**
   ```bash
   sudo apt update && sudo apt install -y build-essential curl git pkg-config libssl-dev
   ```
2. **Rust & Cargo (Minimal v1.99+):**
   Instal melalui `rustup` resmi (hindari versi `apt` karena versinya tertinggal):
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://rustup.rs | sh
   source "$HOME/.cargo/env"
   rustc --version
   ```
3. **Node.js & npm:** Dibutuhkan untuk bundling frontend Vite + React.
4. **Laravel CLI Resmi:**
   ```bash
   curl -fsSL https://laravel.com | sh
   echo 'export PATH="$HOME/.laravel/bin:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   laravel --version
   ```

---

## 2. Inisialisasi Proyek & Konfigurasi SQLite

1. **Buat Proyek Baru:**
   ```bash
   laravel new dashboard --rust
   cd dashboard
   npm install
   ```

2. **Aktifkan Driver SQLite di `Cargo.toml`:**
   Buka `Cargo.toml` dan ubah feature database menjadi `"database-sqlite"`:
   ```toml
   [dependencies]
   laravel-rust = { version = "0.2", features = ["database-sqlite", "redis", "sqs"] }
   ```

3. **Atur Koneksi Database di `.env`:**
   Ubah konfigurasi `DB_CONNECTION` dan `DATABASE_URL` menjadi:
   ```env
   DB_CONNECTION=sqlite
   DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
   ```
   *(Flag `?mode=rwc` otomatis membuat file `database.sqlite` di folder `storage/app/` saat migrasi dijalankan).*

4. **Jalankan Migrasi Awal:**
   ```bash
   laravel migrate
   ```

---

## 3. Membuat Akun Awal via Seeder

Karena proyek ini hanya menyediakan halaman **Login** (tanpa registrasi publik), buat akun awal di `database/seeders/mod.rs`:

```rust
use laravel::db::seeder;
use laravel::model::create;

use crate::models::User;

#[seeder(default, without_events)]
pub async fn database() -> laravel::Result<()> {
    // User::factory().count(10).create().await?;

    create!(User::factory() {
        name: "Test User",
        email: "admin@example.com",
        password: "password",
    })
    .await?;

    Ok(())
}
```

Jalankan seeder di terminal:
```bash
laravel db:seed
```

---

## 4. Implementasi Backend (Handlers & Routing)

### A. Handler Autentikasi (`src/http/handlers/auth.rs`)
Menangani halaman login, validasi input (`LoginForm`), verifikasi kredensial via `auth.attempt`, dan proses logout dengan pembersihan riwayat browser (`inertia.clear_history()`).

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::http::Redirect;
use laravel::inertia::{self, Inertia, Page, props};
use laravel::prelude::*;

use crate::http::handlers::dashboard;
use crate::models::User;

#[laravel::input]
#[validate(anyone)]
pub struct LoginForm {
    #[transform(lowercase)]
    #[validate(required, email)]
    pub email: String,
    #[validate(required)]
    pub password: Password,
    #[serde(default)]
    pub remember: bool,
}

#[laravel::auth::page(login)]
pub async fn show_login() -> Page {
    inertia::render("auth/Login", props! {})
}

pub async fn login(auth: Auth<User>, Valid(form): Valid<LoginForm>) -> laravel::Result<Redirect> {
    auth.attempt(&form.email, &form.password)
        .remember(form.remember)
        .await?;

    Ok(Redirect::intended(dashboard::index, ()))
}

pub async fn logout(auth: Auth<User>, inertia: Inertia) -> laravel::Result<Redirect> {
    auth.logout().await?;
    inertia.clear_history();

    Ok(Redirect::to("/login"))
}

```

### B. Handler Dashboard (`src/http/handlers/dashboard.rs`)
Mengekstrak user yang sedang login menggunakan `Authenticated<User>` dan mengirimkannya sebagai *props* ke React.

```rust
use laravel::auth::Authenticated;
use laravel::inertia::{self, Page, props};

use crate::models::User;

#[laravel::auth::page(home)]
pub async fn index(Authenticated(user): Authenticated<User>) -> Page {
    inertia::render(
        "Dashboard",
        props! {
            user => user,
        },
    )
}

```

### C. Registrasi Modul Handler (`src/http/handlers/mod.rs`)
Setiap file handler baru di Rust wajib didaftarkan di `mod.rs`:
```rust
pub mod auth;
pub mod dashboard;
pub mod welcome;
```

### D. Perlindungan Rute & Middleware (`src/routes/web.rs`)
- **`RedirectIfAuthenticated`**: Mencegah user yang sudah login mengakses kembali halaman `/login`.
- **`Authenticate`**: Mengalihkan tamu (*guest*) yang mencoba membuka `/dashboard` ke halaman `/login`.

```rust
use laravel::auth::{Authenticate, RedirectIfAuthenticated};
use laravel::http::middleware::PreventRequestForgery;
use laravel::prelude::*;

use crate::http::handlers::{auth, dashboard, welcome};

pub fn routes(route: &mut Router) {
    route.get("/", welcome::show);

    route.middleware(RedirectIfAuthenticated).group(|route| {
        route.get("/login", auth::show_login);
        route.post("/login", auth::login);
    });

    route.middleware(Authenticate).group(|route| {
        route.get("/dashboard", dashboard::index);
        route.post("/logout", auth::logout);
    });

    route
        .fallback(async || laravel::abort(404))
        .without_middleware::<PreventRequestForgery>();
}

```

### E. Keamanan Riwayat Browser (`src/http/middleware/handle_inertia_requests.rs`)
Aktifkan enkripsi riwayat Inertia agar halaman Dashboard tidak bisa dilihat kembali lewat tombol *Back* setelah logout:

```rust
use laravel::inertia::{self, Props, props};
use laravel::prelude::*;

pub struct HandleInertiaRequests;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, request: &Request) -> laravel::Result<Props> {
        Ok(props! {
            name => laravel::config().app.name.clone(),
            status => request.session().ok().and_then(|session| session.get::<String>("status")),
        })
    }

    fn error_page(&self) -> Option<&str> {
        Some("Error")
    }
}

```

---

## 5. Implementasi Frontend (Inertia + React)

### A. Halaman Login (`resources/js/pages/auth/Login.tsx`)
```tsx
import { useForm } from '@inertiajs/react';
import { FormEvent } from 'react';

export default function Login() {
    const { data, setData, post, processing, errors } = useForm({
        email: '',
        password: '',
        remember: false,
    });

    const handleSubmit = (e: FormEvent) => {
        e.preventDefault();
        post('/login');
    };

    return (
        <div className="min-h-screen bg-slate-900 text-white p-6 flex items-center justify-center">
            <div className="max-w-md w-full bg-slate-800 rounded-xl p-8 shadow-lg border border-slate-700">
                <h1 className="text-2xl font-bold text-orange-400 mb-2">Login</h1>
                <p className="text-sm text-slate-400 mb-6">Masuk untuk mengakses halaman dashboard.</p>

                <form onSubmit={handleSubmit} className="space-y-4">
                    <div>
                        <label className="block text-xs text-slate-300 mb-1">Email</label>
                        <input
                            type="email"
                            value={data.email}
                            onChange={(e) => setData('email', e.target.value)}
                            placeholder="admin@example.com"
                            className="w-full bg-slate-700 border border-slate-600 rounded-lg px-4 py-2 text-sm focus:outline-none focus:border-orange-400"
                        />
                        {errors.email && <p className="text-red-400 text-xs mt-1">{errors.email}</p>}
                    </div>

                    <div>
                        <label className="block text-xs text-slate-300 mb-1">Password</label>
                        <input
                            type="password"
                            value={data.password}
                            onChange={(e) => setData('password', e.target.value)}
                            placeholder="••••••••"
                            className="w-full bg-slate-700 border border-slate-600 rounded-lg px-4 py-2 text-sm focus:outline-none focus:border-orange-400"
                        />
                        {errors.password && <p className="text-red-400 text-xs mt-1">{errors.password}</p>}
                    </div>

                    <label className="flex items-center gap-2 text-xs text-slate-300">
                        <input
                            type="checkbox"
                            checked={data.remember}
                            onChange={(e) => setData('remember', e.target.checked)}
                            className="rounded bg-slate-700 border-slate-600"
                        />
                        Ingat saya
                    </label>

                    <button
                        type="submit"
                        disabled={processing}
                        className="w-full bg-orange-500 hover:bg-orange-600 disabled:opacity-50 py-2 rounded-lg text-sm font-medium transition"
                    >
                        Masuk
                    </button>
                </form>
            </div>
        </div>
    );
}

```

B. Halaman Dashboard (resources/js/pages/Dashboard.tsx)

```tsx
import { router } from '@inertiajs/react';

interface DashboardProps {
    user: {
        id: number;
        name: string;
        email: string;
    };
}

export default function Dashboard({ user }: DashboardProps) {
    const handleLogout = () => {
        router.post('/logout');
    };

    return (
        <div className="min-h-screen bg-slate-900 text-white p-8 flex flex-col items-center justify-center">
            <div className="max-w-lg w-full bg-slate-800 rounded-xl p-8 shadow-lg border border-slate-700">
                <div className="flex justify-between items-center mb-6">
                    <h1 className="text-2xl font-bold text-orange-400">Dashboard</h1>
                    <button
                        type="button"
                        onClick={handleLogout}
                        className="text-xs bg-slate-700 hover:bg-red-500/20 hover:text-red-300 text-slate-300 px-3 py-1.5 rounded-lg transition"
                    >
                        Logout
                    </button>
                </div>

                <p className="text-slate-300 text-sm">
                    Selamat datang kembali, <span className="font-semibold text-white">{user.name}</span> ({user.email}).
                </p>
            </div>
        </div>
    );
}

```
