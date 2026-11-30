مشروع Laravel VR
مشروع بسيط باستخدام Laravel لتجربة الواقع الافتراضي (VR). الفكرة إنك تقدر تدير مشاريع → مشاهد → نقاط تفاعلية (Hotspots) → وسائط مثل الصور والفيديوهات وملفات 3D.
المتطلبات

PHP 8.3 + Composer

MySQL أو PostgreSQL

Node.js + NPM
# 1) استنساخ المشروع
git clone https://github.com/Solimansorks/Vr-site
cd Vr-site
unzip vr-site.zip
cd vr-site

# 2) تثبيت المكتبات
composer install
cp .env.example .env
php artisan key:generate

# 3) إعداد قاعدة البيانات داخل .env
php artisan migrate

# 4) تشغيل السيرفر
php artisan serve

# 5) تشغيل واجهة الفرونت (لو مستخدم Vite)
npm install
npm run dev
👨‍💻 المطور
تم تطوير هذا المشروع بالكامل بواسطة Mohamed Soliman باستخدام Laravel.
