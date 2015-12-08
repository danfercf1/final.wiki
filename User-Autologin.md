Agregar en /config/web.php en la seccion de DEV:
`$config['modules']['user'] = [
        'identityClass' => 'app\models\User',
        'enableAutoLogin' => true,

    ]`
