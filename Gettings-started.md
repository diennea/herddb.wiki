# Getting started

HerdDB has born to be a JVM Embedded database, so maybe the best option to start playing with it with a Java program.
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

`    }`
`
