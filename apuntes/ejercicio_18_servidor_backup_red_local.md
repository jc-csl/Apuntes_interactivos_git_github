# Ejercicio guiado 18: servidor de copias de seguridad en la red local (WSL + SSH)

<img src="../imagenes/logo-centro-san-luis.jpg" alt="Centro San Luis" width="200">

**curso 2026-27 · Juan Carlos San Román**

> <img src="../imagenes/semaforo-ia-verde.png" alt="Semáforo IA: nivel verde" width="28" align="left"> **Declaración de uso de IA** · Guía de uso de la IA en el aula, Centro San Luis (nivel verde). Este material parte de los apuntes propios del profesorado (resúmenes de comandos Git y taller Git/GitHub); se ha utilizado IA para la redacción de los ejercicios, el formateo, el simulador y la comprobación de los comandos en una terminal real, con revisión y validación del profesorado.

---

## Objetivo

Guardar copias de tu carpeta `mis_datos` en un **servidor Ubuntu de la red local** en lugar de en GitHub. Trabajas desde **WSL (Ubuntu)** en tu PC y entras al servidor por SSH con su usuario, `alumno`. El servidor guarda un repositorio **bare**: solo historial, sin archivos de trabajo, listo para recibir `git push` sin conflictos.

Es la versión en red del [ejercicio 7](ejercicio_7_servidor_backup_bare.md), donde el "servidor" era una carpeta.

**Teoría de apoyo:** [17. Servidor propio de copias de seguridad](GIT_Resumen_comandos_de_interes.md#17-servidor-propio-de-copias-de-seguridad-repositorio-bare) · [6. Gestión de remotos](GIT_Resumen_comandos_de_interes.md#6-gestión-de-remotos) · [8. Inspeccionar](GIT_Resumen_comandos_de_interes.md#8-inspeccionar-status-log-diff) · [9. Deshacer cambios](GIT_Resumen_comandos_de_interes.md#9-deshacer-cambios-restore-reset-revert-amend)

🧪 **Laboratorio** (terminal simulada en el navegador, con *Comprobar* y solución): [Servidor propio con --bare](https://jc-csl.github.io/Apuntes_interactivos_git_github/laboratorio/#lab-e-bare)

```text
  PC (WSL)                                Servidor 192.168.1.50 (usuario alumno)
  ~/mis_datos/   ── git push (SSH) ──►   /home/alumno/backups/mis_datos.git   (bare)
  (con archivos)  ◄── git clone ───      (solo historial)
```

**Necesitas:**

- En tu PC: WSL con Ubuntu y `git` (`sudo apt install git`).
- En el servidor: `git` y `openssh-server`, y la contraseña del usuario `alumno`. Cambia `192.168.1.50` por la IP de tu servidor (`hostname -I` en el servidor).

> **En WSL, trabaja en `~` y no en `/mnt/c/…`:** el sistema de archivos de Linux es mucho más rápido para Git y evita problemas de permisos.

---

## Parte A: repositorio local con contenido (WSL)

1. **Crea la carpeta y unos archivos de ejemplo:**

   ```bash
   mkdir -p ~/mis_datos && cd ~/mis_datos
   mkdir -p documentos
   echo "Inventario inicial del equipo - Copia 1" > notas.txt
   echo "[Red]" > documentos/config.ini              # > crea el archivo
   echo "IP=192.168.1.50" >> documentos/config.ini   # >> añade una línea al final
   echo "Puerto=22" >> documentos/config.ini
   echo "ID;Nombre;Estado" > documentos/registro.csv
   echo "1;Servidor01;Activo" >> documentos/registro.csv
   ls -laR                        # comprueba archivos y subcarpeta
   ```

2. **Inicia la repo y haz el primer commit:**

   ```bash
   git init -b main               # rama main desde el principio
   git status                     # tres archivos sin seguimiento (untracked)
   git add .
   git commit -m "Copia de seguridad inicial"
   git status                     # nothing to commit, working tree clean
   git log --oneline              # d825cb6 (HEAD -> main) Copia de seguridad inicial
   ```

---

## Parte B: repositorio bare en el servidor

1. **Conéctate por SSH:**

   ```bash
   ssh alumno@192.168.1.50        # la 1.ª vez: escribe yes para aceptar la huella; después, la contraseña
   ```

   El prompt cambia a `alumno@servidor`: ya estás trabajando en el servidor.

2. **Crea la repo bare y vuelve a tu PC:**

   ```bash
   mkdir -p ~/backups/mis_datos.git   # por convenio, las repos bare acaban en .git
   cd ~/backups/mis_datos.git
   git init --bare -b main            # Initialized empty Git repository in /home/alumno/backups/mis_datos.git/
   ls                                 # HEAD config hooks objects refs… sin notas.txt
   exit                               # vuelves a WSL
   ```

   > **Por qué `-b main`:** si el bare nace con `master` y subes `main`, al clonar verás `warning: remote HEAD refers to nonexistent ref` y la carpeta saldrá vacía ([17.6](GIT_Resumen_comandos_de_interes.md#176-problemas-típicos)).

---

## Parte C: vincular y hacer el backup inicial

```bash
cd ~/mis_datos
git remote add origin alumno@192.168.1.50:/home/alumno/backups/mis_datos.git
git remote -v                  # la misma dirección para (fetch) y (push)
git push -u origin main        # pide la contraseña de alumno
```

Al final del `push` verás `* [new branch]  main -> main`. La opción `-u` vincula tu `main` con `origin/main`: a partir de ahora basta con `git push`.

> La ruta tras los dos puntos es la del servidor. Como entras como `alumno`, también vale la forma corta `alumno@192.168.1.50:backups/mis_datos.git` (relativa a `/home/alumno`).

---

## Parte D: mantenimiento, comparar local y servidor

1. **Cambia los datos:** una línea más en `notas.txt` y un archivo nuevo.

   ```bash
   echo "Actualización: Añadido segundo servidor" >> notas.txt
   echo "1. Revisar copias" > documentos/tareas.txt
   echo "2. Verificar logs" >> documentos/tareas.txt
   ```

2. **Mira qué ha cambiado antes del commit:**

   ```bash
   git status                     # modificados y sin seguimiento, con explicación
   git status -s                  #  M notas.txt   ?? documentos/tareas.txt
   git diff                       # +Actualización: Añadido segundo servidor
   ```

   `git diff` solo muestra archivos **ya rastreados**: `tareas.txt` no aparece hasta que lo añades.

3. **Haz el commit y compara con el servidor:**

   ```bash
   git add .
   git commit -m "Actualización de backup: notas y tareas"
   git status -sb                       # ## main...origin/main [ahead 1]
   git log origin/main..main --oneline  # commits que el servidor AÚN NO tiene
   git diff origin/main..main           # diferencias exactas servidor → local
   git log --oneline --graph --decorate # dónde está main y dónde origin/main
   ```

4. **Sube y comprueba que estás sincronizado:**

   ```bash
   git push
   git status -sb                       # ## main...origin/main  (sin [ahead])
   git log origin/main..main            # no muestra nada
   ```

---

## Parte E: restaurar y viajar en el tiempo

1. **Prueba de recuperación.** Una copia solo vale si se puede restaurar: simula que pierdes la carpeta y clona el backup en otra.

   ```bash
   cd ~
   git clone alumno@192.168.1.50:/home/alumno/backups/mis_datos.git mis_datos_restaurados
   cd mis_datos_restaurados
   ls -laR                        # todos los archivos y subcarpetas
   git log --oneline              # y todo el historial
   ```

2. **Recupera un archivo de una copia anterior** con `git restore`:

   ```bash
   cd ~/mis_datos
   git log --oneline                          # apunta el hash de la copia inicial
   git restore --source=d825cb6 notas.txt     # usa tu hash (o --source=HEAD~1)
   cat notas.txt                              # Inventario inicial del equipo - Copia 1
   git status -s                              #  M notas.txt
   ```

   - Para **conservar** esa versión: `git add . && git commit -m "Recupera notas.txt"`.
   - Para **volver** a la última: `git restore notas.txt` (descarta cambios sin commit).
   - Para **probar sin tocar `main`**: `git switch -c pruebas_backup`, y después `git switch main`.

---

## Parte F: sin contraseña y con un script

1. **Clave SSH:** genera tu par de claves y copia la pública al servidor.

   ```bash
   ssh-keygen -t ed25519 -C "backup_local_wsl"   # Enter a todas las preguntas
   ssh-copy-id alumno@192.168.1.50               # la última vez que pide la contraseña
   ssh alumno@192.168.1.50                       # entra directamente
   exit
   ```

   `ssh-copy-id` añade tu clave a `~/.ssh/authorized_keys` de `alumno` en el servidor, con los permisos correctos.

2. **Script de backup:** crea `~/hacer_backup.sh` con `nano` y este contenido.

   ```bash
   #!/bin/bash
   # Si hay cambios en mis_datos: commit con la fecha y push al servidor
   cd "$HOME/mis_datos" || exit 1                 # si la carpeta no existe, para
   if [ -n "$(git status --porcelain)" ]; then    # --porcelain vacío = no hay cambios
       fecha=$(date "+%Y-%m-%d %H:%M")
       git add .
       git commit -m "Backup automático: $fecha"
       git push origin main
       echo "[$fecha] Backup completado correctamente."
   else
       echo "Sin cambios que respaldar."
   fi
   ```

3. **Dale permiso de ejecución y pruébalo:**

   ```bash
   chmod +x ~/hacer_backup.sh
   echo "3. Revisar discos" >> ~/mis_datos/documentos/tareas.txt
   ~/hacer_backup.sh              # [2026-12-07 18:30] Backup completado correctamente.
   ~/hacer_backup.sh              # Sin cambios que respaldar.
   cd ~/mis_datos && git log origin/main..main   # vacío: ya está en el servidor
   ```

   > Para programarlo: `crontab -e` y la línea `0 20 * * * $HOME/hacer_backup.sh` (cada día a las 20:00). En WSL, cron solo funciona mientras WSL está abierto.

---

## Retos de ampliación

1. **Conflicto:** clona el backup en dos carpetas (`equipo1` y `equipo2`), cambia la misma línea de `notas.txt` en las dos, sube desde una y resuelve el conflicto en la otra con `git pull` y `git push` ([11](GIT_Resumen_comandos_de_interes.md#11-sincronizar-con-el-remoto-y-resolver-divergencias)).
2. **.gitignore:** evita que se suban temporales (`*.tmp`), cachés o secretos (`.env`) y compruébalo con `git status` ([13](GIT_Resumen_comandos_de_interes.md#13-gitignore-y-dejar-de-rastrear-archivos)). Es importante con el script, que hace `git add .`.
3. **Puerto SSH:** cambia el puerto del SSH del servidor (por ejemplo, a 2222) y actualiza el remoto:

   ```bash
   git remote set-url origin ssh://alumno@192.168.1.50:2222/home/alumno/backups/mis_datos.git
   ```

---

## Comprueba lo que has aprendido

1. ¿Por qué en el servidor se usa `git init --bare` y no `git init`?
2. Tras el commit de la Parte D, `git status -sb` dice `[ahead 1]`. ¿Qué significa y qué comando lista ese commit?
3. ¿Qué diferencia hay entre `git diff` y `git diff origin/main..main`?
4. Clonas el backup y la carpeta sale vacía con `warning: remote HEAD refers to nonexistent ref`. ¿Qué pasó y cómo se arregla?
5. ¿Qué hace `git restore --source=HEAD~1 notas.txt`? ¿Cambia el historial?
6. ¿Por qué el script necesita la clave SSH para funcionar desde cron?

<details>
<summary><b>Soluciones</b></summary>

1. Una repo bare no tiene carpeta de trabajo, solo el historial. Si el servidor tuviera una repo normal con `main` sacada, Git rechazaría el `push` (`branch is currently checked out`) para no dejar sus archivos desincronizados.
2. Tu `main` tiene 1 commit que `origin/main` (la última copia del servidor que conoces) no tiene: falta hacer `push`. Lo lista `git log origin/main..main --oneline`.
3. `git diff` compara tus archivos con lo preparado (*staging*): cambios **sin commit** ni `add`. `git diff origin/main..main` compara dos commits: lo que el servidor tiene y lo que tú has confirmado y **aún no has subido**.
4. El bare se creó con la rama `master` y solo subiste `main`, así que su `HEAD` apunta a una rama que no existe. En el servidor: `git -C ~/backups/mis_datos.git symbolic-ref HEAD refs/heads/main`. Se evita con `git init --bare -b main`.
5. Pone `notas.txt` tal como estaba en el commit anterior, solo en tu carpeta de trabajo. No cambia el historial: aparece como modificado (`M`) y decides si haces commit o lo descartas.
6. Cron ejecuta el script sin nadie delante: si `git push` pidiera la contraseña, se quedaría esperando y fallaría. Con la clave, SSH entra solo.

</details>
