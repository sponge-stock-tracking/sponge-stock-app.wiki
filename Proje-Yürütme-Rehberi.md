<html>
<body>
<!--StartFragment--><html><head></head><body><h1>✅ Proje Yürütme Rehberi</h1>
<p><em>Sponge Stock Tracking (sponge-stock-app)</em></p>
<p>Bu rehber, projeye yeni katılan ekip üyelerinin GitHub üzerinden iş takibini, dokümantasyon ve geliştirme süreçlerini nasıl yürüteceklerini adım adım açıklar.<br>
Amaç: <strong>Her ekip üyesi ne yapacağını ve nasıl yapacağını bilsin.</strong></p>
<hr>
<h2>🎯 Projenin Temeli</h2>
<p>Bu proje; sünger stoklarının yönetimi için geliştirilen <strong>FastAPI + PostgreSQL + Next.js</strong> tabanlı bir web uygulamasıdır.</p>
<p>Amaç yazılım geliştirmeden önce <strong>profesyonel proje yönetimi</strong> kültürünü öğrenmek.</p>
<p>Bu yüzden:</p>
<ul>
<li>
<p>Kod = sadece işin bir parçası ✅</p>
</li>
<li>
<p>Süreç yönetimi = asıl başarı ✅</p>
</li>
</ul>
<hr>
<h2>1️⃣ GitHub’a Katılım</h2>
<h3>Adımlar:</h3>
<ol>
<li>
<p>GitHub hesabı oluştur (<a href="https://github.com/">https://github.com</a>)</p>
</li>
<li>
<p>E-posta doğrulamasını yap</p>
</li>
<li>
<p>Project Manager (PM) tarafından organizasyona davet al</p>
</li>
<li>
<p>Daveti kabul et → Repolara erişim açılır</p>
</li>
</ol>
<p>Repo adresi:</p>
<pre><code>https://github.com/sponge-stock-tracking/sponge-stock-app
</code></pre>
<hr>
<h2>2️⃣ GitHub Yapısını Anlamak</h2>
<p>GitHub’da 4 temel alan kullanacağız:</p>

Alan | Açıklama
-- | --
Code | Proje kaynak kodları
Issues | Yapılacak işler, görev dağılımı
Projects (Kanban Board) | İş akışı takibi: Backlog → Done
Wiki | Tüm dokümantasyon (raporlar, diyagramlar, planlar)


<p>Bu tabloyu dolduran herkes proje içinde aktif çalışır.</p>
<hr>
<h1>🏁 Son Söz</h1>
<p>Bu proje sana şunları öğretecek:</p>
<p>✅ Proje planlama<br>
✅ GitHub ile iş takibi<br>
✅ Ekip içi koordinasyon<br>
✅ Kod standardı &amp; versiyon kontrol<br>
✅ Yazılım yaşam döngüsü</p>
<p>Kod bilmeyen bile 🎯<br>
<strong>Issue + Wiki üzerinden profesyonel katkı</strong> yapabilir.</p>
<hr>
<p><strong>→ PM tarafından her sprint başında görevler verilecektir.</strong><br>
<strong>→ Bu rehber tüm ekip tarafından mutlaka okunmalıdır.</strong></p>
<p>Hoş geldin!<br>
Hadi güzel bir yazılım geliştirip birlikte başarıyla teslim edelim 🚀</p></body></html><!--EndFragment-->
</body>
</html># ✅ Proje Yürütme Rehberi

*Sponge Stock Tracking (sponge-stock-app)*

Bu rehber, projeye yeni katılan ekip üyelerinin GitHub üzerinden iş takibini, dokümantasyon ve geliştirme süreçlerini nasıl yürüteceklerini adım adım açıklar.
Amaç: **Her ekip üyesi ne yapacağını ve nasıl yapacağını bilsin.**

---

## 🎯 Projenin Temeli

Bu proje; sünger stoklarının yönetimi için geliştirilen **FastAPI + PostgreSQL + Next.js** tabanlı bir web uygulamasıdır.

Amaç yazılım geliştirmeden önce **profesyonel proje yönetimi** kültürünü öğrenmek.

Bu yüzden:

* Kod = sadece işin bir parçası ✅
* Süreç yönetimi = asıl başarı ✅

---

## 1️⃣ GitHub’a Katılım

### Adımlar:

1. GitHub hesabı oluştur ([https://github.com/](https://github.com))
2. E-posta doğrulamasını yap
3. Project Manager (PM) tarafından organizasyona davet al
4. Daveti kabul et → Repolara erişim açılır

Repo adresi:

```
https://github.com/sponge-stock-tracking/sponge-stock-app
```

---

## 2️⃣ GitHub Yapısını Anlamak

GitHub’da 4 temel alan kullanacağız:

| Alan                        | Açıklama                                           |
| --------------------------- | -------------------------------------------------- |
| **Code**                    | Proje kaynak kodları                               |
| **Issues**                  | Yapılacak işler, görev dağılımı                    |
| **Projects (Kanban Board)** | İş akışı takibi: Backlog → Done                    |
| **Wiki**                    | Tüm dokümantasyon (raporlar, diyagramlar, planlar) |

Her ekip üyesi bu dört alanla çalışacak.

---

## 3️⃣ Takım Rolleri

| Rol                 | Sorumluluk                        |
| ------------------- | --------------------------------- |
| PM / Tech Lead      | Planlama, kontrol, kod rehberliği |
| Backend Developer   | FastAPI geliştirme                |
| Frontend Developer  | Next.js UI geliştirme             |
| Database Designer   | ERD ve veri modeli                |
| QA Tester           | Test planı ve kalite kontrol      |
| Business Analyst    | Gereksinim analizi, Use Case      |
| Documentation Owner | Wiki ve rapor düzenleme           |

📌 Her Issue **tek bir kişinin** sahipliğinde olur.

---

## 4️⃣ Bir Görev (Issue) Nasıl Yönetilir?

Bu proje **task odaklı** ilerler.
Yapacağınız her iş **bir Issue ile temsil edilir**.

**Adım adım süreç:**

1️⃣ Sana atanmış Issue’yu aç
2️⃣ Issue sağ panelinden:

* **Assignee** → Kendini ekle
* **Project** → Project Board’a dahil et
* **Milestone** → Sprint 0/1/2 seç
  3️⃣ Kanban Board’da **To Do** sütununa taşı
  4️⃣ Görevi yap → Wiki düzenle / Kod yaz
  5️⃣ Issue altına **kanıt** yaz:

```
✅ Görev tamamlandı.
Wiki Bağlantısı: https://github.com/....
Kabul kriterleri karşılandı.
```

6️⃣ Issue’yu **Closed** yap → Kart **Done** sütununa geçer

📌 Kanıt bırakmayan iş **yapılmamış sayılır**
(akademik değerlendirme için çok önemli)

---

## 5️⃣ Wiki Kullanımı (Dokümantasyon)

Wiki = Projenin beyni 🧠
Tüm raporlar → Wiki’de saklanır

Yeni sayfa eklemek için:

1. Wiki → New Page
2. Başlık yaz (örn: Gereksinim Yönetimi)
3. İçeriği Markdown ile yaz
4. Save
5. Linki Issue’ya yorum olarak ekle

📌 Sprint sonunda hoca **Wiki ekran görüntüleri** ister.

---

## 6️⃣ Kod Geliştirme Nasıl Yapılır?

Kod işi Sprint 1 ile başlar.

Branch kuralları:

```
main → sadece PM merge eder
dev → Sprint geliştirme dalı
feature/şu-iş → her Issue için ayrı dal
```

Komut akışı:

```bash
git checkout dev
git pull

git checkout -b feature/stok-girisi-formu
# geliştirme

git add .
git commit -m "stok girişi API tamamlandı (Fixes #12)"

git push origin feature/stok-girisi-formu
```

Sonra **Pull Request (PR)** aç:

* Base: `dev`
* Compare: `feature/...`
* Açıklamada ilgili Issue’yu yaz: **Fixes #12**

PM onaylayınca:

* PR merge edilir
* Issue otomatik kapanır ✅

---

## 7️⃣ Sprint Döngüsü (Zaman Yönetimi)

Her sprint 2 hafta sürer:

| Süreç             | Açıklama                                 |
| ----------------- | ---------------------------------------- |
| **Planning**      | Ne yapıyoruz? (Milestone + Issue seçimi) |
| **Development**   | Kod + Wiki güncellemesi                  |
| **Review**        | PM kontrol eder, Done’a taşır            |
| **Retrospective** | Ders çıkarma (ekran görüntüsü alınır)    |

---

## 8️⃣ İlerleme Nasıl Raporlanır?

* Sprint sonlarında
* “Done” kartlarının görüntüsü alınır
* Wiki güncelleme linkleri derlenir
* PDF veya Wiki üzerinden teslim edilir

Teslim Kanıtları:
✅ Sprint Board screenshot
✅ Wiki screenshot
✅ Done Issue listesi
✅ Milestone % ilerleme

---

## 9️⃣ Ekip İçi İletişim

Konuşma → Discord / WhatsApp olabilir
Ancak tüm **resmi bilgi ve kararlar Issue + Wiki’de** tutulur.

> Yazılı olmayan iş, yazılım mühendisliğinde **yoktur**.

---

## 🔟 Yeni Takım Üyesi için 1 Dakika Checklist ✅

| Kontrol                          | Durum |
| -------------------------------- | ----- |
| GitHub hesabını oluştur          | ⬜     |
| Organizasyona katıl              | ⬜     |
| Repo’ya eriş                     | ⬜     |
| Sana atanmış Issue’yu bul        | ⬜     |
| Issue → To Do → In Progress taşı | ⬜     |
| Görevi tamamla → kanıt → Close   | ⬜     |

Bu tabloyu dolduran herkes proje içinde aktif çalışır.

---

# 🏁 Son Söz

Bu proje sana şunları öğretecek:

✅ Proje planlama
✅ GitHub ile iş takibi
✅ Ekip içi koordinasyon
✅ Kod standardı & versiyon kontrol
✅ Yazılım yaşam döngüsü

Kod bilmeyen bile 🎯
**Issue + Wiki üzerinden profesyonel katkı** yapabilir.

---

**→ PM tarafından her sprint başında görevler verilecektir.**
**→ Bu rehber tüm ekip tarafından mutlaka okunmalıdır.**

Hoş geldin!
Hadi güzel bir yazılım geliştirip birlikte başarıyla teslim edelim 🚀