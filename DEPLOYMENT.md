# 🚀 Deployment en Vercel

## Configuración de Variables de Entorno en Vercel

Para que tu aplicación funcione correctamente en Vercel, necesitas configurar la variable de entorno que apunta a tu backend en Railway.

### Pasos para configurar en Vercel:

1. Ve a tu proyecto en [Vercel Dashboard](https://vercel.com/dashboard)
2. Selecciona tu proyecto
3. Ve a **Settings** → **Environment Variables**
4. Agrega la siguiente variable:

```
Name: VITE_API_URL
Value: https://backfarmacia-production.up.railway.app
```

5. Selecciona los entornos donde aplicará:
   - ✅ Production
   - ✅ Preview
   - ✅ Development (opcional)

6. Haz click en **Save**
7. Redeploy tu aplicación para que tome los cambios

---

## 📝 Desarrollo Local

Para desarrollo local, usa el archivo `.env.local`:

```bash
# .env.local
VITE_API_URL=http://localhost:4002
```

Este archivo ya está creado y configurado para desarrollo local.

---

## ✅ Verificación

Después del deployment, verifica que:

1. ✅ No hay errores de CORS en la consola del navegador
2. ✅ Las peticiones van a `https://backfarmacia-production.up.railway.app`
3. ✅ No hay referencias a `localhost` en producción

---

## 🔧 Comandos útiles

```bash
# Desarrollo local
npm run dev
# o
bun dev

# Build de producción (lo mismo que hace Vercel)
npm run build
# o
bun run build

# Preview del build
npm run preview
# o
bun preview
```

---

## 📦 Configuración de CORS en Railway (Backend)

Asegúrate de que tu backend en Railway tenga configurado CORS para permitir peticiones desde Vercel:

```java
// En tu configuración de Spring Boot (SecurityConfig o WebConfig)
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins(
                    "https://tu-app.vercel.app",  // Tu dominio de Vercel
                    "http://localhost:5173"        // Para desarrollo local
                )
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

---

## 🌐 Dominios

- **Frontend (Vercel)**: `https://tu-app.vercel.app`
- **Backend (Railway)**: `https://backfarmacia-production.up.railway.app`

---

## 📚 Recursos

- [Vite Environment Variables](https://vitejs.dev/guide/env-and-mode.html)
- [Vercel Environment Variables](https://vercel.com/docs/concepts/projects/environment-variables)
- [Railway Deployment](https://docs.railway.app/deploy/deployments)
