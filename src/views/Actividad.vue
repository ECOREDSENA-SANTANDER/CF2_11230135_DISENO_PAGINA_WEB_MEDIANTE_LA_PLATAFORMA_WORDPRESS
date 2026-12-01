<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Administración y publicación del proyecto web',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de los conceptos fundamentales relacionados con la administración de contenidos, la instalación de <i>plugins</i>, la personalización visual, el respaldo de la información y la publicación del sitio web en WordPress.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Qué caracteriza principalmente a una entrada en WordPress dentro de la lógica de la web dinámica?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Es un contenido atemporal que no admite categorías ni etiquetas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Es una unidad de información cronológica que puede clasificarse mediante categorías y etiquetas.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'Es un archivo de configuración reservado para los administradores del servidor.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Es una plantilla visual que reemplaza el tema activo del sitio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que las entradas de WordPress son contenidos cronológicos que pueden organizarse mediante categorías y etiquetas.',
          mensaje_incorrecto:
            'Revise la explicación sobre las entradas de WordPress y su organización mediante categorías y etiquetas para reconocer sus características.',
        },
        {
          id: 2,
          texto:
            '¿Qué ventaja pedagógica y técnica ofrece el editor Gutenberg en WordPress?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Obliga a escribir código HTML y CSS para cada publicación.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Convierte automáticamente cualquier entrada en una página estática.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Permite construir el contenido mediante bloques independientes y modulares.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Elimina la necesidad de usar imágenes o botones dentro del sitio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que Gutenberg permite construir contenidos mediante bloques independientes y modulares.',
          mensaje_incorrecto:
            'Repase el uso del editor Gutenberg y la función de los bloques para construir y organizar contenidos en WordPress.',
        },
        {
          id: 3,
          texto:
            '¿Qué función cumple la programación de publicaciones en la administración de entradas de WordPress?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Permite que una entrada cambie automáticamente a estado publicado en la fecha y hora definidas.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Borra las entradas antiguas para mantener el sitio actualizado.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Convierte una entrada en comentario aprobado automáticamente.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Desactiva la biblioteca de medios hasta que finalice la revisión editorial.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que la programación permite publicar una entrada automáticamente en la fecha y hora definidas.',
          mensaje_incorrecto:
            'Revise cómo se programan las publicaciones y cómo esta función facilita la administración de entradas en WordPress.',
        },
        {
          id: 4,
          texto:
            '¿Para qué resulta especialmente útil la herramienta de edición rápida en WordPress?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para reemplazar completamente el tema activo del sitio.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Para rediseñar el editor de bloques sin acceder al panel de apariencia.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Para eliminar la necesidad de usar categorías y etiquetas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Para modificar datos básicos de una entrada sin abrir el editor completo.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que la edición rápida permite modificar datos básicos de una entrada sin abrir el editor completo.',
          mensaje_incorrecto:
            'Repase las opciones de edición rápida y su utilidad para gestionar entradas de manera eficiente.',
        },
        {
          id: 5,
          texto:
            '¿Cuál es la función más importante del texto alternativo en una imagen subida a la biblioteca de medios?',
          imagen: require('@/assets/actividad/imagen05.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Reducir automáticamente el peso del archivo multimedia.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Aportar accesibilidad para lectores de pantalla y contexto semántico para buscadores.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Impedir que la imagen sea visible en el front end.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Transformar la imagen en un archivo comprimido para FTP.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha comprendido que el texto alternativo favorece la accesibilidad y aporta contexto a los motores de búsqueda.',
          mensaje_incorrecto:
            'Revise la función del texto alternativo y su importancia para la accesibilidad y la gestión de imágenes en WordPress.',
        },
        {
          id: 6,
          texto:
            '¿Qué práctica se recomienda para moderar comentarios y reducir riesgos de spam en WordPress?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Permitir que todos los comentarios se publiquen sin revisión previa.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Desactivar permanentemente el sistema de comentarios en todas las entradas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Configurar que el primer comentario de cada usuario sea aprobado manualmente.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Eliminar la papelera para evitar que queden rastros de mensajes maliciosos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que la aprobación manual del primer comentario ayuda a moderar la participación y reducir el spam.',
          mensaje_incorrecto:
            'Repase las opciones de moderación de comentarios y las medidas que permiten reducir el spam en WordPress.',
        },
        {
          id: 7,
          texto:
            '¿Qué es un <i>plugin</i> en el ecosistema técnico de WordPress?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Una base de datos externa que reemplaza a MySQL o MariaDB.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Un complemento de software que añade o modifica funcionalidades del sitio sin alterar el núcleo del CMS.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'Un formato especial de imagen utilizado por la biblioteca de medios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Una plantilla visual que controla tipografías y colores del front end.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que un plugin amplía o modifica las funcionalidades de un sitio sin alterar el núcleo de WordPress.',
          mensaje_incorrecto:
            'Revise qué es un plugin y cómo permite incorporar funcionalidades adicionales a un sitio creado con WordPress.',
        },
        {
          id: 8,
          texto:
            'Después de instalar un plugin en WordPress, ¿qué acción permite que comience a funcionar dentro del sitio?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Activarlo desde el panel de <i>plugins</i>.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Exportarlo en formato XML/WXR.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Moverlo a la papelera y restaurarlo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Convertirlo en widget desde el personalizador.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha distinguido entre instalar y activar un plugin, y ha identificado que debe activarlo desde el panel correspondiente.',
          mensaje_incorrecto:
            'Repase el procedimiento para instalar y activar plugins, pues son acciones diferentes dentro de la administración de WordPress.',
        },
        {
          id: 9,
          texto:
            '¿Qué criterio indica un posible riesgo al seleccionar un <i>plugin</i> para un proyecto real?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Que el <i>plugin</i> tenga múltiples instalaciones activas y valoraciones positivas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Que su función responda directamente a una necesidad del proyecto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Que declare compatibilidad con la versión actual de WordPress.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Que lleve más de un año sin recibir actualizaciones por parte de su desarrollador.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que un plugin sin actualizaciones recientes puede representar un riesgo de seguridad y compatibilidad.',
          mensaje_incorrecto:
            'Revise los criterios para seleccionar plugins y compruebe la importancia de evaluar su vigencia, seguridad y compatibilidad.',
        },
        {
          id: 10,
          texto:
            '¿Qué funcionalidad incorpora WooCommerce a un sitio creado con WordPress?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Permite administrar productos, inventario y pedidos para crear una tienda en línea.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Sustituye el sistema de gestión de contenidos y elimina el panel de administración.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Convierte automáticamente las entradas en copias de seguridad.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Administra las cuentas de correo electrónico del servidor.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que WooCommerce permite incorporar funciones de comercio electrónico a un sitio WordPress.',
          mensaje_incorrecto:
            'Repase las funcionalidades de WooCommerce y su uso para administrar una tienda en línea desde WordPress.',
        },
        {
          id: 11,
          texto: '¿Cuál es la función principal de un tema en WordPress?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Definir la apariencia visual y la disposición de la interfaz pública del sitio.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Sustituir el sistema de comentarios por formularios externos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Almacenar las credenciales de acceso a la base de datos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Exportar todas las entradas en formato XML.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que el tema define la apariencia visual y la disposición de la interfaz pública del sitio.',
          mensaje_incorrecto:
            'Revise la función de los temas y su relación con la apariencia y la estructura visual de un sitio WordPress.',
        },
        {
          id: 12,
          texto:
            '¿Qué característica debe priorizarse al elegir un tema para cumplir normas mínimas de acceso web?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Que sea accesible, responsivo y compatible con navegación por teclado y lectores de pantalla.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Que incluya la mayor cantidad posible de animaciones automáticas en todas las páginas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Que obligue al usuario a visualizar el sitio únicamente desde computador de escritorio.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Que dependa de múltiples temas activos al mismo tiempo para mostrar el contenido.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido la importancia de seleccionar un tema accesible, responsivo y compatible con tecnologías de asistencia.',
          mensaje_incorrecto:
            'Repase los criterios de accesibilidad y diseño responsivo que deben considerarse al seleccionar un tema.',
        },
        {
          id: 13,
          texto:
            '¿Qué ventaja ofrece el personalizador de WordPress durante el proceso de diseño de la interfaz?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Publica automáticamente todos los cambios tan pronto se modifican los colores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Elimina la posibilidad de definir una página de inicio estática.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Sustituye la biblioteca de medios por una vista previa del frontend.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Permite previsualizar cambios de diseño antes de hacerlos públicos.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que el personalizador permite previsualizar los cambios de diseño antes de publicarlos.',
          mensaje_incorrecto:
            'Revise las herramientas de personalización de WordPress y la utilidad de previsualizar los cambios antes de hacerlos públicos.',
        },
        {
          id: 14,
          texto:
            '¿Para qué se utilizan principalmente los widgets en la diagramación de un sitio WordPress?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para editar el archivo wp-config.php desde el frontend.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Para insertar bloques funcionales o informativos en áreas como barras laterales y pie de página.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'Para reemplazar por completo los <i>plugins</i> instalados en el servidor.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Para convertir entradas dinámicas en copias de seguridad automáticas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que los widgets permiten incorporar elementos funcionales o informativos en áreas específicas del sitio.',
          mensaje_incorrecto:
            'Repase la función de los widgets y su uso para organizar elementos en las barras laterales y el pie de página.',
        },
        {
          id: 15,
          texto:
            '¿Qué debe incluir un respaldo integral de un sitio WordPress?',
          imagen: require('@/assets/actividad/imagen05.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Solamente las entradas publicadas durante el último mes.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Únicamente el tema activo y los comentarios aprobados.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'La base de datos y los archivos del servidor, incluida la carpeta de medios.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Exclusivamente la portada del sitio y el archivo robots.txt.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que un respaldo integral debe incluir la base de datos y los archivos del servidor, incluida la carpeta de medios.',
          mensaje_incorrecto:
            'Revise qué elementos deben incluirse en una copia de seguridad para conservar la información y los recursos de un sitio WordPress.',
        },
        {
          id: 16,
          texto:
            '¿Qué tipo de archivo genera la herramienta nativa Exportar de WordPress para transferir contenidos?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Un archivo XML/WXR.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Un archivo PSD editable.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Un archivo EXE instalable.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Un archivo PHP comprimido.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que la herramienta de exportación de WordPress genera archivos en formato XML/WXR para transferir contenidos.',
          mensaje_incorrecto:
            'Repase el proceso de exportación de contenidos en WordPress y el formato de archivo que utiliza esta herramienta.',
        },
        {
          id: 17,
          texto:
            'Durante una importación en WordPress, ¿qué capacidad facilita reconstruir contenidos en un nuevo entorno?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Desactivar automáticamente todos los usuarios del sitio de origen.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Convertir cada entrada importada en un tema premium.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Reconstruir entradas y ofrecer la descarga de imágenes adjuntas desde el servidor de origen.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Eliminar de manera definitiva las fechas y autores originales.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que la importación permite reconstruir entradas y recuperar imágenes adjuntas desde el servidor de origen.',
          mensaje_incorrecto:
            'Revise las funciones de la herramienta de importación y las opciones para recuperar contenidos y archivos adjuntos.',
        },
        {
          id: 18,
          texto:
            '¿Qué operación es indispensable al migrar manualmente un sitio desde localhost hacia un dominio en la nube?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Desactivar las categorías para evitar conflictos taxonómicos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Sustituir en la base de datos las URL absolutas del entorno local por el nuevo dominio.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'Eliminar el archivo wp-config.php para forzar una reinstalación total.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Cambiar todas las entradas dinámicas por páginas estáticas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que, al migrar un sitio, es necesario actualizar las URL del entorno local para que correspondan al nuevo dominio.',
          mensaje_incorrecto:
            'Repase los pasos de migración de un sitio WordPress y la actualización de las URL al trasladarlo a un servidor remoto.',
        },
        {
          id: 19,
          texto:
            '¿Qué archivo de configuración debe editarse para sincronizar WordPress con las credenciales de la nueva base de datos remota?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'robots.txt',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'index.html',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'wp-config.php',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'license.txt',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha identificado que el archivo wp-config.php contiene los datos de configuración necesarios para conectar WordPress con la base de datos.',
          mensaje_incorrecto:
            'Revise la configuración de WordPress y la función del archivo wp-config.php durante la conexión con la base de datos remota.',
        },
        {
          id: 20,
          texto:
            '¿Qué protocolo de transferencia segura de archivos se recomienda para publicar manualmente un sitio WordPress en un servidor remoto?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'SFTP.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'SMTP.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'RSS.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'JSON.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Muy bien! Ha reconocido que SFTP permite transferir archivos de manera segura al servidor remoto.',
          mensaje_incorrecto:
            'Repase los protocolos de transferencia de archivos y las características de SFTP para publicar un sitio en un servidor remoto.',
        },
      ],
      mensaje_final_aprobado:
        'Ha superado la actividad y demuestra sólidos conocimientos sobre la administración y publicación de proyectos web en WordPress.',
      mensaje_final_reprobado:
        'No ha superado la actividad. Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
    },
  }),
}
</script>
