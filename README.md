# learn-git

Repositorio de práctica para aprender el flujo de trabajo con Git y ramas.

## config.yaml

Cada alumno debe añadir **solo su propio nombre y email** en la lista `alumnos`.

Ejemplo:

```yaml
alumnos:
  - nombre: Alvaro Mateos
    email: 9508153@alumnos.ufv.es
```

## Flujo de trabajo

1. Clonar el repositorio: `git clone https://github.com/fisicaentorno/learn-git.git`
2. Crear una rama con tu nombre: `git switch -c alvaro-mateos`
3. Editar `config.yaml` con tus datos (solo los tuyos).
4. Hacer commit: `git add config.yaml` y `git commit -m "Añadir Alvaro Mateos"`
5. Actualizar `main`: `git switch main` → `git pull origin main`
6. Fusionar en tu rama: `git switch alvaro-mateos` → `git merge main` (resolver conflictos si los hay)
7. Fusionar a `main`: `git switch main` → `git merge alvaro-mateos`
8. Subir cambios: `git push origin main`
