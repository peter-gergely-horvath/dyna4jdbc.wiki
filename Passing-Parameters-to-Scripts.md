Parameters can be passed via `java.sql.PreparedStatement#setXXXX(...)` methods: the values set will be visible as variables named according to the index: `parameter1`, `parameter2` and so on.

The following sample demonstrates passing two String parameters to a JavaScript script, which them simply echos them with after a formatting header. 

```javascript
package com.github.dyna4jdbc.samples;

import java.sql.*;

/**
 * @author Peter Horvath
 */
public class EchoParameterDemo {

    private static final String JAVASCRIPT_SCRIPT = ""
            + "	print('Message::');                                                      			\n"
            + "	print(parameter1);                                                      			\n"
            + "	print(parameter2);                                                      			\n";


    public static void main(String[] args) throws SQLException {
        try (Connection connection = DriverManager.getConnection("jdbc:dyna4jdbc:scriptengine:JavaScript")) {

            try (PreparedStatement preparedStatement = connection.prepareStatement(JAVASCRIPT_SCRIPT)) {

                preparedStatement.setString(1, "Hello");
                preparedStatement.setString(2, "World");

                ResultSet resultSet = preparedStatement.executeQuery();
                printResultSetWithHeaders(resultSet);
            }
        }
    }

    private static void printResultSetWithHeaders(ResultSet rs) throws SQLException {
        ResultSetMetaData metaData = rs.getMetaData();
        final int columnCount = metaData.getColumnCount();

        for (int i = 1; i <= columnCount; i++) {
            String columnLabel = metaData.getColumnLabel(i);
            int columnDisplaySize = metaData.getColumnDisplaySize(i);
            String formatStr = "%" + columnDisplaySize + "s | ";
            System.out.format(formatStr, columnLabel);
        }
        System.out.println();

        for (int i = 1; i <= columnCount; i++) {
            int columnDisplaySize = metaData.getColumnDisplaySize(i);
            String formatStr = "%" + columnDisplaySize + "s | ";
            System.out.format(String.format(formatStr, "").replace(' ', '-'));
        }
        System.out.println();

        while (rs.next()) {

            for (int i = 1; i <= columnCount; i++) {
                int columnDisplaySize = metaData.getColumnDisplaySize(i);
                String formatStr = "%" + columnDisplaySize + "s | ";
                System.out.format(formatStr, rs.getString(i));
            }
            System.out.println();
        }
    }
}
```


