# **Primivitas**

## Caso de uso #1: Buscar/Listar primitivas.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. 

**Escenario exitoso principal:**

1. El usuario solicita ver las primitivas de comportamiento, opcionalmente indicando un texto de búsqueda.
2. El sistema busca las primitivas que coincidan con el texto ingresado o todas, si no se ingresó texto.
3. El sistema muestra la lista de primitivas resultante, con su nombre y una breve descripción de su funcionamiento.

**Escenario excepcional:**

2. a. Ninguna primitiva coincide con el texto ingresado.
     - El sistema muestra un mensaje indicando que no se encontraron primitivas que coincidan con su búsqueda.

## Caso de uso #2: Ver detalle primitiva.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario ya seleccionó la primitiva a consultar ([Buscar/Listar primitivas](#caso-de-uso-1-buscarlistar-primitivas)).

**Escenario exitoso principal:**

1. El usuario solicita ver el detalle de la primitiva seleccionada.
2. El sistema muestra el nombre de la primitiva, los parámetros que necesita y el valor de retorno y un ejemplo de uso de la primitiva.

**Escenario excepcional:**

- No a priori


