# Gestión de inventario

Aplicación en Node.js y Express para registrar transacciones y consultar existencias por almacén. El repositorio reúne la lógica de la aplicación, los scripts SQL y las pruebas de dominio.

[Ver aplicación](https://gestiondeinventario.vercel.app) · [Más proyectos de Carlos Basora](https://portafoliocarlosbasora.vercel.app/es/projects)

## Guía del repositorio

| Si quieres revisar… | Empieza por… |
| --- | --- |
| La lógica de la aplicación | `src/` |
| Las reglas que cubren las pruebas | `tests/domain/` |
| La estructura y las operaciones de datos | `sql/` |
| Los recursos estáticos | `public/` |
| La configuración local | `.env.example` y `docker-compose.yml` |
| El despliegue | `Dockerfile` y `vercel.json` |

## Preparar una copia de desarrollo

Con Git, Node.js y npm instalados, descarga el proyecto e inspecciona los comandos disponibles.

```sh
git clone https://github.com/Basora01/gestiondeinventario.git
cd gestiondeinventario
npm run
```

Revisa las variables de `.env.example` y configura una base de datos de pruebas independiente. Instala las dependencias con `npm ci`. Usa `npm test` para ejecutar las pruebas con Jest, `npm run dev` para desarrollar con recarga automática o `npm start` para iniciar el servidor.

Antes de ejecutar scripts SQL, verifica que la conexión apunte a tu entorno de desarrollo. Mantén las credenciales y los datos reales fuera del repositorio.
