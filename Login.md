# Welcome to the login wiki!
Es muy IMPORTANTE que tengas muy claro cómo se hacen llamadas a una API desde Angular. Si no sabes hacerlo o no lo recuerdas te recomiendo que eches un vistazo a: Servicios y llamadas HTTP en Angular
***

# Qué es un sistema de autenticación con token JWT
Antes de empezar vamos a ver rápidamente que es esto de JWT ya que es el sistema de autenticación que vamos a usar.

JWT es un sistema de autenticación que se basa en el uso de tokens. El mecanismo es el siguiente, el usuario hace login en la página y Angular envía al servidor el nombre de usuario o email y su contraseña. El servidor comprueba si el usuario existe en la base de datos y si la contraseña es correcta y envía a la página web un token generado específicamente para ese usuario. Ese token está firmado por lo que no se puede modificar. La página web guarda ese token y cuando el usuario accede a otra página o ejecuta una acción en la página que dependa del servidor envía el token almacenado.

En resumidas cuentas, se genera un token en servidor, la página se lo guarda en la cookie o en memoria y por cada petición a la API se envía el token para que el servidor compruebe si el usuario tiene permisos. De esta forma se consigue que se puedan proteger llamadas a la API sin necesidad de pasar usuario y contraseña en cada petición (solo se pasa el token).

![Imagen de JWT](https://i.imgur.com/N2nhw5N.png)


* 🏗️ Crear y maquetar las vistas de login y registro con formularios
* ✨ Conectar el sistema de login y registro con la API

## Maquetación de los formularios
Vamos a empezar maquetando los formularios pero todavía no los vamos a conectar a la API. Simplemente vamos a crear las vistas con los inputs para que el usuario pueda escribir y el botón de login y registro. También vamos a dejar preparada la lógica de conectar los inputs en la vista con el componente para luego poder enviar los datos a la API.
Vamos ahora con la vista de cada componente. Aquí simplemente lo que hago es crear un formulario con inputs para que el usuario pueda escribir su email y su contraseña para poder hacer login y register. Ambos componentes son muy parecidos.

El archivo login.component.html yo lo he puesto así:
```Js
<!-- login.component.html -->

<div class="login">
        <form class="custom-form" method="post">
            <h5 class="titulo-login">Acceso al sistema</h5>
            <input type="email" [(ngModel)]="email" name="Usuario" placeholder="Correo" required="required" />
            <input type="password" [(ngModel)]="password" name="Contraseña" placeholder="Contraseña" required="required" />
            <button type="submit" (click)="login()">Entrar</button>
        </form>
    </div>
```
Un simple formulario con dos inputs. Cada input se bindea a una variable definida dentro del archivo login.component.ts mediante el ngModel. También se bindea el evento de click del botón para detectar cuando el usuario lo pulsa.

Dentro del componente, en el fichero login.component.ts se crea algo de este estilo:
```ts
login() {
    const usuario = { email: this.email, password: this.password };
    this.userService.login(usuario).subscribe(data => {
      this.userService.setToken(data.token);
      this.router.navigateByUrl('/tabs');
    });
  }
```

## Conexión de los formularios con la API
Para esta segunda tarea tenemos que crear servicios. Si recuerdas el artículo anterior, lo recomendable para leer o modificar datos es crear servicios para tener esa capa separada.

Aquí lo que se suele hacer es crear un servicio por entidad (tabla en la base de datos). Para este ejemplo voy a crear un servicio para leer, crear y modificar usuarios. En este servicio voy a incluir la lógica de hacer login.

Lo que hago es crear una nueva carpeta dentro de src/app llamada services. Dentro de esa carpeta creo un nuevo archivo llamado users.service.ts.

Recuerda importar también HttpClientModule dentro de la sección imoports del app.module.ts:
```ts
import { HttpClientModule } from '@angular/common/http';
```
Como ves de momento he creado en el servicio un solo método para hacer login que simplemente llama la API haciendo un POST y pasando un objeto usuario.

Vamos ahora a conectar este servicio con el componente de login.component.ts que creamos antes:
```ts
// src/app/login/login.component.ts

import { Component } from "@angular/core";
import { UsersService } from "../users/users.service";

@Component({
  selector: "app-login",
  templateUrl: "./login.component.html",
  styleUrls: ["./login.component.css"]
})
export class LoginComponent {
  email: string;
  password: string;

  constructor(public userService: UsersService) {}

  login() {
    const usuario = { email: this.email, password: this.password };
    this.userService.login(usuario).subscribe(data => {
      this.userService.setToken(data.token);
      this.router.navigateByUrl('/tabs');
    });
  }
}
```
Listo, si abres la página de login, metes el email registrado en la DB y la contraseña que corresponda verás que se devuelve por consola el token.
