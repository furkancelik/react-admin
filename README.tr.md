# react-admin

[English](README.md) · **Türkçe**

GraphQL API'm için React yönetim paneli (2020): yöneticiler, içerikler ve dosya yöneticisi; Apollo Client ve React Bootstrap ile.

> **Durum:** Arşivlendi. 2020 tarihli başlangıç şablonu; kayıt için duruyor, artık geliştirilmiyor.

Nisan 2020'de [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb)'nin yönetim arayüzü olarak yazdım; iki repo aynı gece açıldı. [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1)'e göre AdminLTE ve jQuery'yi bırakıp React Bootstrap üzerine kendi SCSS temamı yazdım; arayüz durumunu (flash mesajlar, tema) ayrı bir store yerine Apollo'nun yerel önbelleğinde tuttum. Arayüz Türkçe, uygulama `/admin` yolu altında çalışıyor.

## Özellikler
- `localStorage`'da tutulan JWT ile giriş; oturum `me` sorgusuyla kontrol ediliyor.
- Yöneticiler: sütun filtreli, sıralanabilir ve sayfalı liste, ekleme, düzenleme (şifre isteğe bağlı), detay ve iyimser (optimistic) güncellemeli silme.
- İçerikler: başlık, zengin metin (CKEditor 4) ve dosya yöneticisinden seçilen bir görsel ile bir belge.
- Dosya yöneticisi: breadcrumb'lı klasör gezintisi, GraphQL üzerinden çoklu dosya yükleme (`apollo-upload-client`), yeni klasör, yeniden adlandırma, silme, ada göre arama, görsel önizleme ve iskelet (skeleton) yükleme ekranı.
- Dosya yöneticisi formlarda pencere olarak ve CKEditor'ın dosya tarayıcısı olarak da açılıyor (`/admin/file-manager`).
- Apollo yerel durumunda (`@client`) tutulan koyu / açık tema anahtarı ve flash mesajlar.
- Sabit örnek sayılar gösteren istatistik kutulu pano.

## Kullanılan teknolojiler
- React 16.13, react-scripts 3.4
- Apollo Client 2.6 (`apollo-client`, `@apollo/react-hooks` 3.1, `apollo-link-context`, `apollo-upload-client` 13), graphql 14
- React Bootstrap 1.0, Bootstrap 4.4, Sass (`node-sass` 4.13)
- react-table 7, ckeditor4-react 1.1, react-moment, react-content-loader, react-toggle, Font Awesome 5

## Proje yapısı
```text
src/
  store/
    index.js        # Apollo Client: kimlik linki, yükleme linki, yerel resolver'lar
    Queries/        # yöneticiler, içerikler ve dosya yöneticisi için GraphQL belgeleri
    Fragment/       # ortak User / Post fragment'ları
    FlashMessage/   # yerel durumda flash mesajlar
    Theme/          # yerel durumda koyu / açık tema
  pages/            # Dashboard, Login, Users, Posts, FileManager, NoMatch
    Users/index.js  # modül sabitleri: route, sorgular, sayfa başlıkları
  components/       # Layout, FileManager (+ seçim penceresi), InfoBox, MenuItem, Loader
  include/          # CKEditor, react-table ve moment sarmalayıcıları
  thema/style.scss  # koyu ve açık tema
```

## Yerelde çalıştırma
Önce [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb)'yi çalıştır; bu uygulama ona `http://localhost:4000/graphql` adresinden bağlanıyor (`src/config.js`). Sonra:
```bash
yarn install
yarn start
```
`http://localhost:3000/admin` adresini aç ve API'deki bir kullanıcıyla giriş yap (örneğin API'nin `yarn seed` komutunun oluşturduğu kullanıcı).

> 2020'de React 16.13 ve Create React App 3.4 için yazıldı; `node-sass` 4.13 güncel Node sürümlerinde derlenmiyor, bugün çalıştırmak için güncelleme gerekir.

## Mimari ailesi

2018-2020 arasında siteleri bir GraphQL API + React yönetim paneli mimarisi üzerine kurdum ve bu mimariyi sürekli geliştirdim. GitHub'a giren sürümler şunlar:

| Yıl | Repo | Rol | Öne çıkan teknoloji |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Yönetim paneli (CMS başlangıcı) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API başlangıç şablonu | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Yönetim paneli | AdminLTE 3, Apollo Client hooks, JWT ile giriş |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Deneme | MongoDB sürücüsü, DataLoader, N+1 sorgu sayımı |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, şema birleştirme |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, dosya yükleme |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Yönetim paneli | Apollo Client, React Bootstrap, dosya yöneticisi |

`react-admin` ailenin son yönetim paneli ve `graphql-api-mongodb`'nin ön yüzü: gönderdiği her sorgu, mutation ve dosya yöneticisi işlemi o API'nin şemasıyla birebir eşleşiyor. `react-admin-v0.1`'den gelişti.
