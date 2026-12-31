# Ai Homes

Ev elanları saytı. Bakıda və regionlarda mənzil, həyət və bağ evlərinin elanlarını göstərən çoxsəhifəli veb layihə. Layihə öyrənmə məqsədilə hazırlanır və mərhələ-mərhələ böyüyəcək: statik HTML/CSS ilə başlayıb JavaScript, React və backend (CRUD, giriş) ilə tam tətbiqə çevriləcək.

> Bütün elan məlumatları (qiymət, ünvan, əlaqə) uydurmadır.

## Canlı demo

GitHub Pages-də yayımlandıqdan sonra link bura əlavə olunacaq.
https://huseynovaa865.github.io/ai_homes/

## Hazırkı vəziyyət (Mərhələ 1: HTML/CSS)

- [x] Sticky header (loqo, naviqasiya, "Elan +" düyməsi)
- [x] Hero bölməsi və axtarış paneli (şəhər, ev tipi, qiymət, otaq sayı)
- [x] Elan kartları (CSS Grid, responsive)
- [x] Ətraflı səhifənin skeleti (`listing.html`)
- [ ] Ətraflı səhifənin CSS-i
- [ ] Footer
- [ ] Elan əlavə etmə səhifəsi (`add.html`)

Qeyd: axtarış paneli hələ işləmir, JavaScript ilə yanvarda əlavə olunacaq.

## Texnologiyalar

- Semantik HTML5
- CSS3: Flexbox, Grid, CSS variables, media queries, `position: sticky`
- Git və GitHub (branch, merge, Pull Request)
- Google Fonts (Poppins), Material Symbols

## Qovluq quruluşu

```
home-listings/
├── index.html
├── listing.html
├── style.css
├── assets/
│   └── images/
└── README.md
```

## Necə işə salmaq olar

Repo-nu klonla və `index.html` faylını brauzerdə aç. VS Code istifadə edirsənsə, Live Server extension-ı ilə açmaq rahatdır.

```
git clone https://github.com/istifadəçi-adın/home-listings.git
```

## Yol xəritəsi

| Mərhələ | Vaxt | Nələr əlavə olunacaq |
| --- | --- | --- |
| 1 | Dekabr 2026 | HTML/CSS: ana səhifə, elan kartları, ətraflı səhifə |
| 2 | Yanvar 2027 | JavaScript: elanlar massivdən göstərilir, işləyən filtr, `listing.html?id=` ilə ətraflı səhifə, seçilmişlər (`localStorage`) |
| 3 | Fevral 2027 | React: komponentlər, Router, form state-i |
| 4 | Mart 2027 | Tailwind CSS və TypeScript |
| 5 | Aprel 2027 | Node.js, Express, MongoDB: elan əlavə etmə, redaktə, silmə (CRUD), JWT ilə giriş |
| 6 | May 2027 | Tam fullstack versiya və deploy |