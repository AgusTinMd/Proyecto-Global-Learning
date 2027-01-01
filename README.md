# Gestión de veterinaria

Trabajo grupal de 2022 (Global Learning): aplicación para gestionar los pacientes y veterinarios de
una veterinaria, con React en el frontend y Express + MongoDB en el backend.

## Funcionalidades

- Inicio de sesión con token JWT.
- Alta, listado, edición y baja de pacientes (mascota, dueño, diagnóstico y tratamiento).
- Alta, listado, edición y baja de veterinarios.

## Stack

- **Frontend:** React 17, React Router, Ant Design, React Bootstrap y Axios.
- **Backend:** Node.js, Express, Mongoose, Joi, bcrypt y JWT.

## Cómo correrlo

Requiere Node.js 20.6 o superior y MongoDB en `127.0.0.1:27017`.

**Backend** (`http://localhost:8080`):

```bash
cd project-veterinary-globallearning/Backend
npm ci
cp .env.example .env        # completar JWT_SECRET
node --env-file=.env index.js
```

**Primer usuario:** el alta también exige token. Con el backend corriendo, en otra terminal y desde
`Backend/`, este comando crea el usuario `demo` / `Demo12345`:

```bash
node --env-file=.env -e "const t=require('jsonwebtoken').sign({},process.env.JWT_SECRET,{expiresIn:'5m'});fetch('http://localhost:8080/veterinaryApi/users/newUser',{method:'POST',headers:{'content-type':'application/json',authorization:'Bearer '+t},body:JSON.stringify({userName:'demo',password:'Demo12345',dni:'30000000',mail:'demo@example.com',phone:'3810000000',licenseNumber:'12345'})}).then(r=>console.log(r.status))"
```

**Frontend** (`http://localhost:3000`):

```bash
cd project-veterinary-globallearning/Front
npm ci --legacy-peer-deps
npm start
```

## Limitaciones

Es un trabajo académico y no está pensado para producción. Además, las rutas de importación no
respetan mayúsculas y minúsculas en todos los casos, así que está verificado solo en Windows.

## Equipo

- Agustin Maidana Diaz
- Marcos Ramirez
- Santiago Sanchez Nieva
- Claudia Flores
