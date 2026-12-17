CPU Süreç Zamanlayıcı Simülasyonu

Algoritma ve Programlama Dersi - Proje Ödevi

Tek çekirdekli bir işlemcide (CPU) süreçlerin hangi sırayla çalıştırılacağını simüle eden ve FCFS, Kesintisiz SJF ile Tur Tabanlı Round Robin (RR) algoritmalarını aynı girdi verisi üzerinde karşılaştıran C programıdır.

Grup Üyeleri

Mustafa Samet Fıstıkçıoğlu - 1260505063

Serhat Deyirmenci - 1260505009

Projenin Amacı ve Kısıtlamaları

Tek çekirdekli işlemci aynı anda yalnızca tek bir süreç çalıştırabilir. Bu projede gerçek bir işletim sistemi süreci oluşturmak yerine, zamanı bir saat sayacı ile ilerleterek üç temel zamanlama algoritması simüle edilmiştir.

Ödev yönergesine uygun olarak yalnızca stdio.h kütüphanesi kullanılmıştır. struct ve dinamik bellek (malloc / free) kullanılmamıştır. Tüm süreç bilgileri paralel diziler (pid[], gelis[], cpu[], bitis[], donus[], bekleme[], bitti[]) ile aynı indeks numarası (i) altında tutulmuştur.

Desteklenen Algoritmalar

FCFS (First Come First Served - İlk Gelen İlk Hizmet Alır): Süreçler geliş zamanına göre sıraya dizilir ve kesintisiz olarak bitene kadar çalıştırılır. Eşitlik durumunda süreç numarası (pid) küçük olan öne alınır.

SJF (Shortest Job First - Kesintisiz En Kısa İş Önce): İşlemci her boşaldığında o ana kadar gelmiş (gelis[i] <= saat) ve bitmemiş süreçler içinden CPU süresi en kısa olan seçilir. Eşitlikte geliş zamanı erken olan, o da eşitse pid numarası küçük olan seçilir.

Round Robin (Tur Tabanlı Zaman Dilimi): Süreçler P1'den Pn'ye sırayla dolaşılır ve her hazır süreç en fazla quantum süresi kadar çalıştırılır. Tam bir turda hiçbir süreç çalışmazsa (calisti == 0) saat en erken gelecek sürece atlar ve yeni tur P1'den başlar.

CPU Boşta Kalma Kuralı: O an hazır süreç yoksa saat, bitmemiş süreçlerin en erken geliş zamanına ilerletilir ve Gantt şemasına [BOS bas-son] şeklinde yazdırılır.

Fonksiyon Yapısı ve Görev Dağılımı

Mustafa Samet Fıstıkçıoğlu:

sifirla(n, bitti[]): Global sayaçları (baglam, son_surec, satir_blok) ve bitti[] dizisini sıfırlar.

fcfs(...): Orijinal dizileri bozmadan yardımcı sira[] dizisiyle süreçleri sıralar ve FCFS algoritmasını çalıştırır.

tablo_yazdir(...): Sonuç tablosunu P1-Pn sırasıyla, ortalamaları (%.2f) ve bağlam değişimi sayısını yazdırır.

Serhat Deyirmenci:

gantt_ekle(no, bas, son): [P1 0-5] veya [BOS 5-7] formatında Gantt bloğu basar; bağlam değişimini sayar ve satırda 6 blok dolunca alt satıra geçer.

ortalamalar(..., *ort_bek, *ort_don): Dönüş ve bekleme sürelerini hesaplar, ortalamaları pointer parametrelerle döndürür.

sjf(...): Hazır süreçler arasından CPU süresi en kısa olanı seçerek kesintisiz çalıştırır.

rr(..., quantum): Kalan süreleri takip ederek tur tabanlı Round Robin simülasyonunu yürütür.

Ortak Çalışma (Samet ve Serhat):

main(): Kullanıcıdan n, geliş/CPU süreleri ve quantum değerini bir kez okuyup 3 algoritmayı sırayla çağırır.

karsilastir(...): Ortalama bekleme sürelerini kıyaslar; eşitlikte FCFS -> SJF -> Round Robin önceliğiyle sonucu belirler.

Derleme ve Çalıştırma

Kodun bulunduğu klasörde terminal açarak aşağıdaki komutlarla derleyip çalıştırabilirsiniz:

gcc main.c -o zamanlayici
./zamanlayici


Windows CMD veya Dev-C++ kullanıyorsanız main.c dosyasını açıp doğrudan derle ve çalıştır diyebilirsiniz.

Örnek Çalışma ve Karşılaştırma

Girdi Verisi: n = 3, quantum = 2

P1: Geliş 0, CPU 5

P2: Geliş 1, CPU 3

P3: Geliş 2, CPU 1

Çıktı Sonuçları:

FCFS: Gantt şeması [P1 0-5] [P2 5-8] [P3 8-9], ortalama bekleme 3.33, ortalama dönüş 6.33, bağlam değişimi 2.

SJF (En Kısa Süre): Gantt şeması [P1 0-5] [P3 5-6] [P2 6-9], ortalama bekleme 2.67, ortalama dönüş 5.67, bağlam değişimi 2.

Round Robin: Gantt şeması [P1 0-2] [P2 2-4] [P3 4-5] [P1 5-7] [P2 7-8] [P1 8-9], ortalama bekleme 3.33, ortalama dönüş 6.33, bağlam değişimi 5.

Değerlendirme: Bu örnek veri setinde kısa süreli P3 sürecini öne alan SJF (2.67) en düşük ortalama bekleme ve dönüş süresini sağlamıştır. Round Robin ise quantum süresinden kaynaklanan kesintiler nedeniyle bağlam değişimi sayısını 5'e çıkarmıştır.

Kodda Kullanılan Temel C Kavramları

Global Değişkenler: Yalnızca birden fazla fonksiyonda ortak kullanılan sayaçlar (baglam, son_surec, satir_blok) global tanımlanmıştır. Her algoritma başında sifirla() çağrılarak eski değerlerin yeni sonuçları bozması önlenmiştir.

Pointer Parametreler: C dilinde return ile yalnızca tek değer döndürülebildiği için ortalamalar fonksiyonu hem ortalama bekleme hem de ortalama dönüş süresini pointer parametrelerle (*ort_bek, *ort_don) dışarı aktarmaktadır.

Dizilerin Fonksiyonlara Geçişi: Diziler fonksiyonlara başlangıç adresleriyle geçtiği için sifirla() ve ortalamalar() içindeki değişiklikler doğrudan asıl dizileri günceller.

static Lokal Değişken: gantt_ekle() içindeki toplam_blok değişkeninin kapsamı lokaldir ancak yaşam ömrü program kapanana kadar sürer ve değerini korur.
