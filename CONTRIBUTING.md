# Cómo trabajamos en este repositorio

Proyecto final de **Aplicación de Sistemas Geo-Referenciados** · Grupo 712 · Universidad La Salle Bajío

---

## Reparto del trabajo

Cada integrante tiene una rama, un issue y un área del código de la que es responsable.
**Responsable** aquí significa dos cosas: que hace los commits de esa parte y que puede
explicarla sin consultar a nadie, porque es lo que va a preguntar el profesor
(«cualquier integrante puede ser cuestionado sobre cualquier parte del proyecto»).

| Integrante | Cuenta | Rama | Área | Archivos principales |
|---|---|---|---|---|
| Ángel David Onesto Frías | `SinckCode` | `onesto` | Infraestructura y despliegue | `backend/src/index.js`, `app.js`, `config/`, `data/seed.js`, despliegue en el servidor |
| Guillermo Hernández Pérez | `Guillermo045` | `Guillermo045` | Autenticación y seguridad | `services/auth.service.js`, `middlewares/auth.middleware.js`, `auth.validator.js`, `models/user.model.js`, `pages/LoginPage.jsx`, `RegisterPage.jsx`, `context/AuthContext.jsx` |
| Samuel Yoshua Guzmán Gutiérrez | `Seamed` | `Samuel` | Mapa, zonas y geometría | `components/MapCanvas.jsx`, `ZoneModal.jsx`, `models/site.model.js`, `zone.model.js`, `services/zones.service.js`, el filtro `$geoWithin` de `sites.service.js` |
| Giorgio Lissandro Téllez Barrón | `giorgiotebn03-art` | `Giorgio` | CRUD internos y relaciones | `services/categories.service.js`, `events.service.js`, `reviews.service.js`, sus modelos y validadores, `pages/CatalogPage.jsx` |
| Luis Fernando Maldonado Ramírez | `luisfi-dev` | `luisfi-dev` | Tabla, filtros y estadísticas | `components/SitesTable.jsx`, `FiltersBar.jsx`, `pages/StatsPage.jsx`, `getStats()` del service, `styles/global.css` |

> Si el equipo son cuatro y no cinco, el área de Luis Fernando se reparte entre
> Samuel (tabla y filtros) y Giorgio (estadísticas).

---

## Configurar git con tu identidad

**Esto hay que hacerlo una vez por persona, en tu propia máquina, antes del primer commit.**
Si no lo haces, tus commits van a salir a nombre de quien clonó el repo y no vas a aparecer
en el historial.

```bash
cd RutaViva

# Sustituye por TU línea de la tabla de abajo
git config user.name  "TU_LOGIN"
git config user.email "TU_ID+TU_LOGIN@users.noreply.github.com"

# Comprueba que quedó bien
git config user.name && git config user.email
```

Los correos `noreply` de cada cuenta:

| Cuenta | `user.name` | `user.email` |
|---|---|---|
| Ángel | `SinckCode` | `99137335+SinckCode@users.noreply.github.com` |
| Guillermo | `Guillermo045` | `150700594+Guillermo045@users.noreply.github.com` |
| Samuel | `Seamed` | `103855819+Seamed@users.noreply.github.com` |
| Giorgio | `giorgiotebn03-art` | `230295485+giorgiotebn03-art@users.noreply.github.com` |
| Luis Fernando | `luisfi-dev` | `81205298+luisfi-dev@users.noreply.github.com` |

El correo `noreply` sirve para que GitHub reconozca el commit como tuyo sin publicar tu
correo real. Tiene que ser exactamente `<ID>+<login>@users.noreply.github.com`; si te
equivocas en un dígito, el commit aparece como «autor desconocido».

---

## Flujo de trabajo

```bash
# 1. Clonar (una sola vez)
git clone https://github.com/SinckCode/RutaViva.git
cd RutaViva

# 2. Configurar tu identidad (ver arriba)

# 3. Cambiarte a tu rama
git switch TU_RAMA

# 4. Trabajar. Commits pequeños y en español:
git add backend/src/services/auth.service.js
git commit -m "auth: documentar el flujo de bcrypt en el registro"

# 5. Subir
git push origin TU_RAMA

# 6. Cuando tu parte esté lista, abrir un Pull Request hacia main
#    desde github.com, o con:
gh pr create --base main --head TU_RAMA --title "..." --body "..."
```

### Mensajes de commit

Formato: `área: qué se hizo`, en minúscula y en español.

```
auth: validar que el correo no esté repetido antes de insertar
mapa: cerrar el anillo del polígono antes de mandarlo al backend
catalogos: impedir borrar una categoría que tiene sitios
docs: explicar por qué el filtro de zona usa $geoWithin
```

Lo que no: `cambios`, `update`, `fix`, `asdf`.

---

## Antes de hacer push, revisa

- [ ] **No subes ningún `.env`.** Compruébalo con `git status` antes del `add`.
      El `.gitignore` los cubre, pero un `git add -f` se los salta.
- [ ] **No subes tokens ni contraseñas.** Ni en código, ni en comentarios, ni en
      capturas de pantalla.
- [ ] El backend arranca: `cd backend && npm run dev`.
- [ ] El frontend compila: `cd frontend && npm run build`.
- [ ] Si tocaste un modelo o un seed, corriste `npm run seed` y sigue funcionando.

---

## Puesta en marcha local

Está en el [`README.md`](README.md). Resumen:

```bash
cd backend  && npm install && cp .env.example .env && npm run seed && npm run dev
cd frontend && npm install && cp .env.example .env && npm run dev
```

Usuario de prueba: `profesor@rutaviva.mx` / `RutaViva2026`

---

## Dónde está documentado todo

| Documento | Qué contiene |
|---|---|
| [`README.md`](README.md) | Instalación, variables de entorno, arquitectura y la API completa |
| [`docs/GUIA-PROYECTO-FINAL.md`](docs/GUIA-PROYECTO-FINAL.md) | El desarrollo paso a paso, las decisiones y por qué se tomaron, las pruebas y el despliegue. **Es la lectura obligatoria antes de la defensa** |
| [`docs/diseno/DESIGN.md`](docs/diseno/DESIGN.md) | El sistema de diseño: paleta, tipografías, formas |
| [`docs/PROMPTS-STITCH.md`](docs/PROMPTS-STITCH.md) | Cómo se generaron los diseños |

Si te toca defender una parte que no escribiste, la sección 6 (backend) y la 7 (frontend)
de la guía explican cada decisión con su porqué. La sección 12 lista los diez problemas
que aparecieron durante el desarrollo y cómo se resolvieron: son las preguntas más
probables.
