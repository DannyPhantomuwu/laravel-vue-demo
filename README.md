# Demo: Laravel + Vue.js — Contador

Proyecto de evidencia que muestra la integración de Vue.js dentro de Laravel usando Vite.

## Estructura relevante
- `resources/js/components/Counter.vue` — Componente Vue del contador.
- `resources/js/app.js` — Punto de entrada que monta la app Vue.
- `resources/views/welcome.blade.php` — Vista Blade que carga los assets con `@vite`.
- `vite.config.js` — Configuración de Vite con el plugin de Vue.
- `routes/web.php` — Ruta que sirve la vista.

## Cómo ejecutarlo (en un entorno con PHP y Composer)
```bash
composer create-project laravel/laravel demo
cd demo
# copiar aquí los archivos de resources/, routes/ y vite.config.js de este proyecto
npm install vue @vitejs/plugin-vue
npm run dev
php artisan serve
```
