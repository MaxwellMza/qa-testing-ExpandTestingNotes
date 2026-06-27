#  API Testing - ExpandTesting Notes API

Colección de Postman para testing manual y automatizado 
de la API REST de ExpandTesting.

##  Descripción

Proyecto de QA que cubre el flujo completo de una aplicación 
de notas con autenticación, incluyendo casos positivos y negativos.

##  Tecnologías usadas

- Postman
- Newman
- newman-reporter-htmlextra

##  Estructura de la colección

01 - Auth          → Health check, Registro, Login

02 - Perfil        → Ver perfil de usuario

03 - Notas         → Crear y ver notas

04 - Casos negativos

    ├──> Registro inválido  → Email inválido, duplicado, XSS

    ├──> Login inválido     → Password incorrecta, SQL Injection

    └──> Autorización       → Sin token, token falso, IDOR

05 - Cleanup       → Eliminar cuenta

##  Cobertura de tests

 Registro, Login, Perfil, Notas |
 Validaciones | Datos inválidos, campos vacíos |
 Seguridad | SQL Injection, XSS, IDOR, Auth

##  Cómo ejecutar

### Con Postman
1. Importar `Expandtesting - Flujo completo.postman_collection.json`
2. Importar `practiceExpandtesting.postman_environment.json`
3. Seleccionar el environment `practiceExpandtesting`
4. Correr desde Collection Runner

### Con Newman

# Correr la colección
``` newman run "Expandtesting - Flujo completo.postman_collection.json" \
  -e "practiceExpandtesting.postman_environment.json" \
  -r htmlextra,cli \
  --reporter-htmlextra-export reporte.html
```

##  Hallazgos durante el testing

| # | Endpoint          | Esperado | Obtenido | Severidad |
|---|-------------------|----------|----------|-----------|
| 1 | POST /users/login | 401      | 400      | Baja      |

##  Resultado de los tests

- Total tests: 34
- Passed: 32
- Failed: 02
