# Conciliador financiero GCP

Prototipo de conciliación libro mayor vs auxiliares (AF, AR, AP, SO) de la Gerencia Financiera GCP.

Etapa 1: página estática publicada en Vercel desde este repositorio privado, solo como despliegue de prueba (Preview) protegido con Vercel Authentication.
Etapa 2: inicio de sesión y cargas de auxiliares en Supabase.

Reglas:
- Repositorio privado. No subir archivos de auxiliares (.xlsx, .xls, .csv) ni llaves (.env).
- No crear despliegue de producción mientras los saldos vengan dentro de index.html.
