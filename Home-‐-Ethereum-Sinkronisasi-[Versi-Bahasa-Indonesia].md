# Ringkasan

Sinkronisasi node Ethereum sebagian besar bergantung pada IOPS, I/O Per Second. SSD murah akan mengalami kesulitan, dan beberapa tidak dapat disinkronkan sama sekali.

Dokumen ini bertujuan untuk memotret beberapa model yang diketahui baik dan buruk.

Untuk ukuran, 2TB direkomendasikan mulai pertengahan tahun 2022. 1TB dapat berfungsi untuk saat ini tetapi [semakin ketat](https://Gist.github.com/yorickdowne/e4b271e1cbe8c8873884e08705084362).

Tingkat tinggi, QLC dan DRAMless jauh lebih lambat dibandingkan SSD "mainstream".

Dari segi IOPS, kemungkinan besar Geth, lalu Besu, lalu Nethermind dalam urutan persyaratan IOPS. Saya tidak begitu yakin di mana posisi Erigon saat ini.

Selain model SSD yang lambat, berikut hal-hal yang dapat memperlambat IOPS:
- Panas. Periksa dengan `smartctl -x`; suhu SSD harus di bawah 50C agar tidak melambat.
- TRIM tidak diizinkan. Hal ini dapat terjadi pada beberapa [pengontrol RAID perangkat keras](https://Gist.github.com/yorickdowne/fd36009c19fdbee0337bffc0d5ad8284), serta pada macOS dengan [SSD non-Apple](https://www.lifewire.com/enable -trim-untuk-ssd-di-os-x-yosemite-2260789)
- Pada SATA, pengontrol di UEFI/BIOS disetel ke selain [AHCI](https://www.addictivetips.com/windows-tips/enable-ahci-bios/). Setel ke AHCI untuk kinerja yang baik.

Jika Anda belum melakukannya, lakukan [matikan atime](https://opensource.com/article/20/6/linux-noatime) pada volume DB Anda, ini akan meningkatkan masa pakai SSD dan sedikit mempercepatnya .

Daftar drive diurutkan berdasarkan antarmuka dan menurut abjad berdasarkan nama vendor, bukan berdasarkan preferensi. Daftar ini tidak lengkap sama sekali. @mwpastore menautkan [spreadsheet yang dapat difilter](https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit#gid=0) di komentar yang memiliki variasi drive dan karakteristiknya yang jauh lebih banyak.

# Yang baik

Model drive "Mainstream" dan "Performa" yang dapat menyinkronkan klien lapisan eksekusi mainnet dalam jangka waktu yang wajar. Gunakan M.2 NVMe jika mesin Anda mendukungnya.

Perhatikan bahwa dalam beberapa kasus, drive PCIe 4 "Performa" yang lebih lama dapat dibeli dengan harga lebih rendah daripada drive PCIe 3 "Mainstream" - belilah.

- Sering dijual: Samsung 970 EVO Plus, SK Hynix P31 Gold
- TBW lebih tinggi dari kebanyakan: Seagate Firecuda 530, WD Red SN700
- Penarikan daya terendah: SK Hynix P31 Gold - pilihan tepat untuk Rock5 B dan perangkat berdaya rendah lainnya

Kami telah mulai melakukan crowdsourcing untuk beberapa nomor IOPS. Jika Anda ingin ikut bersenang-senang, jalankan `fio --randrepeat=1 --ioengine=libaio --direct=1 --gtod_reduce=1 --name=test --filename=test --bs=4k --io depth= 64 --size=150G --readwrite=randrw --rwmixread=75` dan beri kami IOPS baca dan tulis. Jangan lupa untuk `rm test` setelahnya.

## Perangkat keras

M.2 NVMe "Arus Utama" - TLC, DRAM, PCIe 3
-AdaData XPG Gammix S11/SX8200 Pro. [Beberapa revisi perangkat keras](https://www.tomshardware.com/news/adata-switches-nand-on-sx8200-pro-ssd- Performance-impacted). Ini lebih lambat dari beberapa drive QLC. 68k/22k r/w IOPS
- Ada Data XPG Gammix S50 Lite
- HP EX950
- Mushkin Pilot-E
- Samsung 970 EVO Plus 2TB, [pra-pengerjaan ulang](https://www.tomshardware.com/news/samsung-is-swapping-ssd-parts-too) (firmware 2B2QEXM7). 140k/46k r/w IOPS
- Samsung 970 EVO Plus 2TB, [pasca pengerjaan ulang](https://www.tomshardware.com/news/samsung-is-swapping-ssd-parts-too) (firmware 3B2QEXM7 atau 4B2QEXM7). Dalam pengujian, sinkronisasi ini sama cepatnya dengan drive pra-pengerjaan ulang
-SK Hynix P31 Emas
- WD Hitam SN750 (tetapi bukan SN750 SE)
- WD Merah SN700

2,5" SATA "Utama" - TLC, DRAM
- MX500 SATA yang penting, IOPS 46k/15k r/w
-Samsung 860 EVO SATA
-Samsung 870 EVO SATA, IOPS 63k/20k r/w
- WD Biru 3D NAND SATA

Sebutan Pi4 yang terhormat:

- Samsung T5 USB - berfungsi tetapi lambat, hindari jika memungkinkan dan gunakan M.2 NVMe sebagai gantinya, dengan [Rock5 B](https://ameridroid.com/products/rock5-model-b) atau [CM4] (https://thepihut.com/products/pci-e-to-m-2-adapter-for-raspberry-pi-cm4-io-board). Untuk memperjelas: Jika Anda tetap menggunakan Pi4, maka adaptor T5 USB atau USB M.2 NVMe kira-kira memiliki kinerja yang sama. Pilih salah satu. Mungkin pertimbangkan untuk menggunakan NVMe dan adaptor USB sehingga Anda dapat meningkatkan ke Rock5 B di masa mendatang.

M.2 NVMe "Kinerja" - TLC, DRAM, PCIe 4 atau 5
- ADATA XPG Gammix S70
- Corsair Force MP600 Pro (tetapi bukan XT)
- P5 Plus Penting
-Kingston KC2000/KC3000/Kemarahan Renegade
- Pusaran Garis Merah Mushkin
- Sabrent Roket 4 Plus
- Samsung 980 Pro (**bukan** 980) - [pembaruan firmware](https://www.tomshardware.com/news/samsung-980-pro-ssd-failures-firmware-update) ke 5B2QGXA7 diperlukan untuk jaga agar tidak mati, jika firmwarenya 3B2QGXA7. Boot Linux Samsung agak rusak, Anda mungkin ingin mem-flash [dari Linux Anda sendiri](https://blog.quindorian.org/2021/05/firmware-update-samsung-ssd-in-linux.html/).
- Samsung 990 Pro - ada laporan 990 Pro [kesehatan menurun dengan cepat](https://www.tomshardware.com/news/samsung-990-pro-health-dropping-fast). [Pembaruan firmware](https://www.tomshardware.com/news/samsung-990-pro-firmware-update-released-ssd-health) ke 1B2QJXD7 dimaksudkan untuk menghentikan degradasi yang cepat, namun tidak akan membalikkan apa pun itu terjadi pada firmware sebelumnya.
- Seagate Firecuda 530, IOPS 428k/143k r/w
-SK Hynix P41 Platinum / Solidigm P44 Pro
- WD Hitam SN850
- WD Hitam SN850X, IOPS 101k/33k r/w

Drive SSD pusat data juga akan berfungsi dengan baik.

## Awan

- Layanan baremetal/server khusus apa pun
- AWS i3en.2xlarge
- AWS gp3 dengan >=10k IOPS disediakan dan m6i/a.xlarge

# Keburukan

Model drive "Anggaran" ini dilaporkan terlalu lambat untuk menyinkronkan (semua) klien lapisan eksekusi mainnet.

## Perangkat keras

- AData S40G/SX8100 4TB, QLC - model 2TB adalah TLC dan *seharusnya* baik-baik saja; 4TB dilaporkan terlalu lambat
- P1 Penting, QLC - pengguna melaporkan tidak dapat menyinkronkan Nethermind
- P2 dan P3 (Plus) penting, QLC dan DRAMless - pengguna melaporkan tidak dapat menyinkronkan Nethermind
- Kingston NV1 - [mungkin](https://www.techpowerup.com/290339/psa-kingston-nv1-ssd-comes-with-a-hardware-spec-lottery-tlc-or-qlc-smi-or- phison) QLC dan DRAMless sehingga terlalu lambat pada 2TB, tetapi bisa berupa "apa saja" karena Kingston tidak menjamin komponen tertentu.
- Kingston NV2 - seperti NV1 tidak ada komponen yang dijamin
- WD Green SN350, QLC dan Tanpa DRAM
- Segala sesuatu baik QLC dan DRAMless kemungkinan besar tidak akan dapat disinkronkan sama sekali atau tidak dapat secara konsisten mengikuti "chain head"
- SATA BX500 yang penting, SATA HP S650, mungkin sebagian besar drive anggaran SATA
- Samsung 980, DRAMless - tidak yakin, ini mungkin termasuk dalam "Jelek". Jika Anda memilikinya dan dapat memastikannya, silakan datang ke [ethstaker Discord](https://discord.io/ethstaker).
- Samsung T7 USB, bahkan dengan firmware saat ini

## Awan

- SSD Contabo
- Server VPS Netcup - kabarnya dapat menyinkronkan Geth tetapi tidak dengan Nethermind

# Jelek

Model penggerak "anggaran" yang kabarnya dapat menyinkronkan klien lapisan eksekusi mainnet, jika lambat.

Perhatikan bahwa drive QLC biasanya memiliki TBW yang jauh lebih rendah daripada TLC, dan akan gagal lebih awal.

## Perangkat keras

- Corsair MP400, QLC
- NAND 3D Profesional Pedalaman, QLC
-Intel 660p, QLC. Ini lebih cepat daripada beberapa drive "mainstream". 98k/33k r/w IOPS
-Seagata Barracuda Q5, QLC
- WD Black SN770, Tanpa DRAM
-Samsung 870 QVO SATA, QLC

## Awan

- Contabo NVMe - cukup cepat tetapi tidak cukup ruang. 800 GiB tidak cukup.
- Server RS ​​Netcup. Dilaporkan cukup cepat untuk menyinkronkan Nethermind atau Geth; masih belum ada setan kecepatan.