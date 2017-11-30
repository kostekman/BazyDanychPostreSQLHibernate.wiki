IntelliJ IDEA posiada wbudowane narzędzie do tworzenia modelu na podstawie schematu bazy danych.

W tym celu klikamy View -> Tool Windows -> Persistance 
Następnie na naszym projekcie w oknie Persitance wybieramy Generate Persistence Mapping -> By Database Schema

Po usunięciu błędów(pomaga zamienienie klasy z Object na String) oraz zmianie nazw pól na CamelCase generowane są klasy modelu, oraz uzupełniana jest konfiguracja w hibernate.cfg.xml:

        <mapping class="edu.agh.bazyprojekt.model.Category"/>
        <mapping class="edu.agh.bazyprojekt.model.CustomerDemo"/>
        <mapping class="edu.agh.bazyprojekt.model.Customer"/>
        <mapping class="edu.agh.bazyprojekt.model.Employee"/>
        <mapping class="edu.agh.bazyprojekt.model.OrderDetails"/>
        <mapping class="edu.agh.bazyprojekt.model.Order"/>
        <mapping class="edu.agh.bazyprojekt.model.Product"/>
        <mapping class="edu.agh.bazyprojekt.model.Region"/>
        <mapping class="edu.agh.bazyprojekt.model.Shipper"/>
        <mapping class="edu.agh.bazyprojekt.model.Supplier"/>
        <mapping class="edu.agh.bazyprojekt.model.Territory"/>
        <mapping class="edu.agh.bazyprojekt.model.Usstate"/>

