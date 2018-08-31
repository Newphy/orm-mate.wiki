Welcome to the orm-mate wiki!
# Orm-mate 

Orm伴侣的目的就是简化开发人员的工作量，尽量做到零配置
包括两个模板
* Mybatis伴侣 已实现
* Hibernate伴侣 待实现

## mybatis-mate

### 支持条件
* JDK1.7或以上
* Spring4.0及以上
* Mybatis3.0+

### 使用范例
`	<!-- 配置数据源 -->
	<bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" destroy-method="close">  
         <!-- 数据库基本信息配置 -->
         <property name="url" value="${jdbc.url}" />  
         <property name="username" value="${jdbc.username}" />  
         <property name="password" value="${jdbc.password}" />  
         <property name="driverClassName" value="${jdbc.driverClassName}" />  
	</bean> 
`




