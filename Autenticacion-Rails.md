# devise_token_auth

Para implementar la funcionalidad de autenticación en el API utilizamos la gema [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth).  
Esta gema está basada en [devise](https://github.com/plataformatec/devise) y le agrega el esquema de [autenticación por tokens](https://carlosazaustre.es/blog/que-es-la-autenticacion-con-token/).  

## Instalación

Para instalar la gema, la agregamos al `Gemfile`

    gem 'devise_token_auth', '0.1.31'

y la instalamos con `bundle`

    $ bundle install

## Configuración Modelos

Podemos crear los modelos directamente con la gema, o modificar modelos existentes para que usen su funcionalidad.

## Métodos Controladores

Esta gema permite acceder a los siguientes helpers de devise:

|Método|Descripción|
|:----:|:----:|
|`before_action :authenticate_user!`|Devuelve un error 401 a menos que el usuario esté logueado|
|`current_user`|Devuelve el usuario actualmente logueado o nil si no hay alguno|
|`user_signed_in?`|Devuelve verdadero si un usuario está logueado, si no falso|
|`devise_token_auth_group`|Opera sobre múltiples clases de usuario como un grupo. [Leer más](https://github.com/lynndylanhurley/devise_token_auth#group-access)|
