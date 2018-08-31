Welcome to the orm-mate wiki!
# ORM-MATE 

ORM伴侣的目的就是简化开发人员的工作量，尽量做到零配置
包括两个模板
* Mybatis伴侣 已实现
* Hibernate伴侣 待实现

## mybatis-mate

### 必须条件
* JDK1.7或以上
* Spring4.0及以上
* Mybatis3.0+

### 应用限制
* 不支持联合查询
* 不支持联合主键
* 目前只支持mysql，oracle支持开发中

### 使用配置
```
<!-- 配置数据源 -->
<bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" destroy-method="close">  
   <property name="url" value="${jdbc.url}" />  
   <property name="username" value="${jdbc.username}" />  
   <property name="password" value="${jdbc.password}" />  
   <property name="driverClassName" value="${jdbc.driverClassName}" />  
</bean> 

<!-- 配置sessionFactory -->
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource" />
</bean>

<!-- Mapper 配置 -->
<bean class="cn.newphy.orm.mybatis.spring.MapperScannerConfigurer">
    <!-- mapper包配置，如果有的话 -->
    <property name="basePackage" value="cn.newphy.orm.demo.mapper" />
    <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory" />
    <!-- 默认表格前缀 -->
    <property name="tableNamePrefix" value="t_" />
</bean>
```
以上就是配置的全部内容了，接下来看看EntityDao的使用
### EntityDao的注入
EntityDao可根据操作的实体类型进行注入，且不需要在配置文件中进行配置
```
@Service
public class AttestServiceImpl implements AttestService {

    @Autowired
    private EntityDao<Attest> attestDao;
    @Autowired
    private EntityDao<User> userDao;

    @Override public void save(Attest attest) {
        attestDao.save(attest);
    }
}
```
### EntityDao的增删改查
EntityDao<User>的新增
```
// 单对象新增
userDao.save(user);

// 批量新增
userDao.batchSave(users)
```
EntityDao<User>的修改
```
// 单对象修改
userDao.update(user);

// 批量修改
userDao.batchUpdate(users)

// 乐观更新（如果没有配置@Version注解，将默认将version属性视为版本字段）
// 如果乐观更新失败，将抛OptimisticLockingFailureException异常
userDao.updateOptimistic(user)
```
EntityDao<User>的删除
```
// 单对象删除
userDao.delete(user);

// 批量删除
userDao.batchDelete(users)

// 单独主键删除
userDao.deleteById(id)
```
EntityDao<User>的查询
```
// 根据属性获取任意一个
User user = userDao.getOneBy("name", "张飞");

// 根据属性获取唯一一个，如果存在多个，将抛IncorrectResultSizeDataAccessException异常
User user = userDao.getUniqueBy("name", "张飞");

// 根据对象模板获取
User user = userDao.getOneByTemplate(tempalte);

// 根据多属性参数获取列表，并排序
List<User> users = userDao.listBy(
    new String[]{"gender", "status"}, 
    new Object[]{1, 1}, 
    Order.asc("name"));

// 根据多属性参数分页列表，并排序，总数分页模式，可以获取总页数和总记录数
PageRequest pageable = new PageRequest(0, 10, PageMode.TOTAL);
Page<User> users = userDao.pageBy(
      pageable,
      new String[]{"gender", "status"},
      new Object[]{user.getGender(), user.getStatus()},
      Order.asc("name"));

// 无尽模式分页请求，不需要总页数和记录总数
PageRequest pageable = new PageRequest(0, 10, PageMode.INFINITE);
。。。

// 根据属性值获取记录数
int count = userDao.countBy("name", "张飞");
```

### 查询器EntityQuery的使用
可由EntityDao.query()创建查询器用于稍复杂查询场景
```
// 采用链式调用风格
List<User> list = userDao.query()
    .eq("gender", 1)
    .eq("status", 2)
    .ge("level", 0)
    .between("birthday", DateUtils.addDays(new Date(), -100), new Date())
    .orderDesc("name")
    .limit(3, 2)
    .list();
```
include或exclude字段
```
// include说明只需要查询设定的属性字段
List<User> list = userDao.query()
    .include("name", "loginName", "loginTime")
    .eq("status", 2)
    .list();

// exclude说明查询所有字段，但是排除指定的属性字段
List<User> list = userDao.query()
    .exclude("faceIcon")
    .eq("status", 2)
    .list();
```
采用模板查询
```
// 采用模板查询接口更能确定字段的名称
// template的setter类似查询器的eq操作，template的getter操作类似查询器的include操作
List<User> list = userDao.query().queryTemplate(new QueryTemplate<User>() {
	@Override 
	public void process(User template) {
		template.setGender(1);
		template.setStatus(2);
		template.getId();
		template.getName();
	}
}).ge("level", 0)
	.between("birthday", DateUtils.addDays(new Date(), -100), new Date())
	.orderDesc("name")
	.limit(4)
	.list();
```
// in 操作
```
// in操作可接受数组或Collection
List<User> list = userDao.query()
		.in("loginName", new String[]{"ZhangFly", "ZhangFlyctYw"})
		.orderAsc("name")
		.list();
```
// like 操作
```
// like操作需要自己指定左匹配还是右匹配，或者全匹配
List<User> list = userDao.query()
	.like("loginName", "ZhangFly%")
	.orderAsc("name")
	.list();
```
// like 操作
```
// like操作需要自己指定左匹配还是右匹配，或者全匹配
List<User> list = userDao.query()
	.like("loginName", "ZhangFly%")
	.orderAsc("name")
	.list();
```

// distinct和group by
```
List<User> users = userDao.query()
	.distinct()
	.include("province")
	.eq("level", 1)
	.orderAsc("province")
	.List();

List<User> page = userDao.query()
	.include("province", "city")
        .eq("level", 1)
	.groupBy("province", "city")
	.list();
```
// 多样化的输出结果
```
// 查询任意一个
User user = userDao.query()
	.include("name", "loginName")
	.eq("level", 0)
	.groupBy("name")
	.orderAsc("name")
	.one();

// 查询唯一一个
User user = userDao.query()
	.eq("name", "张飞")
	.unique();
	
// 查询数量
int count = userDao.query()
	.eq("level", 3)
	.count();
```

### 更新器EntityUpdate的使用
可由EntityDao.update()创建更新器用于稍复杂更新场景
```
// set为设置属性值
int c = userDao.update()
	.set("status", 1)
	.eq("gender", 1)
	.eq("status", 2)
	.ge("level", 1)
	.update();

// UpdateTemplate中setter为set操作，QueryTemplate中的setter为where操作
int c = userDao.update().updateTemplate(new UpdateTemplate<User>() {
	@Override 
	public void process(User template) {
		template.setLevel(2);
		template.setRemark("活动升级");
	}
}).queryTemplate(new QueryTemplate<User>() {
	@Override 
	public void process(User template) {
		template.setGender(1);
		template.setStatus(2);
	}
}).update();

// 乐观锁更新，同样更新失败会抛异常
int c = userDao.update().
	set("level", 2)
	.updateOptimistic(user.getId(), user.getVersion());
```