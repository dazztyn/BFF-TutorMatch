# Levantar TutorMatch en otro equipo (Kubernetes de Docker Desktop)

Guía para dejar todo el sistema corriendo en un equipo nuevo, por ejemplo el notebook de la presentación. Al final, el front queda en `http://localhost`.

Solo hacen falta **Docker Desktop** y **Git**: cada servicio se compila dentro de su propio Dockerfile (Maven, Go y Node), así que no hay que instalar Java, Go ni Node.

Los comandos son de **PowerShell**. Cada bloque se copia y se pega entero.

---

## 0. Preparar el equipo

1. Instalar **Docker Desktop** y **Git**.
2. En Docker Desktop:
   - *Settings → Resources*: darle **al menos 8 GB de RAM** (son 11 pods: Spring, Kafka, Mongo y dos Postgres, entre otros).
   - *Settings → Kubernetes → Enable Kubernetes*, y esperar a que termine.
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
$b = New-Object byte[] 36; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); kubectl create secret generic jwt-secret --from-literal=secret=([Convert]::ToBase64String($b))
```

**Bases de datos** (contraseñas de desarrollo; la de Usuarios va dos veces y tiene que ser la misma):

```powershell
kubectl create secret generic sesiones-secrets --from-literal=db-password=devsesiones123; kubectl create secret generic material-secrets --from-literal=mongo-password=devmaterial123; kubectl create secret generic usuarios-secrets --from-literal=postgres-password=devusuarios123 --from-literal=database-url="postgres://tutormatch:devusuarios123@usuarios-postgres:5432/usuarios_db?sslmode=disable"
```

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
