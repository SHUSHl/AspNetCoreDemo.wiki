.Net Core 将之前Web.Config中的配置迁移到了appsettings.json文件中，并使用ConfigurationBuilder来读取这个配置文件。并可设置在配置文件变化以后，自动重新加载，这样可不用重启你的程序。

`var builder = new ConfigurationBuilder()`
 `.SetBasePath(env.ContentRootPath)`
 `.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)`
 `.AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)`
 `.AddEnvironmentVariables();`
# 配置信息读取
配置的读取要比以前方便很多，直接使用。在ConfigurationBuilder调用Build()方法以后，就可直接取值：

`Configuration = builder.Build();` 
`var value = Configuration["Section:Key"]`

当配置更新以后，使用Configuration["Section:Key"]得到的也是最新的值。

# 配置强类型
可以直接使用强类型，把配置文件转换成你的对象直接使用，只要对象的属性与配置中一一对应即可。

`services.Configure<DatabaseOption>(configuration.GetSection("Database"));`

然后在来在构造函数中注入

`public EntityFrameWorkConfigure(IOptions<DatabaseOption> dataBaseOption)`
 `{`
     `_dataBaseOption = dataBaseOption;`
 `}`

**注意**：IOptions<T>是单例的，即当你修改了appsettings.json也不会改变它的值，这样一定要重启你的程序才会更新。

## 使用IOptionsSnapshot<T>自动更新
如果你希望在使用强类型的时候，也可以自动更新你的配置而不用重启程序，你可以使用IOptionsSnapshot<T>

` public EntityFrameWorkConfigure(IOptionsSnapshot<DatabaseOption> dataBaseOption)`
 `{`
     `_dataBaseOption = dataBaseOption;`

 `}`

