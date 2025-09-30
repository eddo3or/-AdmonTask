findByID:
Se necesita una funcion que reciba un id y busque si existe dentro del arreglo de tareas, para resolverlo se utilizo findIndex que regresa la posicion del elemento, si no lo encuentra regresa null y en caso de que si lo encuentre regresa la tarea completa.

updateTask:
Se requiere una funcion que permita actualizar una tarea completa a partir de su id, para resolverlo primero se busca el indice de la tarea y si no existe regresa null, en caso contrario se fusiona la tarea original con los nuevos datos que llegan y se regresa la tarea actualizada.

ChangeState:
Se requiere una funcion que permita actualizar solo algunas propiedades de una tarea, para resolverlo se busca el indice de la tarea con el id dado y si no existe regresa null, en caso contrario se mezclan solo los datos que llegan sin necesidad de mandar toda la tarea y se devuelve ya modificada.