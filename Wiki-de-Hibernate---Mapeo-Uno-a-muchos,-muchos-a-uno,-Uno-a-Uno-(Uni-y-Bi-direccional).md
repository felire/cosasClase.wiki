Hay dos formas de pensar un mapeo de los que nombro en el titulo, **unidireccional** o **bidireccional**, este concepto no depende de como lo traslade a la base de datos, sino que depende de como lo modele en mi modelado de objetos.

**unidireccional**: Aca un objeto conoce a un objeto o a muchos, pero el otro no tiene nocion de su existencia, no lo conoce.
**bidireccional**: Aca un objeto puede conocer a un objeto y el otro a su vez conocerlo a el. Tambien puede conocer instancias de muchos objetos y que todos estos lo conozcan.

**Cada tipo de mapeo: Uno a muchos, muchos a uno, Uno a Uno puede ser unidireccional o bidireccional.**

**Uno a muchos unidireccional:**

En Objetos:

El objeto Robo tiene una lista de Eventos, pero ningun objeto Evento conocera a un robo.

En el modelo relacional:

Ningun registro Robo tiene conocimiento del Evento. Muchos registros Evento conocen al registro Robo al cual referencian.

******Codigo:******

******Clase Robo: ******

```@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY) ```
```@JoinColumn(name="roboId")```
```private List<Evento> eventos;```

Aca, definimos antes de declarar la lista:
```@OneToMany``` : Indica que la relacion sera de uno a muchos, yo Robo, conozco a muchos eventos.
```cascade = CascadeType.ALL, fetch = FetchType.LAZY``` son los parametros por defecto, no son necesarios.
```@JoinColumn(name="roboId")``` : Esto indica que la tabla Evento, tendra una Foreign Key (FK) con el nombre roboId, que referencia a un registro Robo.

Con esto evitamos que la clase Evento tenga que tener un atributo Roboy logramos una referencia unidireccional.

******Guardar Datos con mapeo uno a muchos Unidireccional:******

Para este manejo de datos, basta con hacer:

```Robo robo = new Robo("Obviamos datos para el ejemplo");``` . Simulemos que en este caso el robo solo conoce eventos
```evento1 = new Evento(...);```
```evento2 = new Evento(...);```
```...```
```eventos.add(evento1);```
```...```
```robo.setEventos(eventos);```

```EntityManager entityManager = PerThreadEntityManagers.getEntityManager();```
```EntityTransaction tx = entityManager.getTransaction();```
```tx.begin();```
```entityManager.persist(robo);```
```tx.commit();```

En esta relacion con solo persistir el robo, Hibernate entiende que queremos persistir los Eventos.

******Cargar datos con mapeo uno a muchos Unidireccional:******
Basta con hacer:

```EntityManager entityManager = PerThreadEntityManagers.getEntityManager();```
```Robo robo = entityManager.find(Robo.class,1l); ```

Hibernate nos entiende y levanta toda la estructura.





