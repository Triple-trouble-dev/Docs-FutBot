# Casos de Uso - FutBot
***

# **Usuario**

## Caso de uso #1: Registro de usuario

**Actor primario:** Usuario

**Escenario exitoso principal:**

1.  El usuario ingresa su email, una contraseña y username.
2.  El sistema verifica los datos, genera el usuario en BBDD y redirige a la página principal.

**Escenario excepcional:**

2\. a) Ya ∃ una cuenta con ese email.
-   el sistema informa de dicho evento al usuario.

2\. b) El formato del email no es válido.
-   el sistema informa de dicho evento al usuario.

2\. c) La contraseña no cumple los criterios de seguridad.
-   el sistema informa de dicho evento al usuario.


## Caso de uso #2: Inicio de sesión

**Actor primario:** Usuario

**Escenario exitoso principal:**

1.  El usuario ingresa su email y contrasña
2.  El sistema verifica los datos y redirige a la página principal.

**Escenario excepcional:**

2\. a) No ∃ el par (email, contraseña).

-   el sistema informa de dicho evento al usuario, para que reintente.

## Caso de uso #3: Cambiar Contraseña

**Actor primario:** Usuario

**Escenario exitoso principal:**

**Escenario excepcional:**

## Caso de uso #4: Ver perfil de usuario

**Actor primario:** Usuario

**Escenario exitoso principal:**

**Escenario excepcional:**



<br>
<br>

# **Clubes**

## Caso de uso #1: Crear club

**Actor primario:** Usuario

**Precondición**: <br>
El usuario debe estar logueado y debe tener al menos 3 jugadores creados.

**Escenario exitoso principal:**
1. El usuario ingresa nombre y avatar de su club, y elige sus jugadores (3 titulares, 3 suplentes).
2. El sistema verifica los datos y genera el club.

**Escenario excepcional:**
* No hay (a prori)

## Caso de uso #2: Listar clubes

**Actor primario:** Listar Clubes

**Precondición**: <br>
El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver los clubes. 
2. El sistema busca los clubes existentes y se los muestra al usuario.

**Escenario excepcional:**

2\. a) No ∃ clubes (excepto el de uno mismo)
* El sistema le comunica al usuario.


## Caso de uso #3: Modificar nombre de club

**Actor primario:** Usuario

**Precondición**: <br>

**Escenario exitoso principal:**

**Escenario excepcional:**

## Caso de uso #4: Modificar logotipo del club

**Actor primario:** Usuario

**Precondición**: <br>

**Escenario exitoso principal:**

**Escenario excepcional:**

## Caso de uso #5: Consultar información del club 

**Actor primario:** Usuario

**Precondición**: <br>

**Escenario exitoso principal:**

**Escenario excepcional:**

## Caso de uso #6: Definir titulares

**Actor primario:** Usuario

**Precondición**: <br>

**Escenario exitoso principal:**

**Escenario excepcional:**

## Caso de uso #7: Definir suplentes

**Actor primario:** Usuario

**Precondición**: <br>

**Escenario exitoso principal:**

**Escenario excepcional:**
