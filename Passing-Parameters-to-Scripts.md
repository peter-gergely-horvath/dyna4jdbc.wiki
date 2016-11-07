Parameters can be passed via java.sql.PreparedStatement#setXXXX(...) methods: the values set will be visible as variables named parameter1, parameter2 and so on.

The following sample demonstrates passing two String parameters to a JavaScript script, which them simply echos them with after a formatting header. 

