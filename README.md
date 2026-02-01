# Dimini - Mini Depozito İade Makinası

**Türkiye'nin İlk Mini Depozito Makinası** için landing page.

🌐 **Site:** https://dimini.com.tr

## Hakkında

Dimini, küçük marketler için tasarlanmış kompakt (50cm genişlik) depozito iade makinasıdır. %100 Türkiye'de üretilmektedir.

**Marka:** Dimsan A.Ş.

## Teknolojiler

- **Framework:** [Astro](https://astro.build/)
- **CSS:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Hosting:** [Cloudflare Pages](https://pages.cloudflare.com/)
- **Tasarım:** Vintage İtalyan teması

## Geliştirme

```bash
# Bağımlılıkları yükle
npm install

# Geliştirme sunucusunu başlat
npm run dev

# Production build
npm run build

# Build önizleme
npm run preview
```

## Proje Yapısı

```
/
├── public/
│   ├── logo.png          # Ana logo (Vespa)
│   ├── hero-video.mp4    # Hero video
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Product.astro
│   │   ├── Features.astro
│   │   ├── WhyDimini.astro
│   │   ├── MadeInTurkey.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
└── package.json
```

## Deploy

Site Cloudflare Pages üzerinde otomatik deploy edilmektedir.

```bash
# Manuel deploy
npm run build
npx wrangler pages deploy dist --project-name dimini
```

## Lisans

© 2024 Dimsan A.Ş. Tüm hakları saklıdır.
