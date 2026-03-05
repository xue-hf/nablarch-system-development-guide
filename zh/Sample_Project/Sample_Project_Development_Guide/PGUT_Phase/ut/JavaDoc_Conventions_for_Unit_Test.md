# 单元测试的Javadoc规范

## 类的Javadoc

请记载「< 测试目标类名 >的测试。」。

### 示例

```
/**
 * ProjectService的测试。
 */
class ProjectServiceTest {
    // ...
}
```

## 方法的Javadoc
请记载能够理解确认什么的测试的注释。

### 示例

```
class ProjectServiceTest {

    private ProjectService sut;
    
    /**
     * 测试1件搜索处理是否可以正常调用。
     */
    @Test
    void test() {
        sut = new ProjectService(new DaoStub() {
            @Override
            public <T> T findById(Class<T> entityClass, Object... id) {
                Organization organization = new Organization();
                organization.setOrganizationName("aaa");
                return (T) organization;
             }
        });

        //执行测试目标
        Organization organization = sut.findOrganizationById(1);
        assertThat(organization.getOrganizationName(), is("aaa"));
    }
}
```
