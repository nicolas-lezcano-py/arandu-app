# arandu-app

Cáscara de Arandu (app de gestión de ARLE S.A.) para el iPhone: abre la app de Google Apps Script a pantalla completa, con fondo e ícono propios, sin las franjas blancas de la página de Google.

No tiene datos de la empresa. Abre una sola implementación, la de `PROPIA` en `index.html` (la misma de `start_url` en el manifiesto): si alguna vez cambia, se cambia en los dos lugares. Con otro id en la dirección (`?d=...`) no abre nada; el de prueba lleva a `/arandu-prueba/`.
El código fuente y las pruebas están en el repo privado ARANDU (carpeta `cascara/`).
