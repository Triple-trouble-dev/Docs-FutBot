# **Usuario**

## Caso de uso #1: Registro de usuario
**Actor primario:** Usuario

**Escenario exitoso principal:**
1.  El usuario ingresa su email, una contraseña y username.
2.  El sistema verifica los datos y registra el usuario.
3.  El usuario continúa con la creación de su club (ver CU: Crear club).

**Escenario excepcional:**

2. a). Ya existe una cuenta con ese email.
   -   el sistema informa de dicho evento al usuario.

2. b). El formato del email no es válido.
   -   el sistema informa de dicho evento al usuario.

2. c). La contraseña no cumple los criterios de seguridad.
   -   el sistema informa de dicho evento al usuario.

---

## Caso de uso #2: Inicio de sesión
**Actor primario:** Usuario

**Precondición:** El usuario no debe tener una sesión iniciada.

**Escenario exitoso principal:**
1.  El usuario ingresa su email y contrasña.
2.  El sistema verifica los datos y redirige a la página principal.

**Escenario excepcional:**

2. a. No existe el par (email, contraseña).
   -   el sistema informa de dicho evento al usuario, para que reintente.

---

## Caso de uso #3: Cambiar Contraseña
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita cambiar su contraseña.
2. El sistema le pide que ingrese su contraseña actual.
3. El usuario ingresa su contraseña actual.
4. El sistema verifica la correctitud de la contraseña asociada a la cuenta.
5. El sistema solicita al usuario que ingrese la nueva contraseña.
6. El usuario ingresa la contraseña. 
7. El sistema verifica que la nueva contraseña cumpla con los requisitos de seguridad.
8. El sistema registra la nueva contraseña asociada al usuario.

**Escenario excepcional:**

4. a) La contraseña no coincide con la asociada al usuario.
   - El sistema informa al usuario y permite un reintento (hasta 3, luego lanza timer).
7. a) La nueva contraseña ingresada no cumple con los requisitos de seguridad.
   - El sistema informa de esto al usuario con un mensaje, indicándole que reintente la acción.

---

## Caso de uso #4: Cerrar Sesión
**Actor primario:** Usuario

**Precondición:** 
El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita cerrar su sesión.
2. El sistema limpia sus datos de sessión y redirige a Iniciar Sesión.

**Escenario excepcional:**

- No a prior
