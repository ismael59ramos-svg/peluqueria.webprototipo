# VELURE · Barber Co.

Web de una barbería de barrio con reserva de cita online, panel de administración y recordatorios por WhatsApp. Diseño editorial claro (tinta / papel / burdeos) con tipografía *Fraunces* + *Manrope* + *JetBrains Mono*.

> Stack: **React 19 + Vite 7 + TypeScript + Tailwind CSS 4**. El build usa `vite-plugin-singlefile`, así que `npm run build` genera un único `dist/index.html` autocontenido (JS y CSS inlineados). Las fotos se sirven desde Pexels por URL y el favicon es un SVG en data-URI, por lo que el `index.html` resultante es totalmente portable.

---

## Estructura que importa

```
src/
├── App.tsx                  # composición de la web pública (hero, carta, galería,
│                            # voces, reservas, ubicación, cierre)
├── config.ts                # ⬅ TODOS los datos editables del salón
├── components/
│   ├── BookingCalendar.tsx  # reserva paso a paso (servicio → fecha → hora → datos)
│   ├── AdminPanel.tsx       # panel interno + recordatorios 48h + login
│   └── WhatsAppButton.tsx   # botón flotante / inline de WhatsApp
├── store.ts                 # persistencia en localStorage (citas + sesión admin)
├── types.ts                 # tipos, horarios, lista de servicios
└── utils/calendar.ts        # .ics / Google Calendar / mensajes de recordatorio
```

---

## Configura tus datos antes de publicar

Los datos que vienen de serie son de **demo**. Cámbialos en un solo sitio:

- **`src/config.ts`** → dirección real, `phoneDisplay` / `phoneRaw`, `whatsappNumber` (formato internacional **sin** `+` ni espacios, p. ej. `34600000000`), `email`, y `lat` / `lng` reales de tu local (afectan al mapa y al botón *Cómo llegar*).
- **`src/utils/calendar.ts`** → `OWNER_EMAIL` (a quién se invita al evento de Google Calendar).
- **`src/store.ts`** → `ADMIN_PASSWORD` (la contraseña del panel de administración; la de serie es `velure2024`).

---

## Desarrollo local

```bash
npm install
npm run dev      # servidor local
npm run build    # genera dist/index.html
npm run preview  # preview del build
```

---

## Publicar en Vercel (recomendado: desde GitHub)

Esta vía te da **deploy automático en cada `push` a `main`**.

1. Sube el proyecto a tu repo (si aún no está):

   ```bash
   git init
   git branch -M main
   git remote add origin https://github.com/ismael59ramos-svg/web_peluquer-a.git
   git add .
   git commit -m "VELURE Barber Co."
   git push -u origin main
   ```

   > Si el repo ya tenía un commit inicial (README, .gitignore de GitHub, etc.) y el `push` se rechaza, haz antes
   > `git pull origin main --allow-unrelated-histories` y resuelve conflictos, o clona el repo y copia los archivos del proyecto dentro.

2. Entra en [vercel.com](https://vercel.com) → *Sign in with GitHub* → **Add New Project** → importa `web_peluquer-a`.
3. Vercel detecta **Vite** automáticamente. Verifica (normalmente ya viene rellenado):
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. **Deploy**. Te da una URL `*.vercel.app`. A partir de ahí, cada push a `main` redeploya solo.
5. (Opcional) *Settings → Domains* para conectar tu dominio propio.

### Alternativa: Vercel CLI

```bash
npm i -g vercel
vercel login
vercel            # wizard de primera configuración
vercel --prod     # despliega a producción
```

---

## Nota sobre `vite-plugin-singlefile`

Con el plugin activo, todo el sitio vive en un único `index.html`, así que funciona en Vercel sin configurar assets. Si más adelante quisieras aprovechar el cacheo de Vercel por archivo (hashes en JS/CSS), se puede retirar el plugin de `vite.config.ts`; no es necesario para publicar.

---

## Panel de administración

Acceso desde el enlace *Acceso interno* del pie de página. Permite ver todas las citas, añadirlas a mano, cancelarlas, enviar recordatorios por WhatsApp a 48 h y consultar los pasos para automatizar esos recordatorios con Meta / Twilio (requiere backend).

---

Hecho con tijera y paciencia. ✂
