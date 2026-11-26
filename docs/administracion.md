# \# Documentación de administración - Náutica Bahía

# 

# \*\*Alumno:\*\* Enea Dokaj Deda

# \*\*Curso:\*\* 2.º DAW

# \*\*Módulo:\*\* Despliegue de Aplicaciones Web

# \*\*Práctica:\*\* UT4 + UT5

# 

# \## 1. Descripción del sistema

# 

# El sistema está formado por dos contenedores Docker. Uno utiliza Nginx para publicar las páginas web y el otro utiliza SFTP para actualizar su contenido.

# 

# | Contenedor | Servicio | Puerto externo | Puerto interno |

# |---|---|---|---|

# | web-dokaj | Nginx HTTP | 8090 | 80 |

# | web-dokaj | Nginx HTTPS | 8453 | 443 |

# | sftp-dokaj | SFTP | 2222 | 22 |

# 

# Los dos contenedores comparten las carpetas de los sitios web mediante volúmenes. Esto permite actualizar las páginas mediante SFTP sin reiniciar Nginx.

# 

# \## 2. Configuración

# 

# Los principales archivos y carpetas del proyecto son:

# 

# \- docker-compose.yml: configuración de los contenedores, puertos y volúmenes.

# \- nginx/conf.d/sitios.conf: configuración de los sitios virtuales, HTTPS, autenticación y registros.

# \- nginx/auth/: archivo de autenticación de la zona privada.

# \- nginx/certs/: certificado y clave privada.

# \- ssh-keys/: claves SSH.

# \- sites/: contenido de las dos páginas web.

# \- logs/: registros de acceso y errores.

# 

# Para comprobar la configuración:

# 

# ```bash

# docker exec web-dokaj nginx -t

# ```

# 

# Para recargar Nginx:

# 

# ```bash

# docker exec web-dokaj nginx -s reload

# ```

# 

# Para comprobar los contenedores:

# 

# ```bash

# docker compose ps

# ```

# 

# \## 3. Sitios web y certificado

# 

# \- Náutica Bahía: https://nautica.local:8453/

# \- Tienda: http://tienda.local:8090/

# 

# He utilizado el archivo hosts de Windows para resolver ambos dominios de forma local.

# 

# El certificado es autofirmado y se ha generado mediante OpenSSL con una clave RSA de 2048 bits. Incluye los dominios nautica.local y tienda.local.

# 

# \- Fecha de inicio: 26/11/2026.

# \- Fecha de caducidad: 26/11/2027.

# \- Validez: 365 días.

# 

# Para renovarlo, generaría un nuevo certificado antes de que caducase, comprobaría la configuración y recargaría Nginx.

# 

# \## 4. Medidas de seguridad

# 

# \- HTTPS en la web de Náutica.

# \- Redirección permanente de HTTP a HTTPS.

# \- Versión de Nginx oculta mediante server\_tokens off.

# \- Sitio por defecto que cierra las conexiones desconocidas mediante el código 444.

# \- Zona /admin/ protegida mediante autenticación básica.

# \- Usuarios SFTP sin contraseña válida y acceso mediante clave SSH.

# \- Usuarios enjaulados mediante chroot.

# \- Clave privada SSH protegida mediante passphrase.

# \- Claves privadas y archivos de autenticación excluidos de Git mediante .gitignore.

# 

# Los usuarios webnautica y webtienda solo pueden acceder a la carpeta de su propio sitio.

# 

# \## 5. Registros

# 

# Los registros se encuentran en la carpeta logs/:

# 

# \- nautica.access.log

# \- nautica.error.log

# \- tienda.access.log

# \- tienda.error.log

# 

# He utilizado awk, sort y uniq para contar los códigos de estado. También he generado un informe HTML mediante GoAccess.

# 

# Durante la prueba inicial se registraron:

# 

# \- 5 peticiones con código 200.

# \- 1 petición con código 404 en /no-existe.

# \- 1 petición con código 401 en /admin/.

# 

# Para consultar los registros del servidor SFTP:

# 

# ```bash

# docker compose logs sftp

# ```

# 

# Revisaría diariamente los errores y los intentos de acceso fallidos. También configuraría alertas automáticas para detectar comportamientos sospechosos.

# 

# \## 6. Problemas encontrados y soluciones

# 

# \- El nombre web-dokaj estaba ocupado por un contenedor de una práctica anterior. Lo solucioné renombrando el contenedor antiguo.

# \- La zona privada devolvía el código 200 sin pedir credenciales porque faltaba el bloque de autenticación. Añadí la configuración y recargué Nginx.

# \- Git Bash interpretaba el nombre del certificado como una ruta de Windows. Lo solucioné utilizando MSYS\_NO\_PATHCONV=1 al generar el certificado.

# \- El Explorador de Windows no abría el informe de GoAccess mediante la ruta relativa. Lo solucioné abriendo el archivo mediante su ruta correcta.

# 

# \## 7. Paso a producción

# 

# Para utilizar este sistema en producción necesitaría:

# 

# \- Un dominio público y su configuración DNS.

# \- Un certificado emitido por una autoridad de certificación reconocida.

# \- Contraseñas y passphrases seguras.

# \- Claves SSH independientes para cada usuario.

# \- Desactivar explícitamente la autenticación SSH por contraseña.

# \- Un cortafuegos que limite los puertos y accesos.

# \- Copias de seguridad periódicas.

# \- Actualizaciones de seguridad de los contenedores.

# \- Monitorización de los registros y alertas automáticas.

# 

# \## Esquema del sistema

# 

# ```text

# Navegador

# &#x20;   |

# &#x20;   | HTTP 8090 / HTTPS 8453

# &#x20;   v

# web-dokaj (Nginx)

# &#x20;   |

# &#x20;   | Volumen compartido

# &#x20;   v

# sites/nautica y sites/tienda

# &#x20;   ^

# &#x20;   | Volumen compartido

# &#x20;   |

# sftp-dokaj (SFTP)

# &#x20;   ^

# &#x20;   | Puerto 2222

# &#x20;   |

# Usuarios webnautica y webtienda

# ```

# 

# \## Conclusión

# 

# He configurado dos sitios web mediante Nginx, aplicando medidas de seguridad y utilizando SFTP para actualizar su contenido. He comprobado que los usuarios están aislados y que cada uno solo puede acceder a los archivos de su propio sitio.

# 

