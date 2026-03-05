# WebAPI的URL设计

本项目仅提供简单的CRUD，且公开范围仅限公司内部，因此
URL设计规则保持最小限度。


| 处理             | HTTP方法 | URL                  |
|------------------|--------------|----------------------|
| 搜索             | GET          | `/<资源名>`      |
| 按ID获取 | GET          | `/<资源名>/<ID>` |
| 注册             | POST         | `/<资源名>`      |
| 更新(*)          | PUT          | `/<资源名>/<ID>` |
| 删除(*)          | DELETE       | `/<资源名>/<ID>` |



*: 本项目不使用。


## 路由示例

以下显示路由设置的具体示例。
本项目使用[JAX-RS的Path注解路由](https://nablarch.github.io/docs/LATEST/doc/application_framework/adaptors/router_adaptor.html#jax-rspath)。

```java
@Path("/client")
public class ClientAction {
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public List<Client> list(HttpRequest request, ExecutionContext context) {
      // 省略
    }

    @GET
    @Path("/{clientId}")
    @Produces(MediaType.APPLICATION_JSON)
    public Client show(HttpRequest request, ExecutionContext context) {
      // 省略
    }

    @POST
    @Valid
    @Consumes(MediaType.APPLICATION_JSON)
    public HttpResponse register(ClientForm form) {
      // 省略
    }

    @PUT
    @Path("/{clientId}")
    @Valid
    @Consumes(MediaType.APPLICATION_JSON)
    public HttpResponse update(ClientForm form) {
      // 省略
    }

    @DELETE
    @Path("/{clientId}")
    public HttpResponse delete(HttpRequest request, ExecutionContext context) {
      // 省略
    }
}
```
