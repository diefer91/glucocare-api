# GlucoCare API

[Español](README.md) | [English](README.en.md)

API REST desarrollada con Node.js y Express para consultar información de pacientes, dosis de insulina y medicamentos. Los datos se almacenan en memoria.

Este proyecto se desarrolla para la asignatura Fundamentos DevOps de la Maestría en Arquitectura de Software de la Universidad de La Sabana.

## Instalación

Se utiliza Node.js 24.

```bash
npm ci
npm start
```

## Endpoints

- `GET /`: estado de la API.
- `GET /patients`: listado de pacientes.
- `GET /patients/:id`: información de un paciente.
- `GET /patients/:id/insulin-shots`: dosis de insulina.
- `GET /patients/:id/medications`: medicamentos.

## Pruebas y análisis de código

```bash
npm run lint
npm test
npm test -- --coverage
```

## Integración continua (CI)

El pipeline está configurado en `.github/workflows/ci.yml` y se ejecuta con los push a `main` y los pull requests hacia esta rama.

Se utiliza Node.js 24, ESLint y Jest. Los reportes de cobertura se publican como artefactos de GitHub Actions y se conservan durante siete días.

El pipeline incorpora los siguientes mecanismos de calidad y seguridad:

- **CodeQL:** análisis estático para identificar posibles vulnerabilidades.
- **SonarQube Cloud:** análisis de calidad del código y validación del Quality Gate.
- **SonarQube Local:** análisis mediante una instancia desplegada en Kubernetes y un runner self-hosted ARM64.
- **Snyk:** análisis de vulnerabilidades en dependencias directas y transitivas, incluyendo dependencias de desarrollo.

Los análisis de SonarQube Cloud y Snyk se omiten en pull requests provenientes de forks. El análisis de SonarQube Local se ejecuta únicamente con los push a `main`.

### Secretos de GitHub Actions

Los siguientes secretos deben configurarse en el repositorio:

| Secreto | Propósito |
|---|---|
| `SONAR_TOKEN` | Autenticación con SonarQube Cloud |
| `SONAR_LOCAL_TOKEN` | Autenticación con SonarQube Local |
| `SONAR_LOCAL_HOST_URL` | URL de SonarQube accesible desde el runner |
| `SNYK_TOKEN` | Autenticación con Snyk |

Las credenciales no se almacenan en el código fuente.

### Runner self-hosted

El análisis local utiliza un runner Linux ARM64 con la etiqueta `glucocare-local`.

Para el laboratorio se utilizó una máquina virtual independiente mediante Colima, con un contenedor de ejecución efímera y restricciones de acceso a la red local.

Estas medidas reducen la exposición de la infraestructura, pero no eliminan los riesgos asociados al uso de runners self-hosted en repositorios públicos. Para entornos productivos se recomienda utilizar infraestructura aislada y desechable.

## Entrega continua (CD)

El pipeline de Jenkins está definido en el archivo `Jenkinsfile` y cuenta con tres etapas:

1. Clone repository: clona el repositorio.
2. Build Docker image: construye la imagen Docker y la etiqueta con el identificador del commit y el número de build.
3. Publish image: publica la imagen en Google Cloud Artifact Registry.

Las credenciales de Google Cloud se gestionan desde Jenkins.

El despliegue local en Kubernetes se realiza de forma independiente. Como mejora futura, se propone integrar automáticamente la publicación de imágenes con el despliegue en Kubernetes.

## Despliegue local en Kubernetes

### Requisitos

- Docker Desktop con Kubernetes habilitado.
- kubectl.
- Helm.
- Node.js 24.
- Git.

El laboratorio se ejecutó sobre una arquitectura ARM64 utilizando Docker Desktop.

### Creación del namespace

```bash
kubectl create namespace glucocare
```

### Construcción de la imagen

```bash
docker build -t glucocare-api:1.0.0 .
```

En Docker Desktop con Kubernetes basado en kind, la imagen debe estar disponible en el runtime del nodo.

Para el entorno utilizado en este laboratorio:

```bash
docker save glucocare-api:1.0.0 | \
  docker exec -i desktop-control-plane \
  ctr --namespace k8s.io images import -
```

El nombre del nodo debe ajustarse según la instalación de Kubernetes.

### Despliegue de la aplicación

```bash
kubectl apply -f k8s/
```

### Verificación

```bash
kubectl get deployments,pods,services -n glucocare
```

La aplicación se despliega mediante dos réplicas y un servicio ClusterIP. Se configuran límites de recursos y sondas de salud.

### Acceso a la API

```bash
kubectl port-forward svc/glucocare-api 3001:3000 -n glucocare
```

```bash
curl http://localhost:3001/
curl http://localhost:3001/patients
```

## SonarQube Local

SonarQube Community Build se despliega mediante Helm en Kubernetes, utilizando almacenamiento persistente.

### Instalación

```bash
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm repo update
```

Antes de instalar, se debe proporcionar un valor seguro para el passcode de monitorización mediante una configuración local que no se publique en Git.

```bash
helm install sonarqube sonarqube/sonarqube \
  --version 2026.5.1008 \
  --namespace glucocare \
  -f security/sonarqube-values.yaml \
  -f /ruta/privada/sonarqube-secrets.yaml
```

### Acceso

```bash
kubectl port-forward svc/sonarqube-sonarqube 9000:9000 -n glucocare
```

URL: http://localhost:9000

La configuración del análisis local se encuentra en `sonar-local.properties`.

Se utiliza almacenamiento persistente de 10 GiB. La base de datos integrada se emplea exclusivamente para el laboratorio y no se recomienda para producción.

## Análisis de vulnerabilidades con Snyk

Para ejecutar el análisis local, se requiere instalar y autenticar Snyk CLI.

```bash
npm install -g snyk@1.1309.0
snyk auth
```

### Dependencias de producción

```bash
snyk test
```

### Dependencias de desarrollo

```bash
snyk test --dev
```

### Validación de vulnerabilidades altas y críticas

```bash
snyk test --dev --severity-threshold=high
```

### Generación de reportes

```bash
mkdir -p security/reports

snyk test --dev \
  --json-file-output=security/reports/snyk-report.json

npm audit --json > security/reports/npm-audit-report.json
```

Los reportes locales se excluyen del control de versiones. El pipeline publica el reporte de Snyk como artefacto de GitHub Actions.

Durante el laboratorio se aplicaron mecanismos de resolución de dependencias transitivas mediante `overrides` de npm. Después de las correcciones se verificó el funcionamiento de ESLint, las pruebas unitarias y la ausencia de vulnerabilidades altas y críticas detectadas por Snyk en el análisis realizado.

## Monitorización con Prometheus y Grafana

La infraestructura de monitorización se despliega mediante el chart `kube-prometheus-stack`.

### Instalación

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

```bash
helm install glucocare-monitoring \
  prometheus-community/kube-prometheus-stack \
  --version 94.4.2 \
  --namespace glucocare-monitoring \
  --create-namespace \
  -f monitoring/helm-values.yaml \
  --wait \
  --timeout 10m
```

### Verificación

```bash
kubectl get pods -n glucocare-monitoring
kubectl get pvc -n glucocare-monitoring
```

### Acceso a Grafana

```bash
kubectl port-forward \
  svc/glucocare-monitoring-grafana \
  3000:80 \
  -n glucocare-monitoring
```

URL: http://localhost:3000

### Acceso a Prometheus

```bash
kubectl port-forward \
  svc/glucocare-monitoring-kube-prometheus \
  9090:9090 \
  -n glucocare-monitoring
```

URL: http://localhost:9090

### Dashboard personalizado

Se implementó el dashboard **GlucoCare - Infrastructure Monitoring**, compuesto por cinco paneles:

| Panel | Propósito |
|---|---|
| Available Replicas | Réplicas disponibles de la aplicación |
| CPU Usage per Pod | Consumo de CPU por pod |
| Memory Usage per Pod | Consumo de memoria por pod |
| Container Restarts | Reinicios acumulados de los contenedores actuales |
| Pod Status | Estado de los pods |

La configuración se encuentra en `monitoring/grafana-dashboard.json`, utilizando el esquema `dashboard.grafana.app/v2`.

Para reutilizarla se requiere una versión compatible de Grafana y una fuente de datos Prometheus correctamente configurada.

### Alertas

Se configuraron dos reglas de alerta:

| Alerta | Condición | Duración | Severidad |
|---|---|---|---|
| GlucoCare Low Availability | Menos de dos réplicas disponibles | 1 minuto | Critical |
| GlucoCare High CPU | Consumo superior al 80 % del límite de CPU del pod | 2 minutos | Warning |

Las reglas se evalúan cada 30 segundos.

La alerta de disponibilidad fue validada mediante la reducción temporal del número de réplicas y su posterior recuperación.

La alerta de CPU se verificó en estado normal, sin realizar una prueba de carga para provocar su activación.

Las configuraciones se exportaron al archivo `monitoring/grafana-alerts.yaml` para su reutilización mediante File Provisioning.

La restauración requiere revisar los identificadores de las fuentes de datos y los puntos de contacto. No se ha validado la restauración en una segunda instalación.

Las alertas se visualizan en Grafana y no se configuraron notificaciones externas.

### Almacenamiento persistente

| Componente | Capacidad |
|---|---|
| SonarQube | 10 GiB |
| Prometheus | 5 GiB |
| Grafana | 2 GiB |
| Total | 17 GiB |

Prometheus utiliza una política de retención de tres días y un límite de almacenamiento de 4 GB.

## Estructura de archivos de infraestructura

```text
glucocare-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── monitoring/
│   ├── helm-values.yaml
│   ├── grafana-dashboard.json
│   └── grafana-alerts.yaml
├── security/
│   └── sonarqube-values.yaml
├── Dockerfile
├── Jenkinsfile
├── sonar-project.properties
├── sonar-local.properties
└── README.md
```

## Limitaciones y mejoras futuras

- El clúster local utiliza un único nodo. Las dos réplicas permiten validar la recuperación de pods, pero no garantizan alta disponibilidad ante fallos del nodo.
- Algunos objetivos de Prometheus correspondientes al plano de control no son accesibles porque sus endpoints de métricas están vinculados a la interfaz loopback del nodo.
- La monitorización de los pods de GlucoCare funciona independientemente de esta limitación.
- La integración automática entre GitHub Actions, Jenkins y el despliegue en Kubernetes se plantea como mejora futura.
- Se recomienda utilizar una base de datos externa para SonarQube en producción.
- Se propone incorporar notificaciones externas, pruebas de carga y métricas funcionales de la API.
- Se recomienda automatizar el aprovisionamiento y la restauración de dashboards y alertas.

## Autores

- Camilo Andrés Ibarra Yepes
- Diego Fernando Vidal Illera
