1. Desplegar un solo pod de mongo y un servicio del tipo ClusterIP que le apantalle.
2. Cread dos secrets, uno para el certificado privado y otro para el publico.
3. Desplegar las aplicacion del ejercicio anterior en un namespace de kubernetes (decidid vosotros el nombre, no puede ser el default). La app1 necesita los dos certificados, la app2 solo el publico. Los certificados estan ya creados en la carpeta ejercicis/certificados
4. Exponer el servicio en vuestro ordenador, podeis usar NodePort, LoadBalancer o incluso instalar el Operador de ingress.

