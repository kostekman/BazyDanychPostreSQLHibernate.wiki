Używamy IDE IntelliJ IDEA, dlatego też wszystkie przykłady są opisane na jego podstawie.

Tworzymy nowy projekt Mavenowy, w pliku pom.xml są nam potrzebne następujące dependencje:

`<dependencies>`
      `<dependency>`
          `<groupId>org.hibernate</groupId>`
          `<artifactId>hibernate-core</artifactId>`
          `<version>5.2.1.Final</version>`
      `</dependency>`
      `<dependency>`
          `<groupId>org.postgresql</groupId>`
          `<artifactId>postgresql</artifactId>`
          `<version>42.1.4</version>`
      `</dependency>`
`</dependencies>`

Tworzymy pakiet edu.agh.bazyprojekt, w nim pakiety hibernateUtils, model oraz controller.

Tworzymy folder resources, a w nim plik hibernate.cfg.xml.
W pakiecie hibernateUtils tworzymy klasę HibernateSessionFactory, która zajmuje się tworzeniem i przechowywaniem Sesji z bazą danych.
