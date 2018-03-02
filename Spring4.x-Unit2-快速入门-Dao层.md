# 持久层

持久层负责数据的访问与操作，DAO类被上层的业务调用。Spring本身支持多种流行的ORM框架，这里使用Spring JDBC作为持久层的实现技术。

## UserDao

    package com.smart.dao;
    import com.smart.domain.User;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.jdbc.core.JdbcTemplate;
    import org.springframework.jdbc.core.RowCallbackHandler;
    import org.springframework.stereotype.Repository;
    import java.sql.ResultSet;
    import java.sql.SQLException;
    
    //使用Spring JDBC 方式实现DAO类
    @Repository  //通过Spring注解定义一个DAO ,需要注入依赖包spring-context
    public class UserDao
    {
        private JdbcTemplate jdbcTemplate;//需要注入依赖包spring-jdbc
    
        //根据用户名查询用户的SQL语句
        private final static String UPDATE_LOGIN_INFO_SQL = "UPDATE t_user SET"+
                "last_visit=?,last_ip=?,credits=? WHERE user_id=?";
    
        private final static  String QUERY_BY_USERNAME = "SELECT user_id,user_name,credits"
                + "FROM t_user WHERE user_name =?";
    
        private final static String MATCH_COUNT_SQL = "SELECT count(*) FROM t_user" +
                "WHERE user_name =? and password=? ";
    
        @Autowired  //自动注入JdbcTemplate的Bean
        public void setJdbcTemplate(JdbcTemplate jdbcTemplate)
        {
            this.jdbcTemplate = jdbcTemplate;
        }
        //getMatchCount根据用户名和密码获取匹配的用户数，等于1则代表用户名/ 密码正确，等于0表示错误
        //这是最简单的用户身份认证方式
        public int getMatchCount(String userName,String password)
        {
            return jdbcTemplate.queryForObject(MATCH_COUNT_SQL, new Object[]{userName,password},Integer.class);
        }
        //通过JdbcTemplate 的支持，我们可以轻松实现UserDao的另外两个接口
        //使用findUserByUserName()方法来根据用户名获取User对象
        public User findUserByUserName(final String userName)
        {
            final User user = new User();
            jdbcTemplate.query(QUERY_BY_USERNAME, new Object[]{userName},
                    //匿名类方式实现的回调函数
                    new RowCallbackHandler()
                    {
                        public void processRow(ResultSet rs) throws SQLException
                        {
                            user.setUserId(rs.getInt("user_id"));
                            user.setUserName(userName);
                            user.setCredits(rs.getInt("credits"));
                        }
                    });
            return user;
        }
        public void updateLoginInfo(User user){
            jdbcTemplate.update(UPDATE_LOGIN_INFO_SQL,new Object[] {user.getLastVisit(),
            user.getLastIp(),user.getCredits(),user.getUserId()});
        }
    
    }
    

- getMatchCount():根据用户名和密码获取匹配的用户数。等于1表示用户名/密码正确；等于0表示用户名或密码错误（这是最简单的用户身份认证方法，在实际应用中需要采用诸多密码加密等安全策略）
- findUserByUserName():根据用户名获取User对象。
- updateLoginInfo():更新用户积分、最后登录及IP  
###   @Repository
在spring 2.5后，可以使用注解的方式定义Bean。较XML配置方式，注解的方式简单性非常明显。

这里使用了一个@Repository定义了一个Dao Bean。

它用于将数据访问层 (DAO 层 ) 的类标识为 Spring Bean。具体只需将该注解标注在 DAO类上即可。同时，为了让 Spring 能够扫描类路径中的类并识别出 @Repository 注解，需要在 XML 配置文件中启用Bean 的自动扫描功能，这可以通过context:component-scan/实现。

    // 首先使用 @Repository 将 DAO 类声明为 Bean 
     package bookstore.dao; 
     @Repository 
     public class UserDaoImpl implements UserDao{ …… } 
    
     // 其次，在 XML 配置文件中启动 Spring 的自动扫描功能
     <beans … > 
        ……
     <context:component-scan base-package=”bookstore.dao” /> 
    ……
     </beans> 

如此，我们就不再需要在 XML 中显式使用 <bean/> 进行Bean 的配置。Spring 在容器初始化时将自动扫描 base-package 指定的包及其子包下的所有 class文件，所有标注了 @Repository 的类都将被注册为 Spring Bean。

为什么 @Repository 只能标注在 DAO 类上呢？这是因为该注解的作用不只是将类识别为Bean，同时它还能将所标注的类中抛出的数据访问异常封装为 Spring 的数据访问异常类型。 Spring本身提供了一个丰富的并且是与具体的数据访问技术无关的数据访问异常结构，用于封装不同的持久层框架抛出的异常，使得异常独立于底层的框架。

Spring 2.5 在 @Repository的基础上增加了功能类似的额外三个注解：@Component、@Service、@Constroller，它们分别用于软件系统的不同层次：

- @Component 是一个泛化的概念，仅仅表示一个组件 (Bean) ，可以作用在任何层次。
- @Service 通常作用在业务层，但是目前该功能与 @Component 相同。
- @Constroller 通常作用在控制层，但是目前该功能与 @Component 相同。

通过在类上使用 @Repository、@Component、@Service 和 @Constroller 注解，Spring会自动创建相应的 BeanDefinition 对象，并注册到 ApplicationContext 中。这些类就成了 Spring受管组件。这三个注解除了作用于不同软件层次的类，其使用方式与 @Repository 是完全相同的。
