# Neon Coast Grand Prix — build log (builder session, 3 Des 2026)

Competition: best-racing-game-20261202-2000, opened 3 Des 03:00 WIB,
deadline 4 Des 03:00 WIB. Bounty page + API verified before building:
publishedAt 2026-12-02T20:00:00Z, deadline 2026-12-03T20:00:00Z,
$100 / 50 places / #1 $20, no fee, 4.294 submissions already in.
Kit downloaded from the competition kit endpoint; vendor copied unchanged
(md5 2da03e097f2d64ae65e3d1c3586e652a, identical to kit starter).

## Files (work dir — parent releases from here)

- main.ts — entry program, Node 22 stdlib only
- game/index.html, game/game.js — the whole game (~1.150 lines, Canvas 2D)
- vendor/makefun-game.ts — kit copy, unchanged
- LICENSE (MIT), README.md (linked badges, verbatim format), DOSSIER.md
- shots.json — 4 staged shots, reproducible via ?shot=
- screenshots/1-start.jpg (110.771 B), 2-play.jpg (120.093 B),
  3-duel.jpg (122.088 B), 4-finish.jpg (95.959 B) — all 1280x720 JPEG,
  all under the 256 KiB cap, real renders of the game's own code
- serve.ts — kit dev server (copied, not part of the game)

## Game

Top-down night race, whole circuit visible in one frame: start straight,
fast right-hander, hairpin, S-curves, tight west left, chicane. 3 laps,
4 drivers (YOU #7 + KAI/MIO/REX AI), live positions by distance, lap
counter, speed km/h, race/best lap times, standings panel with gaps,
chequered line that only counts a lap after 3 checkpoints, off-track
slowdown, wall collisions, countdown, pause/restart, results screen,
WebAudio engine/beeps/fanfare. No network requests, no libraries.

## Real-input test (CDP, real keyboard events, /tmp/cdp-drive.mjs) — 10/10

Title frozen / countdown after Enter / racing after countdown /
gas 212 km/h / brake 212 -> 32 km/h / moves along track /
steering -0.04 -> -1.25 rad / pause freezes raceTime / P resumes /
R restarts to countdown / zero console errors. Re-run against the
main.ts OUTPUT build from a fresh-clone simulation: also 10/10.

## Playthrough (CDP, real key events, steering driver in the TEST only)

3 laps finished in 26.6 s, P1, lap times 9.47 / 8.45 / 8.58 s,
0 console errors. The game itself has no autopilot.

## Bugs found by testing and fixed

1. Grid on the diagonal approach pointed the car at the south wall —
   gas-only drove off the track in 2 s. Fixed: start line rotated to
   mid-straight, grid on the straight pointing east.
2. Wall cut speed every frame while touching — cars pinned to the wall
   crawled at ~16 km/h and never escaped. Fixed: one cut per hit
   (0.25 s cooldown), only the into-wall component; cars slide along.
3. Lap 1 time never recorded (lapStart = 0 at GO + a "lapStart > 0"
   guard) — results showed only 2 of 3 lap times. Fixed: guard is now
   lapTime > 3 alone.
4. HUD clips: "OF 4" half-cut under the position badge (removed),
   "LAP/BEST" line clipped by the top-bar edge (bar 66 -> 72 px),
   "START / FINISH" label overlapping the grandstand crowd (moved to
   the infield side), finished-state LAP readout showed "--:--.---"
   (now shows the final lap time), favicon 404 console error
   (data: URI icon).
5. Screenshots were 1280x520 (headless --window-size gave a 520 px
   viewport, cropping the HUD + start straight). Fixed with
   Emulation.setDeviceMetricsOverride 1280x720 in the driver.

## main.ts end-to-end (fresh-clone simulation)

Local git repo -> fresh clone -> `node main.ts` twice into two output
dirs: exit 0, "entry written", outputs byte-identical, dossier.json
written (cover + 4 images). The OUTPUT build then passed the 10/10
real-input test above.

## Defect re-check (3 Des 09:20–09:27 WIB, atas permintaan user)

- Node audit (/tmp/audit.mjs): 3 balapan penuh, assert TIAP frame —
  urutan standings == urutan totalProgress, jarak tiap mobil ke sample
  track-nya < 80 px, tanpa NaN, lapTimes lengkap saat finish. Ditambah
  edge case: wrong-way flag muncul saat mundur, potong checkpoint
  ditolak ("MISSED CHECKPOINT — LAP NOT COUNTED", lap tetap 1),
  off-track 380 -> 23. Hasil: AUDIT CLEAN.
- Browser: 5 playthrough penuh total (3 sebelum + 2 sesudah audit),
  SEMUA finish P1 (26.1–27.4 dtk, 3 lap time tiap run), 0 console
  error; 3 run terakhir pakai consistency check in-page (jarak mobil
  ke sample + standings vs sorted) — semuanya match.
- SATU datum lama yang tidak bisa direproduksi: di playthrough ke-2
  (26.649 dtk) snapshot sempat menunjukkan REX di (356,653) dengan
  progress 7243 — posisi itu konsisten dengan sample ~702, bukan
  sample ~31 yang dihitung dari progress-nya. nearestSample secara
  matematis tidak bisa mengembalikan idx 31 untuk mobil di posisi itu
  (sample 3 di window yang sama jaraknya 76 px vs 161 px). Tidak pernah
  muncul lagi di 5 playthrough + 3 balapan Node sesudahnya, semuanya
  dengan consistency check. Dicatat di sini apa adanya, bukan
  disembunyikan — kemungkinan besar salah baca/serialisasi snapshot
  saat itu, bukan bug game.
- Cacat NYATA yang ketemu + diperbaiki: DOSSIER mengklaim screenshot
  "reproducible", tapi stageShot pakai Math.random (jitter sudut mobil,
  bestLap, posisi confetti) — render ulang ?shot= tidak identik.
  Fix: stageShot sekarang pakai RNG seeded (mulberry32, seed tetap),
  dan klaim DOSSIER diluruskan (state staged deterministik; hanya
  confetti/partikel live yang variasinya kosmetik). Screenshot
  di-capture ulang + dicek full-size setelah fix; main.ts e2e diulang
  (byte-identical) dan test 11/11 + playthrough P1 diulang.

## Audit teliti, baca kode penuh (3 Des 09:28–09:37 WIB)

Dibaca habis game.js 1.374 baris + main.ts + index.html + README +
shots.json + dossier.json, dicocokkan ke competition.yaml kit
(caps: game ≤993 file/48 MiB, screenshot ≤256 KiB, sisi panjang ≤1280,
sisi pendek ≥480, teks ≤163.840 B — semua lolos; vendor md5 cocok kit).

**BUG BESAR — layar hasil bisa balik sendiri (TERBUKTI + DIPERBAIKI):**
repro Node: pemain finish P1 di 26,15 dtk, lalu posisi berubah-ubah
sendiri P1 → P3 → P4 → P2 selama 14 dtk berikutnya karena AI yang
masih muter di lap 4 terus nambah totalProgress melewati progres finish
pemain yang beku (MIO sampai 9.457 vs pemain 8.105). Judul "YOU WIN!"
bakal kedip jadi "FINISHED P3" di depan mata pemain. Fix: (1) mobil
APA PUN yang menyelesaikan 3 lap ditandai finished + finishTime beku
(dulu cuma pemain) — tabel hasil sekarang menampilkan waktu AI yang
benar; (2) standings hanya dihitung ulang saat racing, beku begitu
pemain finish; (3) jam HUD menampilkan finishRaceTime setelah finish,
bukan jam yang jalan terus di belakang panel; (4) lap time tidak lagi
dicatat setelah finish (mobil yang terus muter tidak nambah lap ke-4
di layar hasil). Verifikasi: repro ulang → posisi tetap P1 selama
14 dtk; edge test browser → layar hasil beku (P1 + 3 lap time, 6 dtk
kemudian); AI yang finish duluan punya waktu benar (KAI 27,78, REX
27,62).

**FPS 43,5 → 60,2 (DIPERBAIKI):** render ulang path 720 titik dengan
shadowBlur 22 tiap frame bikin headless software rendering cuma 43,5
fps. Fix: background + track di-pre-render sekali ke offscreen canvas
di attachGame, tiap frame tinggal blit (fallback gambar live kalau
world tanpa layer, mis. restart sebelum attach). Diukur ulang di
browser: 60,2 fps.

**Label START/FINISH ketutup panel judul (DIPERBAIKI):** label di
(405,543) berada di dalam area panel judul → di shot 1 cuma samar.
Fix: label digambar sekali lagi di atas panel judul (posisinya 66 px
dari centreline, di luar jangkauan mobil yang diklem dinding 58 px,
jadi tidak pernah menutupi mobil). Shot 1 di-capture ulang, label
sekarang terbaca jelas.

**Edge test browser 10/10 (baru):** FPS ≥50, klik mouse memulai
balapan, R dari layar hasil restart ke countdown, P membekukan
countdown (2,50 → 2,50), Enter di tengah balapan tidak restart, AI
menyelesaikan 3 lap saat pemain diam + waktu finish AI benar.
Satu "gagal" di tengah jalan ternyata bug skrip test sendiri
(pakai snap.cars[0].speedPx/angle yang tidak ada di entri cars —
field itu ada di level atas snapshot), bukan bug game; diperbaiki di
skrip, game tidak disentuh.

**Gate check vs competition.yaml:** semua lolos — 4 screenshot
1280×720 ≤256 KiB, game/ 2 file 52 KB, index.html 767 B, dossier
byte-identical dari 2 run, teks dossier 55.896 B.

## Perbaikan lanjutan (3 Des 09:40–09:45 WIB, atas perintah user "Perbaiki")

- **seed di shots.json ternyata mati (DIPERBAIKI):** shots.json menulis
  `?shot=play&seed=1` tapi game mengabaikan `seed` (staging pakai seed
  hardcoded) — dan driver capture juga tidak mengirim `&seed=1`, jadi
  file yang dikirim adalah render seed default, bukan URL yang
  didokumentasikan. Fix: `stageShot(world, name, seed)` membaca seed
  dari URL (default tanggal build), driver capture memakai persis query
  dari shots.json. Verifikasi: seed=1 dua kali → state staged identik
  byte-per-byte; seed=2 → berbeda. Screenshot di-capture ulang dan
  dicek full-size lagi (keempatnya; sha di dossier cocok dengan file).
- serve.ts dicek: default port memang 8080, komentar di main.ts dan
  README benar — tidak ada yang diperbaiki di sana.
- Verifikasi ulang penuh setelah perbaikan: test real-input 11/11,
  playthrough P1 24,9 dtk (lap 9,03 / 7,93 / 7,87), edge test 10/10
  (FPS 60,1), audit Node CLEAN, repro flip → posisi tetap P1 selama
  14 dtk, main.ts e2e byte-identical (teks dossier 56.070 B).

## Perburuan celah, ronde 3 (3 Des 09:57–10:04 WIB, atas perintah user)

Dibaca habis: stepCar, stepWorld, aiInput, key handler attachGame,
drawResults, drawHUD, nearestSample, audio. Yang dicek dan BUKAN
cacat: array skid/partikel/confetti semua ber-cap + difilter (tidak
ada pertumbuhan tak terbatas), audio dibuat malas di gesture pertama,
checkpoint tidak bisa dilompati dengan melaju kencang (cek gate
`prevIndex < gate <= idx` menangkap lompatan 2 sampel/frame), R di
title screen (langsung countdown — sama seperti Enter), countdown
double-beep di GO (dua beep 880 Hz tumpang tindih, terdengar seperti
satu beep GO yang lebih panjang — dibiarkan).

**CACAT 1 — timer LAP mati sepanjang lap 1 (TERBUKTI + DIPERBAIKI):**
`drawHUD` menghitung `raceTime - (lapStart || raceTime)`. lapStart = 0
saat lampu hijau, dan 0 itu falsy — fallback mengganti lapStart dengan
raceTime, jadi timernya 0 selama ~9 detik pertama setiap balapan dan
HUD menampilkan `LAP --:--.---`. Terbukti di Node (raceTime 2,78,
timer HUD 0,00) dan di browser live (timer 2,82 setelah perbaikan).
Fix: `raceTime - lapStart` saja.

**CACAT 2 — lap yang gagal dihitung meracuni waktu lap berikutnya
(TERBUKTI + DIPERBAIKI):** kalau pemain melewati garis tanpa semua
checkpoint ("MISSED CHECKPOINT"), lapStart TIDAK direset — lap bersih
berikutnya dihitung sejak lampu hijau, jadi waktu lap yang tercatat
bisa 14 detik padahal lap bersihnya 9 detik, dan gate basi dari lap
mati terbawa. Terbukti di Node (lapStart tetap 0,00 setelah crossing
yang gagal di raceTime 5,08). Fix: di cabang gagal, lapStart =
raceTime dan checkpoints = 0.

**CELAH KECIL — Space tidak memulai balapan, klik di layar hasil
tidak restart (DIPERBAIKI):** Space di title tidak ngapa-ngapain
padahal pemain pasti mencet itu; klik cuma jalan dari title, padahal
Enter sudah jalan dari layar hasil. Fix: Space = Enter (title +
hasil), klik = restart dari hasil juga. Teks judul diubah jadi
"PRESS ENTER, SPACE OR CLICK TO RACE", shot 1 di-capture ulang dan
dicek full-size.

Verifikasi ulang penuh: test real-input 11/11, playthrough P1 25,3
dtk, edge test 10/10 (FPS 60,1), audit Node CLEAN, repro flip tetap
beku di P1, main.ts e2e byte-identical (teks dossier 56.616 B).

## Dorongan visual buat menang (3 Des 10:10–10:16 WIB, atas perintah
user "harus juara")

Juri bandingin screenshot dua-dua — yang menangin entri itu seberapa
kuat satu frame-nya. Yang diubah (fisika/gameplay TIDAK disentuh):
- **Mobil 1,15x lebih besar** (drawCar di-scale; posisi + tabrakan
  tetap berbasis trek, bukan ukuran mobil). Di zoom satu sirkuit penuh,
  mobil 34 px itu bintik; sekarang nomornya kebaca dari jauh.
- **Speed lines** di belakang mobil yang di atas 280 px/s — kecepatan
  harus kelihatan di satu frame diam, bukan cuma saat gerak.
- **Pack dirapetin jadi balapan beneran:** shot play keempat mobilnya
  dalam ~70 px (sebelumnya tersebar 130 px, kebaca kayak time trial);
  shot duel jadi kereta nose-to-tail di tikungan terakhir. Percobaan
  pertama pack duel terlalu rapat — mobil numpuk jadi gumpalan yang
  nggak kebaca; diulang dengan jarak 0,016 lap per mobil sampai tiap
  mobil kebentuk sendiri (dicek full-size).
- **Percikan api** di belakang leader di shot duel (baru cium dinding)
  + skid mark di belakang leader juga.
- **Scenery infield ditambah** (blok kota 16→22, palem 26→34; tetap
  dijaga jauh dari trek oleh guard yang sama) + panel judul 0,92→0,88
  biar cahaya trek tembus.
- Keempat screenshot dicek full-size lagi setelah perubahan; shot 2
  (pack + speed lines + gedung) dan shot 3 (kereta tikungan terakhir)
  jauh lebih hidup dari sebelumnya.

Verifikasi ulang penuh: test real-input 11/11, playthrough P1 25,0
dtk, edge test 10/10, audit Node CLEAN, repro flip tetap beku di P1,
main.ts e2e byte-identical (teks dossier 58.710 B).

## Cek akhir serius (3 Des 10:55 WIB, atas pertanyaan user "serius udah siap?")

- **/tmp ke-wipe** (kemungkinan VM diganti ~10:55): semua skrip tes
  + server lokal mati. File game + screenshot di ~/workspace TIDAK
  kena apa-apa (home persisten). Driver tes DIBANGUN ULANG dari nol
  sebagai `~/workspace/makefun/racing-driver.mjs` (di luar work dir,
  jadi tidak ikut ke repo) dan server dinyalakan lagi.
- **Satu "gagal" di tes yang dibangun ulang ternyata artefak tes,
  bukan bug game:** gas ditahan 3 detik tanpa belok = mobil nabrak
  dinding tikungan pertama dan nempel di sana (26 km/h, tapi tetap
  jalan 725 px). Itu dinding yang bekerja, bukan gas yang rusak.
  Tes diperbaiki: gas diukur di trek lurus (1,5 detik) → 210 km/h.
- Verifikasi ulang penuh terhadap file saat ini: test real-input
  11/11, FPS 60,3, playthrough P1 26,5 dtk (lap 9,55 / 8,47 / 8,45),
  konsistensi cocok, 0 console error, main.ts e2e byte-identical,
  sha dossier cocok dengan keempat screenshot, vendor md5 cocok kit.

## Left for the parent (release session, NOT done here)

Create the public repo (after 03:00 WIB — already open), upload this
work, kit check, bundle with this builder session, submit. Do NOT
submit from this session.
