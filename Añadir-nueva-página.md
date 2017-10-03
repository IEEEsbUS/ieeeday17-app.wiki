## Crear nueva página
Nueva página: ionic generate page nom_pagina  
Tras crear la página eliminamos el fichero *.module.ts  
/src/pages/nom_pagina/  

Nom_PAG está en el fichero nom_pagina.ts y es el nombre que exportamos  
export class Nom_PAG  
Y en src/app/app.module.ts  
import { Nom_PAG } from '../pages/nom_pagina/nom_pagina';  

declarations: [  
	Nom_PAG

entryComponents: [  
	Nom_PAG

Para agregarlo como nuevo módulo hay que agregarlo a los _import _y listados del resto de módulos en el archivo 'src/app/app.module.ts'

## Añadir la página al menú

En src/app/app.component.ts añadimos, para añadirlo al menu de la izquierda  
import { Nom_PAG} from '../pages/nom_pagina/nom_pagina';

{ title: 'Ramas de estudiantes', component: RamasPage}
