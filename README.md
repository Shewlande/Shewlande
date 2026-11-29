<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=25&duration=3200&pause=1000&color=E2E8F0&center=true&vCenter=true&width=760&lines=shewlande+%2F%2F+Ring+0+Architect;Bare-Metal+x86_64+Microkernel+Engineering;EEG+Brain-Computer+Interfaces+%26+Telemetry;Silence+at+the+Surface%2C+Control+at+the+Silicon" alt="Typing SVG" />

<p align="center">
  <code>0x00</code> • <code>C / x86_64 Assembly</code> • <code>BCI & Signal Processing</code> • <code>Linux Internals</code>
</p>

</div>

---

### `0x00` // Manifesto

> *"High-level abstractions are a luxury; real control begins at the silicon."*

Modern yazılım dünyasının katmanlı soyutlamalarından uzaklaşıp, doğrudan donanımla konuşan sistemler inşa ediyorum. Sıfırdan **x86_64 mikroçekirdek (microkernel)** mimarileri tasarlamaktan, **EEG beyin dalgalarıyla** insan-makine arayüzleri geliştirmeye; kısıtlı donanımları termal ve çekirdek (kernel) seviyesinde optimize etmekten giyilebilir sensör ağlarına kadar uçtan uca sistem mühendisliği üzerine çalışıyorum.

---

### `0x01` // Çekirdek Uzmanlık & Mimari Yığın

| Katman | Teknolojiler & Araçlar | Odak Alanı |
| :--- | :--- | :--- |
| **Bare-Metal & OSDev** | `C (Freestanding)`, `x86_64 Assembly (NASM)`, `GNU LD`, `GRUB`, `QEMU` | Long Mode, Higher-Half Kernel (`0xFFFFFFFF80100000`), Sayfalama (Paging), Kesme Yönetimi (IDT/GDT), Bellek Ayırıcılar |
| **Donanım & BCI** | `EEG Signal Processing`, `Wear OS`, `Android SDK`, `Sensor Fusion` | Beyin-Bilgisayar Arayüzleri (BCI), İvmeölçer/Jiroskop tabanlı jest kontrol sistemleri |
| **Sistem & Güvenlik** | `Linux Kernel Modules`, `Kali / Linux Mint`, `DoH`, `Hardware Fault Analysis` | `/dev/kmsg` enjeksiyonu, CPU governor & ZRAM optimizasyonu, düşük seviye bellek ve donanım güvenliği |
| **Düşük Seviye Araçlar** | `Cross-Compiler Toolchains (x86_64-elf)`, `GDB`, `Objdump`, `Make`, `Git` | Sıfırdan derleyici zinciri (Binutils & GCC) inşası ve bare-metal hata ayıklama |

---

### `0x02` // Öne Çıkan Mühendislik Projeleri

#### 1. `x86_64-microkernel` — Sıfırdan Bare-Metal İşletim Sistemi Çekirdeği
* **Mimari:** Standart kütüphane (`libc`) bağımlılığı olmayan, tamamen *freestanding* C ve NASM Assembly ile yazılmış hibrit/mikroçekirdek tasarımı.
* **Teknik Detaylar:** 1 MiB fiziksel adresten yüklenip Higher-Half sanal bellek haritasına geçiş, `x86_64-elf` cross-compiler altyapısı, özel bellek yönetimi (PMM/VMM) ve QEMU (`-cpu core2duo` TCG) üzerinde donanım emülasyonu.

#### 2. `neuro-cursor-bci` — EEG Tabanlı Beyin-Bilgisayar Arayüzü
* **Mimari:** Ham EEG beyin dalgası sinyallerini işleyerek gerçek zamanlı imleç kontrolü sağlayan donanım-yazılım köprüsü.
* **Teknik Detaylar:** Sinyal filtreleme, gürültü azaltma ve nöral tetikleyicilerin düşük gecikmeli işletim sistemi girdilerine dönüştürülmesi.

#### 3. `wear-gesture-bridge` — Wear OS & Android Çift Modüllü Jest Kontrol Sistemi
* **Mimari:** Samsung Galaxy Watch 6 üzerindeki hareket sensörlerini kullanarak akıllı telefon arayüzünü uzaktan ve temassız yöneten dağıtık mimari.
* **Teknik Detaylar:** Düşük gecikmeli Bluetooth/veri iletim protokolü, sensör füzyonu ve arka plan servis optimizasyonu.

---

### `0x03` // Sistem Telemetrisi & Aktivite

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=shewlande&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=E2E8F0&icon_color=F43F5E&text_color=94A3B8" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shewlande&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=E2E8F0&text_color=94A3B8" />

</div>

---

<div align="center">
  <sub><code>0xDEADBEEF</code> • Built from scratch without external dependencies.</sub>
</div>
