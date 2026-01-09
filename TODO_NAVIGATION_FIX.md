# 📋 TODO: PERBAIKAN NAVIGASI WEBSITE KEMENBUD.COM

**Status:** 🟡 IN PROGRESS
**Priority:** HIGH
**Deadline:** ASAP

---

## ✅ COMPLETED

### 1. Audit & Dokumentasi
- [x] Audit semua path navigasi
- [x] Cek keberadaan semua file
- [x] Buat dokumen `PATH_NAVIGATION_AUDIT.md`
- [x] Identifikasi masalah path

### 2. Cleanup
- [x] Hapus folder `-` dan nested folders (10+ level)
- [x] Hapus file `-.html`
- [x] Hapus file temporary (`.htaccess_file_editor`, `nginx.txt`, `files_count.xml`)
- [x] Hapus folder `imgs/` (tidak dipakai)
- [x] Hapus folder `data/` (tidak dipakai)

### 3. .htaccess
- [x] Backup .htaccess lama
- [x] Bersihkan redirect rules untuk folder `-` yang sudah dihapus
- [x] Tambahkan rule untuk redirect `/folder/index/` ke `/folder/`
- [x] Optimasi rewrite rules

---

## 🔄 IN PROGRESS

### 4. Testing Path Navigasi
- [ ] Test semua link menu utama
- [ ] Test semua link submenu
- [ ] Test semua link layanan
- [ ] Test di berbagai browser

---

## ⏳ PENDING

### 5. Perbaikan Link HTML (Jika Diperlukan)

#### 5.1 Link Layanan di Sidebar
**File:** `index.html`, `visi-misi.html`, `tugas-fungsi.html`, dll.

**SEBELUM:**
```html
<a href="danaindonesiana-sub/index/">Dana Indonesia</a>
<a href="dapobud-sub/index/">Dapobud</a>
<a href="ipk-sub/index/">IPK</a>
<a href="ppkd-sub/index/">PPKD</a>
```

**SESUDAH:**
```html
<a href="danaindonesiana-sub/">Dana Indonesia</a>
<a href="dapobud-sub/">Dapobud</a>
<a href="ipk-sub/">IPK</a>
<a href="ppkd-sub/">PPKD</a>
```

**Action:**
- [ ] Update `index.html`
- [ ] Update `visi-misi.html`
- [ ] Update `tugas-fungsi.html`
- [ ] Update `peraturan.html`
- [ ] Update `berita.html`
- [ ] Update `artikel.html`
- [ ] Update `pengumuman.html`
- [ ] Update `sakip.html`
- [ ] Update `sakip-ditjenbud.html`
- [ ] Update `kontak.html`
- [ ] Update `info-budaya.html`
- [ ] Update `penerbitan-buku.html`

#### 5.2 Standardisasi Path Assets (Opsional)
**File:** Semua file HTML di root dan subfolder

**SEBELUM (di visi-misi.html):**
```html
<link rel="stylesheet" href="../wp-content/themes/newspaper-x/style.css">
<img src="../wp-content/uploads/2025/04/logo.png">
```

**SESUDAH:**
```html
<link rel="stylesheet" href="/wp-content/themes/newspaper-x/style.css">
<img src="/wp-content/uploads/2025/04/logo.png">
```

**Action:**
- [ ] Analisis dampak perubahan
- [ ] Test di development environment
- [ ] Update semua file jika diperlukan

---

## 📊 SUMMARY

### Files Status
- ✅ **Total Files Checked:** 16 HTML files
- ✅ **Files Found:** 16/16 (100%)
- ✅ **Files Missing:** 0
- ⚠️ **Files Need Update:** 12 (untuk link layanan)

### Navigation Status
- ✅ **Menu Utama:** 6 items - All files exist
- ✅ **Submenu:** 8 items - All files exist
- ⚠️ **Link Layanan:** 4 items - Need path fix
- ✅ **External Links:** 7 items - All OK

### Issues Fixed
- ✅ Removed 18 unnecessary files/folders
- ✅ Cleaned up .htaccess (removed 13 bad redirect rules)
- ✅ Added proper rewrite rules for clean URLs
- ✅ Added redirect for `/folder/index/` to `/folder/`

### Issues Remaining
- ⚠️ Link layanan masih menggunakan `/index/` (perlu diubah ke `/`)
- ⚠️ Path assets menggunakan relative path (opsional untuk diubah)

---

## 🎯 NEXT STEPS

### Immediate (Harus Dilakukan Sekarang)
1. **Test website** - Buka website di browser dan test semua link
2. **Verify .htaccess** - Pastikan rewrite rules berfungsi
3. **Check console errors** - Buka browser console untuk cek error

### Short Term (1-2 Hari)
1. **Fix link layanan** - Update semua link dari `/index/` ke `/`
2. **Test di mobile** - Pastikan responsive
3. **Test di berbagai browser** - Chrome, Firefox, Safari, Edge

### Long Term (Opsional)
1. **Standardisasi path assets** - Ubah ke absolute path
2. **Add 404 page** - Buat halaman 404 custom
3. **Add sitemap** - Update sitemap.xml jika ada perubahan
4. **Performance optimization** - Compress images, minify CSS/JS

---

## 📝 NOTES

### Tentang .htaccess
- File `.htaccess` sudah dikonfigurasi dengan baik
- Rewrite rules sudah handle konversi `/nama-halaman/` ke `nama-halaman.html`
- Redirect rules untuk folder `-` yang error sudah dihapus
- Tambahan rule untuk redirect `/folder/index/` ke `/folder/`

### Tentang Link Layanan
- Link saat ini: `danaindonesiana-sub/index/`
- Seharusnya: `danaindonesiana-sub/`
- Server akan otomatis load `index.html` dari folder tersebut
- Sudah ada redirect rule di .htaccess untuk handle ini

### Tentang Path Assets
- File di root menggunakan: `wp-content/...`
- File di subfolder menggunakan: `../wp-content/...`
- Keduanya berfungsi, tapi absolute path (`/wp-content/...`) lebih konsisten
- Perubahan ini opsional, tidak urgent

---

## 🐛 KNOWN ISSUES

### Issue #1: CSS Errors in index.html
**Location:** `index.html` lines 467, 469, 471, 473, 475
**Type:** CSS syntax error - "colon expected"
**Impact:** Minor - Tidak mempengaruhi functionality
**Priority:** Low
**Status:** Not fixed yet

**Details:**
```
- [css Error] Line 467: colon expected
- [css Error] Line 469: colon expected
- [css Error] Line 471: colon expected
- [css Error] Line 473: colon expected
- [css Error] Line 475: colon expected
```

**Action:** Perlu dicek dan diperbaiki jika mempengaruhi tampilan

---

## ✅ VERIFICATION CHECKLIST

### Before Going Live
- [ ] All navigation links work
- [ ] All service links work
- [ ] All external links work
- [ ] No 404 errors
- [ ] No console errors
- [ ] Images load correctly
- [ ] CSS loads correctly
- [ ] JS works correctly
- [ ] Mobile responsive
- [ ] Cross-browser compatible

### After Going Live
- [ ] Monitor server logs for 404 errors
- [ ] Check Google Search Console for crawl errors
- [ ] Verify sitemap is up to date
- [ ] Test from different locations/IPs
- [ ] Get user feedback

---

## 📞 CONTACT

**Developer:** BLACKBOXAI
**Date Created:** 2025-01-XX
**Last Updated:** 2025-01-XX
**Version:** 1.0

---

## 🔗 RELATED DOCUMENTS

- `PATH_NAVIGATION_AUDIT.md` - Detailed audit report
- `.htaccess` - Server configuration
- `.htaccess_live` - Backup of original .htaccess

---

**END OF TODO**
