# Getting started

HerdDB has born to be a JVM-Embedded database, so maybe the best option to start playing with it with a Java program.
Actually only the JDBC API is in use in production and the "internal" API is very likely to change from version to version.

    try (HerdDBEmbeddedDataSource dataSource = new HerdDBEmbeddedDataSource();) {
            try (Connection con = dataSource.getConnection();
                    Statement statement = con.createStatement();) {
                    statement.execute("CREATE TABLE mytable (key string primary key, name string)");
                        try (PreparedStatement ps = con.prepareStatement("INSERT INTO mytable(key,name) values(?,?)")) {
                                ps.setString(1,"foo");
                                ps.setString(2,"bar");
                            ps.executeUpdate();
                    } 
    }

# Running HerdDB server

You can start by using [docker](https://github.com/diennea/herddb/tree/master/herddb-docker).

Or just download a [release](https://github.com/diennea/herddb/releases), unzip the package and run
    bin/service server start
    tail -f server.server.log

In order to use the command line interface use

    bin/herddb-cli.sh -x jdbc:herddb:server:$(hostname):7000 -q "select * from sysnodes"

or to use the interactive console:

    bin/herddb-cli.sh -x jdbc:herddb:server:$(hostname):7000 -sc

This way you will connect to HerdDB using the JDBC driver and the JDBC URL: `jdbc:herddb:server:myserver.name:7000`

    try (Connection connection = DriverManager.getConnection("jdbc:herddb:server:localhost:7000?", "myuser", "mypassword");
                        Statement statement = connection.createStatement();
                        ResultSet rs = statement.executeQuery("SELECT * FROM SYSTABLES")) {
                    assertTrue(rs.next());
    }

If you need to setup a datasource you should at least use this properties:

* JDBC Driver: *herddb.jdbc.Driver*
* JDBC URL: *jdbc:herddb:server:$(hostname):7000*
* Default username: *sa*
* Default password: *hdb*

The standalone JDBC Driver is named: *herddb-jdbc-VERSION-uber.jar* and it contains the HerdDB client runtime and all the needed dependencies (like Netty and ZookKeeper)