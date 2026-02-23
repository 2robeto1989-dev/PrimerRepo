algo# Guía de Git - Comandos Principales

## Configuración Inicial

```bash
# Configurar nombre de usuario
git config --global user.name "Tu Nombre"

# Configurar email
git config --global user.email "tu@email.com"

# Ver configuración actual
git config --list
```

## Inicializar y Clonar Repositorios

```bash
# Inicializar un repositorio nuevo
git init

# Clonar un repositorio existente
git clone <url-del-repositorio>

# Clonar una rama específica
git clone -b <nombre-rama> <url-del-repositorio>
```

## Comandos Básicos

```bash
# Ver estado de los archivos
git status

# Agregar archivos al staging area
git add <archivo>
git add .                    # Agregar todos los archivos
git add *.js                 # Agregar por extensión

# Hacer commit de los cambios
git commit -m "Mensaje descriptivo"
git commit -am "Mensaje"     # Add y commit en un solo paso

# Ver historial de commits
git log
git log --oneline            # Versión resumida
git log --graph              # Con gráfico de ramas
```

## Trabajo con Ramas (Branches)

```bash
# Ver ramas locales
git branch

# Ver todas las ramas (incluyendo remotas)
git branch -a

# Crear una nueva rama
git branch <nombre-rama>

# Cambiar a una rama
git checkout <nombre-rama>

# Crear y cambiar a una nueva rama
git checkout -b <nombre-rama>

# Renombrar rama actual
git branch -m <nuevo-nombre>

# Eliminar una rama
git branch -d <nombre-rama>
git branch -D <nombre-rama>  # Forzar eliminación

# Fusionar una rama en la rama actual
git merge <nombre-rama>
```

## Sincronización con Repositorio Remoto

```bash
# Ver repositorios remotos
git remote -v

# Agregar un repositorio remoto
git remote add origin <url>

# Descargar cambios sin fusionar
git fetch

# Descargar y fusionar cambios
git pull
git pull origin <rama>

# Subir cambios al remoto
git push
git push origin <rama>
git push -u origin <rama>    # Establecer tracking

# Subir todas las ramas
git push --all
```

## Deshacer Cambios

```bash
# Descartar cambios en un archivo (antes de add)
git checkout -- <archivo>
git restore <archivo>

# Quitar archivo del staging area
git reset HEAD <archivo>
git restore --staged <archivo>

# Deshacer último commit (mantiene cambios)
git reset --soft HEAD~1

# Deshacer último commit (descarta cambios)
git reset --hard HEAD~1

# Revertir un commit creando uno nuevo
git revert <hash-del-commit>
```

## Stash - Guardar Cambios Temporales

```bash
# Guardar cambios temporalmente
git stash
git stash save "Mensaje descriptivo"

# Ver lista de stashes
git stash list

# Aplicar último stash
git stash apply
git stash pop                # Aplicar y eliminar

# Aplicar stash específico
git stash apply stash@{n}

# Eliminar stash
git stash drop stash@{n}
git stash clear              # Eliminar todos
```

## Inspección y Comparación

```bash
# Ver diferencias no staged
git diff

# Ver diferencias staged
git diff --staged

# Ver diferencias entre ramas
git diff <rama1> <rama2>

# Ver diferencias de un archivo específico
git diff <archivo>

# Ver cambios de un commit
git show <hash-del-commit>
```

## Etiquetas (Tags)

```bash
# Listar etiquetas
git tag

# Crear etiqueta
git tag <nombre-tag>
git tag -a v1.0 -m "Versión 1.0"

# Subir etiquetas al remoto
git push origin <nombre-tag>
git push --tags              # Todas las etiquetas

# Eliminar etiqueta
git tag -d <nombre-tag>
git push origin :refs/tags/<nombre-tag>  # Del remoto
```

## Comandos Avanzados

```bash
# Rebase - reorganizar commits
git rebase <rama>
git rebase -i HEAD~n         # Rebase interactivo

# Cherry-pick - aplicar commit específico
git cherry-pick <hash-del-commit>

# Ver quién modificó cada línea
git blame <archivo>

# Buscar en el código
git grep "texto-a-buscar"

# Limpiar archivos no rastreados
git clean -n                 # Vista previa
git clean -f                 # Ejecutar limpieza
```

## Configuración Útil

```bash
# Crear alias
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit

# Configurar editor
git config --global core.editor "code --wait"

# Ignorar cambios de permisos
git config core.fileMode false
```

## Archivo .gitignore

Crear un archivo `.gitignore` en la raíz del proyecto para ignorar archivos:

```
# Dependencias
node_modules/
vendor/

# Archivos de entorno
.env
.env.local

# Archivos de sistema
.DS_Store
Thumbs.db

# IDEs
.vscode/
.idea/

# Logs
*.log
```

## Flujo de Trabajo Común

```bash
# 1. Crear nueva rama para una feature
git checkout -b feature/nueva-funcionalidad

# 2. Hacer cambios y commits
git add .
git commit -m "Descripción de cambios"

# 3. Actualizar con cambios remotos
git fetch origin
git rebase origin/develop

# 4. Subir rama al remoto
git push -u origin feature/nueva-funcionalidad

# 5. Crear Pull Request en GitHub/GitLab/Bitbucket

# 6. Después de merge, actualizar local
git checkout develop
git pull origin develop

# 7. Eliminar rama local
git branch -d feature/nueva-funcionalidad
```

## Solución de Problemas Comunes

```bash
# Deshacer cambios locales y sincronizar con remoto
git fetch origin
git reset --hard origin/<rama>

# Resolver conflictos en merge
# 1. Editar archivos en conflicto
# 2. git add <archivos-resueltos>
# 3. git commit

# Cambiar mensaje del último commit
git commit --amend -m "Nuevo mensaje"

# Recuperar commits perdidos
git reflog
git checkout <hash-del-commit>
```

---

**Consejos:**
- Haz commits pequeños y frecuentes
- Escribe mensajes de commit descriptivos
- Usa ramas para nuevas features
- Actualiza frecuentemente desde el remoto
- Revisa los cambios antes de hacer commit
