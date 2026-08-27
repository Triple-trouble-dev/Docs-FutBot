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

