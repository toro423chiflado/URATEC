# UTECRate — CS2032 Cloud Computing

Sistema de calificación de profesores de UTEC. 5 microservicios desplegados en AWS con Docker.

## Arquitectura

```
Internet → Load Balancer (lb-urate)
             ├── :3001 → MV Prod 1 → [ms-users]    → PostgreSQL (MV BD)
             ├── :3002 → MV Prod 1 → [ms-academic]  → MySQL     (MV BD)
             ├── :3003 → MV Prod 2 → [ms-reviews]   → MongoDB   (MV BD)
             ├── :3004 → MV Prod 2 → [ms-content]
             └── :3005 → MV Prod 2 → [ms-analytics] → S3/Athena
```

## Despliegue rápido (CloudFormation)

1. Obtener AMI ID: EC2 → Launch Instance → buscar `Cloud9Ubuntu22` → copiar ID
2. Crear Key Pair: EC2 → Key Pairs → `urate-key`
3. Crear bucket S3: nombre único (ej: `utecrate-analytics-ssilvar`)
4. CloudFormation → Upload → `ops/cloudformation/urate-stack-taller.yaml`
5. Completar parámetros → Create Stack → esperar ~20 min

## Despliegue manual

Ver `ops/GUIA_DESPLIEGUE.md`

## Docker Hub

Imágenes en: `ssilvar2005/urate-ms-*`

## Credenciales de prueba

| Rol | Email | Password |
|-----|-------|----------|
| ADMIN | admin@utec.edu.pe | admin123 |
| PROFESOR | juan.perez@utec.edu.pe | profesor123 |
| ESTUDIANTE | maria.garcia@utec.edu.pe | estudiante123 |
