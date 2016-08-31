Hay dos formas de pensar un mapeo de los que nombro en el titulo, **unidireccional** o **bidireccional**, este concepto no depende de como lo traslade a la base de datos, sino que depende de como lo modele en mi modelado de objetos.

**unidireccional**: Aca un objeto conoce a un objeto o a muchos, pero el otro no tiene nocion de su existencia, no lo conoce.
**bidireccional**: Aca un objeto puede conocer a un objeto y el otro a su vez conocerlo a el. Tambien puede conocer instancias de muchos objetos y que todos estos lo conozcan.

**Cada tipo de mapeo: Uno a muchos, muchos a uno, Uno a Uno puede ser unidireccional o bidireccional.**

**Uno a muchos unidireccional:**

En Objetos:

El objeto Robo tiene una lista de Eventos, pero ningun objeto Evento conocera a un robo.

En el modelo relacional:

Ningun registro Robo tiene conocimiento del Evento. Muchos registros Evento conocen al registro Robo al cual referencian.

**Codigo:**

**Clase Robo:**

`@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)`

`@JoinColumn(name="roboId") `

`private List<Evento> eventos;`

Aca, definimos antes de declarar la lista:
```@OneToMany``` : Indica que la relacion sera de uno a muchos, yo Robo, conozco a muchos eventos.

```cascade = CascadeType.ALL, fetch = FetchType.LAZY ``` El fetch lo vimos, el CascadeType.ALL indica que los datos al persistirlos van a propagarse, es necesario para que al guardar un robo, se guarden todas sus referencias.

```@JoinColumn(name="roboId") ``` : Esto indica que la tabla Evento, tendra una Foreign Key (FK) con el nombre roboId, que referencia a un registro Robo.

Con esto evitamos que la clase Evento tenga que tener un atributo Roboy logramos una referencia unidireccional.

**Guardar Datos con mapeo uno a muchos Unidireccional:**

Para este manejo de datos, basta con hacer:

`Robo robo = new Robo("Obviamos datos para el ejemplo");`. Simulemos que en este caso el robo solo conoce eventos

`evento1 = new Evento(...);`

`evento2 = new Evento(...);`

`...`

`eventos.add(evento1);`

`...`

`robo.setEventos(eventos);`

`EntityManager entityManager = PerThreadEntityManagers.getEntityManager();`

`EntityTransaction tx = entityManager.getTransaction();`

`tx.begin();`

`entityManager.persist(robo);`

`tx.commit(); `

En esta relacion con solo persistir el robo, Hibernate entiende que queremos persistir los Eventos.

**Cargar datos con mapeo uno a muchos Unidireccional:**
Basta con hacer:

`EntityManager entityManager = PerThreadEntityManagers.getEntityManager();`

`Robo robo = entityManager.find(Robo.class,1l); `

Hibernate nos entiende y levanta toda la estructura.

**Uno a muchos Bidireccional:**

**Modelo Objetos:**

Un objeto tendra una lista de otros objetos del mismo tipo, los objetos de esta lista lo conoceran, tendran una variable referenciandolo. Hay una referencia doble.

**Modelo relacional: **

Se comporta igual que en el modelo unidireccional

**Codigo: **

**Clase Robo: **
`@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY, mappedBy = "robo")`

`private List<Evento> eventos;`

**Clase Evento: **

`@ManyToOne`

`@JoinColumn(name = "roboId")`

`private Robo robo;`

En la clase Robo, lo unico que agregamos fue el nuevo parametro al `OneToMany` :

`mappedBy = "robo"` : Aca le estamos indicando que los eventos van a mapear con el "Robo" a travez del atributo llamado robo de la clase Evento. 



`@ManyToOne` : Le decimos que muchos objetos del mismo tipo, Eventos, conocen o pueden conocer al mismo robo

`@JoinColumn(name = "roboId")` : Aca le decimos que la columna tendra este nombre particular

**Guardar datos con mapeo Uno a Muchos Bidireccional:**

Igual que en el otro, con la diferencia que tenemos que tener las doble referencia cargadas. Los eventos tienen que referenciar al Robo y el Robo a los eventos

**Carga datos con mapeo Uno a Muchos bidireccional**

Aca funciona igual, exactamente igual. Con la diferencia de que ahora podemos levantar un evento correspondiente con su respectivo robo, Hibernate levanta todo junto



**Mapeo Muchos a Uno Unidireccional**

**Objetos:**

Uno o varios objetos tienen una referencia a otro que desconoce su existencia.

**Relacional: **

Uno o muchos registros de una tabla tendran una referencia a otro registro que desconoce su existencia.

En este caso el modelo de Objetos y el Relacional son identicos.

`Codigo:`

`@ManyToOne(fetch = FetchType.LAZY, cascade = CascadeType.ALL)`

`private Vehiculo vehiculo;`

En el codigo no hay nada nuevo, la dificultad surge un poco a la hora de guardar o cargar datos:

**Guardar Datos con mapeo muchos a uno Unidireccional:**

`Vehiculo vehiculo = new Vehiculo(...);`

`Robo robo = new Vehiculo(...,vehiculo);`

El robo conoce al vehiculo pero el vhiculo no conoce al robo, ahora para persistir:

Si hacemos esto: 

`EntityManager entityManager = PerThreadEntityManagers.getEntityManager();`

`EntityTransaction tx = entityManager.getTransaction();`

`tx.begin();`

`entityManager.persist(robo);`

`tx.commit();`

Pareciera que funciona... Pero no, rompe por todos lados. Rompe si no tiene el Cascade en ALL, el cascade es necesario, asi como esta con el cascade no rompe.

Hay que hacer:


`EntityManager entityManager = PerThreadEntityManagers.getEntityManager();`

`EntityTransaction tx = entityManager.getTransaction();`

`tx.begin();`

`entityManager.persist(vehiculo);`

`entityManager.persist(robo);`

`tx.commit();`

Esto ya no hace falta, con el Cascade en ALL basta con persistir el robo y levanta todo

**Cargar datos con mapeo uno a muchos Unidireccional: **

Aca es muy similar al anterior, no podemos levantar el robo sin antes tener levantado el vehiculo:

`EntityManager entityManager = PerThreadEntityManagers.getEntityManager();`

`Vehiculo vehiculo = entityManager.find(Vehiculo.class, 1l);`

`Robo robo = entityManager.find(Robo.class, 1l);`

Aca no estoy del todo seguro, ya que si seteamos el fetch en EAGER funciona bien, pero si lo seteamos en LAZY hay que levantarlo con el codigo de arriba.

**Relaciones muchos a uno Bidireccional:**

Basicamente las vimos al ver las bidireccionales de las uno a muchos, cuando la relacion es Bidireccional, un `ManyToOne` va siempre acompañado de un `OneToMany`


### IMPORTANTE
Basicamente lo mas importante para no renegar es:

* Respetar las estructuras para armar los datos de la forma que las escribi aca
* Añadir SIEMPRE a los elementos que tengan referencias a otros el cascade = CascadeType.ALL . Esto nos va a ahorrar problemas a la hora de cargar los datos.
* Para que levante los datos correctamente y directamente hay que usar EAGER en las FK del objeto que estoy levantando. digamos que mi Robo tiene un Vehiculo, bueno este lo traigo con EAGER, para que lo traiga inmediatamente (Ponerlo si no es Bidireccional). El LAZY se suele usar para traer colecciones. Esta todo el concepto medio hardcodeado pero mañana le preguntamos a gaston

**Relaciones Uno a Uno unidireccional:**

Relacion basica, el objeto tiene una referencia a otro, que desconoce de su existencia, igual comportamiento en el modelo relacional.

Codigo

**Clase Persona:**

`@OneToOne(cascade=CascadeType.ALL)`

`@PrimaryKeyJoinColumn`

`private Direccion direccion;`

Importante el uso del cascade, el @PrimaryKeyJoinColumn sirve para indicar al modelo relacional que la FK de la clase Persona sera una PK de la clase Direccion

**Guardar y cargar datos:**

Basta con persistir o traer la clase persona

**Relaciones Uno a Uno Bidireccional:**

Clase Persona:

`@OneToOne(cascade=CascadeType.ALL)`

`@PrimaryKeyJoinColumn`

`private Direccion direccion;`

Clase Direccion:

`@OneToOne(cascade=CascadeType.ALL)`

`@PrimaryKeyJoinColumn`

`private Persona persona;`

Esta es una de las formas, pero se puede ver que esto meteria referencias innecesarias en el modelo relacional, habrias 2 FK, no lo probe pero supongo que pasa algo asi. 

Conviene hacerlo asi:

**Persona:** 

`@OneToOne (mappedBy="persona")`

`private Direccion direccion;`

**Direccion:**

 `@OneToOne`

 `@JoinColumn (name="user")`

 `private User user;`

Fijense que esto lo que hace es tener una sola FK en la tabla Direccion, y al traer los datos de cualquiera, Hibernate sabe levantarme o uno o el otro.







