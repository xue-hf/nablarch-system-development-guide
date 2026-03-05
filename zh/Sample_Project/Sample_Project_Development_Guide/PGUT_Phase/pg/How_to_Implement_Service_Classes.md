# Service类的实现方法

Service类是实现业务逻辑的类。  
这里介绍Service类在所有处理方式下的通用主题。

## Service类的实现方针

在单元测试时，需要能够用存根替换数据库访问部分的实现。  
作为实现手段，在Service类的构造函数中初始化DaoContext类，并使用它进行数据库访问。

DaoContext类是Nablarch在UniversalDao类内部使用的类。 
UniversalDao类是一个无需实例化即可使用的类，在单元测试时无法替换，因此采用这种方法。

## Service类的实现方法

### 构造函数的实现

示例如下。

````java
public class ProjectService  {
    private final DaoContext universalDao;

    //※1
    public ProjectService() {
        //※2
        this(DaoFactory.create());
    }

    //※3
    ProjectService(DaoContext universalDao) {
        this.universalDao = universalDao;
    }
// 省略以下
}
````
※1 生产代码使用此构造函数初始化Service类的实例。  
※2 DaoFactory类是存在于proman-common项目中的类。  
※3 测试代码使用此构造函数初始化Service类的实例。

### 使用DaoContext进行数据库访问的实现

示例如下。

````java
public class ProjectService  {
    private final DaoContext universalDao;
    //省略中间部分
    public List<Organization> findAllDivision() {
        return universalDao.findAllBySqlFile(Organization.class, "FIND_ALL_DIVISION");
    }
// 省略以下
}
````

## Service类的使用方法

### 生产代码

使用无参构造函数进行实例化。

示例如下。

````java
public class ProjectSearchAction {
    //省略中间部分
    public HttpResponse search(HttpRequest request, ExecutionContext context) {
        //省略中间部分
        ProjectService searchService = new ProjectService();
        EntityList<ProjectWithOrganizationSearchResultDto> searchList
            = searchService.findProjectWithOrganizationByCondition(searchCondition);
        //省略中间部分
    }
    //省略中间部分
}
````


### 测试代码

使用带参构造函数将DaoContext类替换为存根进行实例化。

示例如下。

````java
public class ProjectServiceTest {

    private ProjectService sut;
    @Test
    public void test() {
        sut = new ProjectService(new DaoStub() {
            @Override
            public <T> T findById(Class<T> entityClass, Object... id) {
                Organization organization = new Organization();
                organization.setOrganizationName("aaa");
                return (T) organization;
            }
        });
        Organization organization = sut.findOrganizationById(1);
        assertThat(organization.getOrganizationName(), is("aaa"));
    }
}
````
