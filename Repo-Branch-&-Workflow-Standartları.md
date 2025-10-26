<html>
<body>
<!--StartFragment--><h2 data-start="482" data-end="492">🎯 Amaç</h2>
<p data-start="493" data-end="713">Proje ekibinin kod akışında tek bir standartta ilerlemesini sağlamak.<br data-start="562" data-end="565">
Tüm geliştiriciler aynı branching modeli, commit formatı ve PR süreci üzerinden çalışır.<br data-start="653" data-end="656">
Bu, hem sürüm takibini hem hata yönetimini kolaylaştırır.</p>
<hr data-start="715" data-end="718">
<h2 data-start="720" data-end="743">🧱 Repository Yapısı</h2>
<pre class="overflow-visible!" data-start="744" data-end="942"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>📦 sponge-stock-app/
 ├── backend/        → FastAPI backend
 ├── frontend/       → </span><span><span class="hljs-keyword">Next</span></span><span>.js frontend
 ├── docs/           → Teknik dökümanlar
 └── tests/          → Entegrasyon &amp; unit testler
</span></span></code></div></div></pre>
<blockquote data-start="944" data-end="1116">
<p data-start="946" data-end="1116">Her klasör kendi bağımsız README.md dosyasına sahip olmalıdır.<br data-start="1008" data-end="1011">
<code data-start="1013" data-end="1032">backend/README.md</code> içinde servis yapısı, <code data-start="1055" data-end="1075">frontend/README.md</code> içinde component hiyerarşisi tanımlanır.</p>
</blockquote>
<hr data-start="1118" data-end="1121">
<h2 data-start="1123" data-end="1146">🌳 Branch Stratejisi</h2>
<p data-start="1147" data-end="1223">Bu projede <strong data-start="1158" data-end="1170">Git Flow</strong> modelinin sadeleştirilmiş versiyonu kullanılacaktır.</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Branch Adı | Açıklama | Kimler Kullanabilir
-- | -- | --
main | Üretim (production) kodu. Sadece release merge edilir. | PM / Maintainer
develop | Geliştirme ortamı, tüm feature branch’ler buraya merge edilir. | Tüm dev’ler
feature/* | Yeni özellik geliştirme. | Geliştirici
fix/* | Hata düzeltme branch’i. | Geliştirici
hotfix/* | Canlı ortamda acil düzeltme. | PM / Senior Dev
docs/* | Dokümantasyon veya wiki güncellemeleri. | Documentation ekibi

</div></div>
<!--EndFragment-->
</body>
</html>


          +-------------+
          |   main      | ← release / hotfix merge
          +-------------+
                  ↑
                  |
          +-------------+
          |   develop   | ← feature merge
          +-------------+
           ↑     ↑     ↑
     +----------+----------+
     | feature/* | fix/*    |
     +----------------------+



