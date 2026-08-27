# Casos de Uso - FutBot

## **Usuario**

### Caso de uso #1: Registro de usuario
**Actor primario:** Usuario

**Escenario exitoso principal:**
1.  El usuario ingresa su email, una contraseña y username.
2.  El sistema verifica los datos, genera el usuario en BBDD y redirige a la página principal.
3.  El sistema le solicita al usuario [crear su club](#).
4.  El sistema le solicita al usuario [crear el lineup](#).

**Escenario excepcional:**

2. a. Ya existe una cuenta con ese email.
   -   el sistema informa de dicho evento al usuario.

   b. El formato del email no es válido.
   -   el sistema informa de dicho evento al usuario.

   c. La contraseña no cumple los criterios de seguridad.
   -   el sistema informa de dicho evento al usuario.

---

### Caso de uso #2: Inicio de sesión
**Actor primario:** Usuario

**Escenario exitoso principal:**
1.  El usuario ingresa su email y contrasña.
2.  El sistema verifica los datos y redirige a la página principal.

**Escenario excepcional:**

2. a. No existe el par (email, contraseña).
   -   el sistema informa de dicho evento al usuario, para que reintente.

---

### Caso de uso #3: Cambiar Contraseña
**Actor primario:** Usuario

**Escenario exitoso principal:**
1. El usuario ingresa sus datos de cuenta.
2. El sistema verifica los datos y efectúa el cambio.

**Escenario excepcional:**

2. a. Los datos son incorrectos.
   - El sistema informa al usuario y permite un reintento (hasta 3, luego lanza timer).

---

### Caso de uso #4: Cerrar Sesión
**Actor primario:** Usuario

**Precondición:** 
El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita cerrar su sesión.
2. El sistema limpia sus datos de sessión y redirige a Iniciar Sesión.

**Escenario excepcional:**

- No a prior
