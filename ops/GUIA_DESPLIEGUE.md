# UTECRate — Guía de Despliegue Manual

## Prerequisito: instalar Docker en cada MV

```bash
sudo apt-get update -y
sudo apt-get install -y docker.io docker-compose-plugin git
sudo usermod -aG docker ubuntu
newgrp docker

# FIX CRÍTICO para Cloud9Ubuntu22: detener MySQL nativo
sudo systemctl stop mysql
sudo systemctl disable mysql
```

---

## MV Base de Datos

```bash
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/toro423chiflado/URATEC.git
cd URATEC
git sparse-checkout set ops/mv-database ms-academic/mysql-init ops/seeds

cp -r ms-academic/mysql-init ops/mv-database/
cd ops/mv-database
docker compose -f docker-compose.prod.yml up -d
docker ps

# Anotar IP privada:
hostname -I
```

### Seeds (después de que los 3 contenedores estén healthy)

```bash
# MySQL — fotos (data.sql se carga automático)
sudo apt-get install -y mysql-client
mysql -h 127.0.0.1 -P 3306 -uutec_user -putec_pass_2025 \
  academic_db < ~/URATEC/ops/seeds/fotos-ms2.sql

# MongoDB — calificaciones
pip3 install motor --break-system-packages
MONGO_URL=mongodb://127.0.0.1:27017 MONGO_DB=reviews_db \
  python3 ~/URATEC/ops/seeds/seed-ms3-reviews.py

# PostgreSQL — automático al arrancar ms-users en MV1
```

---

## MV1 (ms-users + ms-academic)

```bash
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/toro423chiflado/URATEC.git
cd URATEC
git sparse-checkout set ops/mv1

cd ops/mv1
cp .env.prod.example .env
nano .env

# Valores a completar:
# DB_HOST=<IP privada de MV BD>
# MV1_IP=<IP privada de esta MV — hostname -I | awk '{print $1}'>
```

```bash
docker compose -f docker-compose.prod.yml --env-file .env up -d
docker ps

# Verificar health:
curl http://localhost:3001/health
curl http://localhost:3002/health

# Ver seed de 25,000 usuarios:
docker logs utec_ms_users
```

---

## MV2 (ms-reviews + ms-content + ms-analytics)

```bash
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/toro423chiflado/URATEC.git
cd URATEC
git sparse-checkout set ops/mv2

cd ops/mv2
cp .env.prod.example .env
nano .env

# Valores a completar:
# DB_HOST=<IP privada de MV BD>
# MV1_HOST=<IP privada de MV1>
# AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN
# (copiar de Academy → AWS Details → Show)
```

```bash
docker compose -f docker-compose.prod.yml --env-file .env up -d
docker ps

curl http://localhost:3003/health
curl http://localhost:3004/health
curl http://localhost:3005/health
```

---

## MV Ingesta (ETL → S3)

```bash
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/toro423chiflado/URATEC.git
cd URATEC
git sparse-checkout set ops/mv-ingesta

cd ops/mv-ingesta
cp .env.prod.example .env
nano .env  # DB_HOST, AWS_*

docker compose -f docker-compose.prod.yml up
# Los 3 contenedores terminan solos cuando suben a S3
```

---

## Credenciales de prueba

| Rol | Email | Password |
|-----|-------|----------|
| ADMIN | admin@utec.edu.pe | admin123 |
| PROFESOR | juan.perez@utec.edu.pe | profesor123 |
| ESTUDIANTE | maria.garcia@utec.edu.pe | estudiante123 |
