ILiteSqlClient请定义成单例，不要重复new LiteSqlClient。

```C#
ILiteSqlClient _liteSqlClient = new LiteSqlClient(
    "Data Source=localhost;Port=3306;User ID=root;Password=123456;Initial Catalog=litesql_test;Charset=utf8mb4;SslMode=none;Allow User Variables=True;", 
    DBType.MySQL, 
    new MySQLProvider());
```
