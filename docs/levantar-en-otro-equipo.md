# Levantar TutorMatch en otro equipo (Kubernetes de Docker Desktop)

Guía para dejar todo el sistema corriendo en un equipo nuevo, por ejemplo el notebook de la presentación. Al final, el front queda en `http://localhost`.

Solo hacen falta **Docker Desktop** y **Git**: cada servicio se compila dentro de su propio Dockerfile (Maven, Go y Node), así que no hay que instalar Java, Go ni Node.

Los comandos son de **PowerShell**. Cada bloque se copia y se pega entero.

---

## 0. Preparar el equipo

1. Instalar **Docker Desktop** y **Git**.
2. En Docker Desktop:
   - Memoria para Docker: **5 GB** en un equipo de 8 GB, o 6 a 8 GB si el equipo tiene 16 GB (son 11 pods; sus límites suman unos 4,7 GB, más el propio Kubernetes). Con el backend WSL 2 no se asigna en *Settings*, sino en el archivo `.wslconfig` (ver abajo). Con Hyper-V, en *Settings → Resources*.
   - *Settings → Kubernetes → Enable Kubernetes*, y esperar a que termine.

   **Memoria con WSL 2:** abrir el archivo,

```powershell
notepad $HOME\.wslconfig
```

   dejarlo así (si ya tiene una sección `[wsl2]`, cambiar solo estas líneas),

```ini
[wsl2]
memory=5GB
swap=4GB
```

   y aplicarlo: cerrar Docker Desktop (*Quit Docker Desktop*), ejecutar esto y volver a abrirlo.

```powershell
wsl --shutdown
```

   En un equipo de 8 GB, construir las imágenes (paso 2) **antes** de activar Kubernetes.

3. Revisar que el contexto sea `docker-desktop` y que el nodo esté `Ready`:

```powershell
kubectl config current-context; kubectl get nodes
```

4. Revisar que el puerto 80 esté libre (si este comando no muestra nada, está libre):

```powershell
Get-NetTCPConnection -LocalPort 80 -State Listen -ErrorAction SilentlyContinue
```

---

## 1. Clonar los 6 repos

```powershell
mkdir $HOME\tutormatch; cd $HOME\tutormatch
```

```powershell
git clone --recurse-submodules https://github.com/dazztyn/BFF-TutorMatch.git; git clone --recurse-submodules https://github.com/dazztyn/Sesiones-TutorMatch.git; git clone --recurse-submodules https://github.com/pablofgx-code/tutormatch-usuarios.git; git clone --recurse-submodules https://github.com/IenZAVALA-S/tutormatch-material.git; git clone https://github.com/pablofgx-code/tutormatch-agente.git; git clone https://github.com/IenZAVALA-S/tutormatch-front.git
```

`--recurse-submodules` es necesario: el BFF, Sesiones y Material copian los `.proto` del submódulo `contracts/` dentro de su imagen.

---

## 2. Construir las 6 imágenes

La primera vez tarda bastante (descarga las dependencias de Maven, Go y npm). Hacerlo con buena conexión y **antes del día de la presentación**.

```powershell
cd $HOME\tutormatch; docker build -t tutormatch-sesiones Sesiones-TutorMatch; docker build -t tutormatch-usuarios tutormatch-usuarios; docker build -t tutormatch-material tutormatch-material; docker build -t tutormatch-bff BFF-TutorMatch; docker build -t tutormatch-agente tutormatch-agente; docker build -t tutormatch-front tutormatch-front
```

Revisar que estén las 6:

```powershell
docker images "tutormatch-*"
```

---

## 3. Crear los Secrets

Ninguno se versiona: se crean a mano en el cluster.

**`jwt-secret`** (lo comparten Usuarios y el BFF). Es aleatorio, porque Usuarios en producción exige 32 caracteres o más y rechaza el valor de desarrollo:

```powershell
$b = New-Object byte[] 36; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); kubectl create secret generic jwt-secret --from-literal=secret=$([Convert]::ToBase64String($b))
```

**Bases de datos** (contraseñas aleatorias, solo con letras y números, porque van dentro de las direcciones de conexión):

```powershell
$u = [guid]::NewGuid().ToString('N'); kubectl create secret generic sesiones-secrets --from-literal=db-password=$([guid]::NewGuid().ToString('N')); kubectl create secret generic material-secrets --from-literal=mongo-password=$([guid]::NewGuid().ToString('N')); kubectl create secret generic usuarios-secrets --from-literal=postgres-password=$u --from-literal=database-url="postgres://tutormatch:${u}@usuarios-postgres:5432/usuarios_db?sslmode=disable"
```

Cada base guarda su contraseña la primera vez que arranca: si después se vuelve a crear el Secret, hay que borrar también su volumen.

**Gemini** (pide la clave y no la deja en el historial):

```powershell
$k = Read-Host "Clave de Gemini" -AsSecureString; kubectl create secret generic agente-secrets --from-literal=gemini-api-key=$([Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($k)))
```

Revisar que estén los 5:

```powershell
kubectl get secrets
```

---

## 4. Aplicar los manifiestos, en orden

**4.1. Infraestructura y bases de datos:**

```powershell
cd $HOME\tutormatch; kubectl apply -f Sesiones-TutorMatch/k8s/kafka.yaml -f Sesiones-TutorMatch/k8s/postgres.yaml -f tutormatch-usuarios/k8s/postgres.yaml -f tutormatch-material/k8s/mongo.yaml
```

```powershell
kubectl rollout status deploy/kafka --timeout=300s; kubectl rollout status deploy/sesiones-postgres --timeout=300s; kubectl rollout status deploy/usuarios-postgres --timeout=300s; kubectl rollout status deploy/material-mongo --timeout=300s
```

**4.2. Usuarios** (va primero, porque los demás lo llaman):

```powershell
cd $HOME\tutormatch; kubectl apply -f tutormatch-usuarios/k8s/deployment.yaml; kubectl rollout status deploy/usuarios --timeout=180s
```

**4.3. Sesiones y Material:**

```powershell
cd $HOME\tutormatch; kubectl apply -f Sesiones-TutorMatch/k8s/sesiones.yaml -f tutormatch-material/k8s/material.yaml; kubectl rollout status deploy/sesiones --timeout=300s; kubectl rollout status deploy/material --timeout=180s
```

**4.4. BFF y agente:**

```powershell
cd $HOME\tutormatch; kubectl apply -f BFF-TutorMatch/k8s/bff.yaml -f tutormatch-agente/k8s/deployment.yaml; kubectl rollout status deploy/bff --timeout=180s; kubectl rollout status deploy/agente --timeout=180s
```

**4.5. Front** (al final: su nginx busca a `bff` al arrancar):

```powershell
cd $HOME\tutormatch; kubectl apply -f tutormatch-front/k8s/front.yaml; kubectl rollout status deploy/front --timeout=180s
```

Si algún `rollout status` se corta por tiempo la primera vez (mientras se descargan las imágenes de Kafka, Mongo o Postgres), esperar y volver a ejecutarlo.

---

## 5. Revisar

```powershell
kubectl get pods
```

Tienen que salir **11 pods en `Running` con `READY 1/1`**: agente, bff, front (×2), kafka, material, material-mongo, sesiones, sesiones-postgres, usuarios y usuarios-postgres.

Abrir **http://localhost**.

Si algo falla:

```powershell
kubectl logs deploy/usuarios --tail 30
```

```powershell
kubectl describe pod NOMBRE-DEL-POD
```

(Cambiar `usuarios` por el servicio que falle, y `NOMBRE-DEL-POD` por el nombre que muestra `kubectl get pods`.)

---

## Para la presentación

- **Preparar los datos antes:** la cuenta de la tutora con sus ramos y casillas marcadas **en la semana de la presentación**. Si no, el agente no encuentra horarios. No marcar casillas en el pasado: la tarea programada de Sesiones cancela las reservas pendientes que ya vencieron.
- **Dos usuarios a la vez:** la tutora en una ventana normal y el alumno en una de incógnito (el front guarda la sesión en el navegador).
- **El agente necesita internet** para llegar a Gemini. No dejar otro agente corriendo con la misma clave, para no gastar la cuota.
- **Al reiniciar el equipo o Docker Desktop**, el cluster y los pods vuelven solos y los datos se mantienen (están en volúmenes). Esperar un par de minutos y revisar:

```powershell
kubectl get pods
```

- **Finalizar una sesión** se hace desde el front, como tutora.

---

## Actualizar un servicio después de un cambio

Traer los cambios, reconstruir la imagen y reiniciar. Ejemplo con el BFF (cambiar la carpeta, la imagen y el `deploy/` según el servicio):

```powershell
cd $HOME\tutormatch\BFF-TutorMatch; git pull; git submodule update --init; docker build -t tutormatch-bff .; kubectl rollout restart deploy/bff
```

| Servicio | Carpeta | Imagen | Deployment |
|---|---|---|---|
| BFF | `BFF-TutorMatch` | `tutormatch-bff` | `bff` |
| Sesiones | `Sesiones-TutorMatch` | `tutormatch-sesiones` | `sesiones` |
| Usuarios | `tutormatch-usuarios` | `tutormatch-usuarios` | `usuarios` |
| Material | `tutormatch-material` | `tutormatch-material` | `material` |
| Agente | `tutormatch-agente` | `tutormatch-agente` | `agente` |
| Front | `tutormatch-front` | `tutormatch-front` | `front` |

---

## Borrar todo y partir de cero

Borra los Deployments, Services, volúmenes (con los datos) y Secrets **de todo el namespace por defecto**, no solo los de TutorMatch. No usarlo si hay otras cosas ahí.

```powershell
kubectl delete deploy,svc,pvc,secret --all
```

Después se vuelve a empezar desde el paso 3. (El Service `kubernetes` se recrea solo.)
