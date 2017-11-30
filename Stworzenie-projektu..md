Używamy IDE IntelliJ IDEA, dlatego też wszystkie przykłady są opisane na jego podstawie.

Tworzymy nowy projekt Mavenowy, w pliku pom.xml są nam potrzebne następujące dependencje:

`<dependencies>
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-core</artifactId>
            <version>5.2.1.Final</version>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.1.4</version>
        </dependency>
    </dependencies>`

Tworzymy pakiet edu.agh.bazyprojekt, w nim pakiety hibernateUtils, model oraz controller.

Tworzymy folder resources, a w nim plik hibernate.cfg.xml.
W pakiecie hibernateUtils tworzymy klasę HibernateSessionFactory, która zajmuje się tworzeniem i przechowywaniem Sesji z bazą danych.

W pliku hibernate.cfg xml uzupełniamy properties które posłużą do dostępu do naszej bazy danych:
`<property name="connection.username">bazydanych</property>
        <property name="connection.password">bazydanych</property>
        <property name="connection.driver_class">org.postgresql.Driver</property>
        <property name="connection.url">jdbc:postgresql://localhost:5432/northwind</property>
        <property name="dialect">org.hibernate.dialect.PostgreSQL9Dialect</property>`

Aby przy uruchomieniu programu baza danych nie tworzyła się od nowa ustawiamy
`<property name="hbm2ddl.auto">update</property>`

Inne podstawowe ustawienia których używamy to:
`<property name="connection.pool_size">1</property>
        <property name="current_session_context_class">thread</property>`

Aby ograniczyć output do konsoli wyłączyliśmy pisanie zapytań SQL:
`<property name="connection.pool_size">1</property>
        <property name="current_session_context_class">thread</property>`

W klasie HibernateSessionFactory tworzymy nową sesję przy starcie programu:
`private static final SessionFactory sessionFactory;
    private static final ServiceRegistry serviceRegistry;

    static {

        serviceRegistry = new StandardServiceRegistryBuilder().configure().build();

        sessionFactory = new MetadataSources(serviceRegistry).buildMetadata().buildSessionFactory();

    }`

W tym momencie jesteśmy przy starcie programu łączymy się z bazą danych, jednak nie mamy zmapowanych żadnych encji.
