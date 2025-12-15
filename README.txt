INSTRUCCIONES PARA USAR ESTE PROYECTO EN RAILWAY:

1. Crea un nuevo proyecto en Railway con la opción "Empty Project".
2. Sube los archivos de este ZIP al proyecto.
3. Ve a la pestaña "Variables" en Railway y crea dos nuevas variables:
   - SUPABASE_URL (copiada de tu Supabase)
   - SUPABASE_SERVICE_ROLE_KEY (clave privada desde Dokploy o Supabase)
4. Railway instalará automáticamente las dependencias desde requirements.txt.
5. Ve a "Settings" > "Deployments" y asegúrate de que el comando de inicio sea:

   uvicorn main:app --host 0.0.0.0 --port 8000

6. Una vez desplegado, Railway te dará una URL pública como:
   https://mi-api.railway.app/query

Esa será la URL que usarás para conectar tu GPT personalizado.
