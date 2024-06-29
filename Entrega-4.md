# Casos de uso

## Modificaciones

## Publicar changas
- Como _usuario_, quiero _configurar el área geográfica de una changa_, para _atraer clientes específicos_.
  - El usuario hace hace click en ➕ para publicar una changa.
  - El sistema muestra pantalla con formulario de creación.
  - El usuario ingresa parte de la dirección en la entrada correspondiente.
  - El sistema muestra en una lista las posibles coincidencias.
  - El usuario hace click en alguno de los resultados para seleccionar.
  - El sistema guarda temporalmente el área geográfica seleccionada y muestra mapa interactivo señalando el mismo.
  - Al completar el formulario, el sistema crea la publicación con el área geográfica configurada.

- Como _usuario_, quiero _ver el área de servicio de una changa_, para _facilitar su contratación_.
  - El usuario ingresa a una publicación desde la pagina principal.
  - El sistema muestra pantalla de detalles de la publicación.
  - En los detalles, el sistema muestra una sección de ubicación de servicio.
  - El mismo se compone de la dirección del mismo y un mapa interactivo señalando dicha dirección. 

## Ver changas contratadas
- Como _usuario_, quiero _ver la fecha de actualización de una solicitud_, para _saber su estado actual_.
  - El usuario ingresa a una solicitud de servicio.
  - El sistema muestra pantalla de detalles de solicitud.
  - En los detalles, el sistema muestra una sección con fecha y hora de ultima modificación.
  - La misma se actualiza cuando el proveedor o el solicitante cambian su estado.