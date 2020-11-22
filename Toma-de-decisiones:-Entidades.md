
1- Entidades: 
    Decidimos que íbamos a tener las siguientes entidades. Viaje, Vuelo, Hotel, Plan, PlanVuelo, PlanViaje, Usuario.

        Viaje: La entidad viaje contiene todos sus atributos de nomenclatura y una coleccion de (String)Destinos y
         una relacion oneToMany con la entidad Plan. Ya que nuestro viaje se compone de distintos tipos de planes.
        
        Vuelo y Hotel: Son entidades "finales" que sirven para dar nombre y contener los datos de un Vuelo y un Hotel.
         Estos mismos son asignados en PlanViaje o PlanHotel.

        Plan: Esta entidad contiene una descripción y una relacion oneToMany con un viaje ya que nuestros viajes se componen de distintos tipos de Plan.
         Es padre de las entidades PlanVuelo y PlanViaje. 

        PlanVuelo: Considerando que nuestros Viajes se constituyen de Planes, esta entidad hereda de la clase plan asi agregando la funcionalidad para 
         ser un plan de vuelo. En nuestros viajes vamos a tener Planes de distintos tipos, y un PlanVuelo es uno de ellos. Este contiene toda la 
         funcionalidad de Plan y además agrega un atributo Vuelo.

        PlanHotel: Igual que el plan vuelo pero para la entidad Hotel.

        Usuario: Entidad que se liga al usuario registrado.

        ViajePlan: Una entidad que funciona como "intermediario" de la relacion NxN entre Viaje - Plan.