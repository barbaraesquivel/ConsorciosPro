Consorcios Pro

Aplicación de escritorio en C# (WinForms) para gestionar reclamos de mantenimiento en consorcios y decidir qué temas conviene llevar a la próxima asamblea.

La idea surgió de un problema bastante común: en un edificio se acumulan reclamos (una pérdida, el ascensor, la bomba de agua) y después nadie sabe bien cuáles se repiten, cuánto costaron ni a quién llamar. Con Consorcios Pro se cargan y clasifican los reclamos, se los deriva a un proveedor y queda todo el historial guardado.

Qué se puede hacer
Cargar y clasificar reclamos, con archivos adjuntos
Buscar proveedores por categoría y elegir según precio, rapidez o cómo resolvieron trabajos anteriores
Derivar un reclamo a un proveedor y después cerrarlo
Calcular cómo se imputa el costo
Ver los problemas que se repiten para priorizarlos como tema de asamblea
Exportar a PDF

Además tiene la parte de administración del sistema:

Login con usuarios, familias y permisos (patrón Composite)
Multi-idioma, editable desde la aplicación
Bitácora de eventos
Dígitos verificadores para detectar si alguien modificó datos directamente en la base
Backup y restore
Cómo está organizado
Carpeta	Contenido
App	Formularios (WinForms)
BLL	Lógica de negocio
DAL	Acceso a datos
BE	Entidades
SER	Servicios: sesión, encriptación, permisos, PDF
INT	Interfaces
Para correrlo

Necesitás Windows 10 o superior, Visual Studio 2022 y SQL Server (alcanza con la versión Express).

Ejecutá AppBaseDB_Instalacion.sql en SQL Server para crear la base.
Abrí AppBase.sln y restaurá los paquetes NuGet.
En DAL/Conexion.cs cambiá BARBARA\SQLEXPRESS por el nombre de tu servidor.
F5.

Usa NLog para los logs y PDFsharp para generar los PDF.
