# Panduan release Python Quest ke GitHub Pages

Versi: **v0.8.2 — A World Saved by Code**

## A. Buat repositori

1. Buka https://github.com/new dan log masuk.
2. Nama repositori: `python-quest`.
3. Pilih **Public** jika menggunakan GitHub Free untuk Pages.
4. Biarkan pilihan Add README, .gitignore dan license tidak diaktifkan; pakej ini sudah menyediakan README dan notis hak cipta sendiri.
5. Klik **Create repository**.

**Penting:** repositori Public membenarkan orang melihat kandungan dan sejarah fail. GitHub Pages tidak menyembunyikan HTML atau JavaScript yang dihantar ke browser. Pakej ini menggunakan notis hak cipta, bukan lesen open source; semak notis tersebut sebelum release.

## B. Upload fail

1. Extract ZIP ini. Jangan upload ZIP sahaja.
2. Pilih **uploading an existing file** pada repositori kosong. Jika sudah ada fail, pilih **Add file → Upload files**.
3. Upload semua fail yang telah diextract ke root repositori. Pastikan `index.html` tidak berada dalam subfolder.
4. Gunakan commit message: `Release Python Quest v0.8.2 beta`.
5. Commit ke branch lalai (`main`, jika menggunakan nama lalai GitHub).

Fail `.nojekyll` ialah fail kosong opsyenal yang menandakan tiada proses Jekyll diperlukan. Jika aplikasi pengurusan fail telefon menyembunyikannya, GitHub Pages biasanya masih boleh menerbitkan HTML ini tanpa fail tersebut.

## C. Aktifkan website

1. Pergi ke **Settings → Pages**.
2. Di bawah **Build and deployment**, pilih **Deploy from a branch** sebagai Source.
3. Pilih branch `main` (atau branch lalai sebenar) dan folder **/ (root)**.
4. Klik **Save**.
5. Tunggu GitHub menyelesaikan deployment. Boleh semak tab Actions atau Settings → Pages.
6. Salin URL sebenar yang muncul di Settings → Pages.

Contoh format URL:

`https://USERNAME.github.io/python-quest/`

Gantikan USERNAME dengan username GitHub kau. Contoh ini bukan website yang telah diterbitkan.

## D. Sebelum umumkan di Threads

Buka link sebenar pada telefon dan desktop:

- [ ] Halaman prolog muncul dan permainan boleh dimulakan.
- [ ] Quest awal dapat diselesaikan dengan blok pergerakan.
- [ ] Text input dan math input berfungsi pada skrin sentuh.
- [ ] Listening Gate menerima secret word yang betul.
- [ ] Quest IF/ELSE boleh dibina dan dijalankan menggunakan decision builder.
- [ ] Tap editor berfungsi jika Blockly tidak tersedia.
- [ ] Refresh tidak membuang progress pada browser dan URL yang sama.
- [ ] Link boleh dibuka oleh orang lain tanpa log masuk.

Labelkan release sebagai **Public Beta**, kerana ujian pada peranti sebenar masih perlu diperluas.

Untuk maklum balas, kumpulkan jenis peranti/browser, quest, masalah dan cadangan. Elakkan meminta maklumat peribadi kanak-kanak.

## E. Update versi akan datang

Gantikan `index.html` dalam repositori dengan salinan versi baharu dan kemas kini CHANGELOG. Commit perubahan ke branch penerbitan yang sama. GitHub Pages akan menerbitkan semula; semak semula URL setelah deployment selesai.

Dokumentasi rasmi: https://docs.github.com/en/pages/quickstart
