Welcome to the laravel-websockets-chat-demo wiki!

# ปัญหาที่พบในการติดตั้งโปรเจคต์ใหม่
+ หลังจากลง Jetstream แล้วไม่สามารถลง Laravel-websockets ได้ เนื่องจากมีปัญหาเกี่ยวกับ version ของ Guzzle ต้องแก้ใน composer.json ให้ใช้ "guzzlehttp/guzzle": "7.2" ลบไฟล์ composer.lock แล้ว run composer require beyondcode/laravel-websockets
