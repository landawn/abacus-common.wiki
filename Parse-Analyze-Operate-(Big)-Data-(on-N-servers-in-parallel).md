With the APIs provided in [CSVUtil](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/CSVUtil_view.html)(load/import/export/parse/...), [JdbcUtil](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/JdbcUtil_view.html)(extractData/importData/parse/copy/...), [IOUtil](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/IOUtil_view.html)(parse/read/write/...), [DataSet](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/DataSet_view.html)(count/filter/join/group/merge/...), [N](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/N_view.html)(...), [JSONParser](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/JSONParser_view.html)/[XMLParser](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/XMLParser_view.html) and Lambad/[Stream](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Stream_view.html) in Java 8, It's super easy/fast to parse/analyze/operate GB/TB data stored in files (with format: CSV/JSON/XML/...) or database in single/multiple machines. [RemoteExecutor](https://cdn.staticaly.com/gh/landawn/abacus-da/master/docs/RemoteExecutor_view.html) is designed to run the Big/Heavy data processes on N servers in parallel.

```java
// export the account data to CSV file from database
CSVUtil.exportCSV(file, conn, sql, 0, 1000, true, true);

// load data from CSV file.
DataSet dataset = CSVUtil.loadCSV(Account.class, file);

//find out all the account with first name ended with "6".
DataSet account6 = dataset.filter("first_name", (String fn) -> fn.endsWith("6"));

// group by last name and count it.
DataSet groupedAccount6 = account6.groupBy("last_name", "last_name", "count", Collectors.counting());

// save the result into CSV
File out = new File("./unittest/result.csv");
groupedAccount6.toCSV(out);
```