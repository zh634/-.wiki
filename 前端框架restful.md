主要思想：
通过参数配置将资源和uri绑定，根据客户端不同提交的方法执行不同的操作
例如：

    HTTP GET ：读取/列出/检索单个或资源集合。
    HTTP POST ：新建资源。
    HTTP PUT ：更新现有资源或资源集合。
    HTTP DELETE ：删除资源或资源集合。

##使用方法(类比mvc)
1.新建资源类（服务类）
2.新建参数类 （实现将资源和uri绑定）


## 用到的依赖

    服务器：jersey-server.jar 、jersey-Container-servlet-core.jar、jersey-container-servlet.jar、javax.ws.rs-api-2.0.jar

    客户端：jersey-client.jar

    common：jersey-common.jar

    json支持：在Jersey2.0中需要使用 Jackson1.9 才能支持json。


## 参数传递问题
### para
### 一个大型的server中，因为参数的多变，参数结构的调整都会因为以上几种方式而遇到问题，这时可以考虑使用 @Context 注释，并获取UriInfo实例，
```@GET
public String get(@Context UriInfo ui) {
    MultivaluedMap<String, String> queryParams = ui.getQueryParameters();
    MultivaluedMap<String, String> pathParams = ui.getPathParameters();
}

```
```
@Path("/user")
public class UserResource {
  @POST
  @Produces("application/json")
  public OptionResult create(@BeanParam User user) {
    ...
  }

```
}

JAX-RS支持使用JAXB（Java API for XML Binding）将JavaBean绑定到XML或JSON，反之亦然。JavaBean必须使用 @XmlRootElement 标注，没有
@XmlElement 注释的字段将包含一个名称与之相同的XML元素，如下
