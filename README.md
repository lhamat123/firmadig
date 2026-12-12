# Verificación de firma

Página para comprobar los datos de trámites firmados por el titular de este repositorio.

**Dirección oficial:** https://lhamat123.github.io/firmadig/

## Cómo verificar

1. Escanee el QR del comprobante con la cámara del teléfono.
2. Compruebe que la dirección que se abre es exactamente la dirección oficial.
3. Si la página lo pide, escriba el código de acceso que le entregó el firmante y pulse **Ver firma**.
4. Compare cada dato mostrado con el documento.

## Resultados

| Color | Significado |
|---|---|
| Verde | Los datos fueron firmados con la clave esperada |
| Amarillo | Falta el código o no se puede confirmar quién firmó |
| Rojo | No válido: otra clave, datos alterados o código incorrecto |

## Privacidad

- Este repositorio no contiene claves privadas, contraseñas ni documentos.
- Los datos del trámite viajan dentro del QR, después del signo `#`, y se procesan en el navegador de quien verifica.
- La página no revisa el documento: la comparación la hace quien verifica.

## Alcance

- Es una firma electrónica propia, **no un certificado digital oficial** ni sustituye la intervención de un notario.
- La fecha mostrada es la del equipo del firmante; no es un sello de tiempo certificado.
- La página no permite saber si una firma fue anulada después. En caso de duda, consulte al firmante.
