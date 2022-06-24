## Rewrite benchmark SQL

### Motivation:

Shadingsphere support shadow db, I can use this feature to do online benchmark. but in that case, I must use double db resources, half the resource is never be used online, this lead to waste of resources. so I want to propose another feature. In this propose, I will add another extra field named `flag`, this table field is used as a flag to distinguish online request and benchmark request.

 
Shadingsphere shadow db feature route benchmark request to shadow db, meanwhile online request to default db. In this propose, Shadingsphere will rewrite the SQL, adding the `flag` table field to each SQL where clause, for example, if the raw SQL is 

```
SELECT primary_key, field_1, field_n 
FROM business_table 
WHERE primary_key='primary_value' AND (field_1='value_1' OR field_2='value_2')
```

When this is online request, I will rewrite the SQL into

```
SELECT primary_key, field_1, field_n 
FROM business_table 
WHERE primary_key='primary_value' AND (field_1='value_1' OR field_2='value_2') AND flag=0

```

Otherwise when this is benchmark request, I will rewrite the SQL into 

```

SELECT primary_key, field_1, field_n 
FROM business_table 
WHERE primary_key='primary_value' AND (field_1='value_1' OR field_2='value_2') AND flag=1

```

So benchmark can directly use production service cluster, never affect online db data, and I can delete benchmark data at any time. But this cause additional problem, I must add an unique index using primary key and this table field.


#### Changes:

Shardingsphere do not have suitable plugin point to achieve this feature, So I must make another plugin. In the `org.apache.shardingsphere.infra.context.kernel.KernelProcessor` class, the `rewrite` method can rewrite the request SQL to another format, but currently I do not have any way to extend this method, because in `org.apache.shardingsphere.driver.jdbc.core.statement.ShardingSphereStatement` class, the code in constructor function is below.

```
kernelProcessor = new KernelProcessor();
```

So I make an interface `IKernelProcessor `

```
public interface IKernelProcessor {

    ExecutionContext generateExecutionContext(final LogicSQL logicSQL, final ShardingSphereMetaData metaData, final ConfigurationProperties props);

    RouteContext route(final LogicSQL logicSQL, final ShardingSphereMetaData metaData, final ConfigurationProperties props);
    
    SQLRewriteResult rewrite(final LogicSQL logicSQL, final ShardingSphereMetaData metaData, final ConfigurationProperties props, final RouteContext routeContext);  

}

```

the current class `KernelProcessor` should implement this interface `IKernelProcessor `. I can write another implementation, and inject this implementation into `ShardingSphereStatement` constructor function. So I can implement this feature above.