## Instalacja serwera PostgreSQL.

Pierwszym krokiem jest instalacja serwera PostgreSQL zgodnie z [dokumentacją.](https://www.postgresql.org/download/linux/ubuntu/)

Następnie tworzymy odpowiedniego użytkownika(w naszym przypadku "bazydanych") oraz bazę danych northwind zgodnie z [dokumentacją.](https://wiki.postgresql.org/wiki/First_steps)

Dla ułatwienia instalujemy też aplikację PgAdmin przy pomocy komendy:

`sudo apt-get install pgadmin3`

## Przygotowanie bazy danych
Pobieramy dump bazy danych northwind dla PostgreSQL z [tego repozytorium.](https://github.com/pthom/northwind_psql/blob/master/northwind.sql)

Z katalogu w którym znajduje się plik northwind.sql wywołujemy:

`pgsql northwind < northwind.sql`

Nasza baza jest stworzona i gotowa do użycia.