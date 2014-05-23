# Installing PostgreSQL

1. **Install PostgreSQL** with `sudo port install postgresql93`.
_This will install PostgreSQL 9.3.4, check the [list of ports](https://www.macports.org/ports.php?by=name&substr=postgresql) for installing a different release._
2. **Install pg gem** with `gem install pg -- --with-pg-config=/opt/local/lib/postgresql93/bin/pg_config`

# Installing Redis
1. **Install redis** with `sudo port install redis`
2. **Run redis server** with `redis-server`
