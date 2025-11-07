# mycoding2

Deskripsi singkat: Situs statis dengan HTML/CSS/JS.

Cara publish:
- Opsi cepat (tanpa CI): letakkan `index.html`, `styles.css`, `script.js` di folder `docs/` atau root, lalu ke GitHub → Settings → Pages → Source: `main` dan Folder: `/docs` (atau `/`).
- Opsi otomatis (dengan build, mis. React): pakai GitHub Actions untuk `npm run build` lalu deploy ke `gh-pages` menggunakan `JamesIves/github-pages-deploy-action`.

File penting yang disarankan:
- `README.md` — dokumentasi proyek (file ini).
- `LICENSE` — lisensi (contoh: MIT).
- `.gitignore` — jangan commit file yang tidak perlu (node_modules, build artifacts).

Contoh struktur sederhana:
```
/ (root)
  ├─ docs/ (opsional untuk GitHub Pages tanpa Actions)
  │   ├─ index.html
  │   ├─ styles.css
  │   └─ script.js
  ├─ .github/workflows/deploy-react.yml (opsional, untuk project yang perlu build)
  ├─ README.md
  ├─ LICENSE
  └─ .gitignore
```

Jika Anda beritahu: apakah proyek ini statis atau menggunakan React/Vue/Next/Jekyll — saya akan berikan file workflow/deploy yang pas atau langkah-langkah lebih detil untuk commit & pengaturan Pages.
