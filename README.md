# Redouane Shoes — صفحة التعريف والاتصال

مشروع Static Website جاهز للنشر على **Cloudflare Pages** أو أي استضافة ثابتة أخرى، مصمم ليكون رابطاً واحداً في الـ QR Code المطبوع على الأكياس والبطاقات التجارية.

## هيكل المشروع
```text
redouane-shoes/
├── index.html
├── assets/
│   ├── logo.png
│   └── favicon.png
└── README.md
```

## خطوات النشر على GitHub ثم Cloudflare Pages
1. أنشئ مستودعاً (Repository) جديداً على GitHub باسم `redouane-shoes`.
2. ارفع محتويات هذا المجلد (`index.html` و`assets/` و`README.md`) إلى المستودع.
3. ادخل إلى لوحة تحكم **Cloudflare Pages** واختر **Create a project > Connect to Git**.
4. اربط المستودع `redouane-shoes`.
5. في إعدادات البناء (Build Settings):
   - **Framework preset:** None
   - **Build command:** اتركه فارغاً
   - **Build output directory:** `/`
6. اضغط **Save and Deploy**. سيعمل الموقع مباشرة برابط مجاني وآمن (HTTPS).
