# Casos de uso

![](https://github.com/angelodpadron/changas-doc/blob/master/entregas/Entrega%202/casos%20de%20uso%20-%20entrega%202.png)

## Contratar changa

* Como _usuario solicitante de una changa_, quiero _responder al mensaje del proveedor al aceptar mi solicitud_, para _concluir la contratación_.
  - El usuario solicita una changa.
  - El proveedor de la misma, en caso de aceptar, envía las condiciones y precio del servicio.
  - El sistema presenta al usuario solicitante las opciones de aceptar o rechazar las condiciones.
  - El usuario acepta o rechaza las condiciones.
  - El sistema guarda los cambios y cierra la solicitud.

## Ver solicitudes de contrato
* Cambios realizados en vista de contrataciones:
  - El usuario usuario hace click en 👥 (contrataciones).
  - El sistema muestra vista con lista de solicitudes y su estado actual.

## Personalizar usuario

* Como _usuario registrado_, quiero _editar mi perfil_, para _actualizar mi información personal y de servicios_.
  - El usuario hace click en 🙍‍♂️ (perfil) para ver el resumen de su perfil.
  - El sistema muestra resumen de perfil con opciones a realizar, entre ellas la opción de editar perfil.
  - El usuario hace click en la opción editar perfil.
  - El sistema muestra formulario para realizar cambios en el perfil de usuario.
  - El usuario realiza los cambios deseados.
  - El sistema guarda los cambios y vuelve a mostrar vista de resumen de perfil.

## Gestionar changas publicadas

* Como _usuario proveedor_, quiero _editar mi servicio publicado_, para _mantener la información de la changa actualizada_.
  - El usuario entra a una changa que haya publicado.
  - El sistema muestra detalles de la misma junto a opciones para realizar como proveedor, entre ellas la opción de editar la publicación.
  - El usuario hace click en la opción editar.
  - El sistema muestra un formulario para realizar cambios en la publicación.
  - El usuario realiza los cambios deseados.
  - El sistema guarda los cambios y vuelve a mostrar vista de detalles de publicación.

* Como _usuario proveedor_, quiero _eliminar mi servicio publicado_, para _mantener la información de la changa actualizada_.
  - El usuario entra a una changa que haya publicado.
  - El sistema muestra detalles de la misma junto a opciones para realizar como proveedor, entre ellas la opción de eliminar la publicación.
  - El usuario hace click en la opción eliminar.
  - El sistema muestra un dialogo de confirmación para realizar cambios en la publicación.
  - El usuario confirma o cancela acción de eliminar publicación.
  - En caso de aceptar, el sistema guarda los cambios y vuelve a mostrar vista de detalles de publicación con mensaje de publicación no disponible.

# Diagrama Entidad Relación

![](https://github.com/angelodpadron/changas-doc/blob/master/entregas/Entrega%202/diagrama%20entidad%20relacion%20-%20entrega%202.png)