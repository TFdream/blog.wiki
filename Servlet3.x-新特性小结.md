
## Servlet3.0 新特性
Servlet3.0支持以下几个主要特性：
* 异步Servlet
* 注解配置
* 可插拔性(pluggability)支持
* ServletContext运行时动态部署
* 支持上传文件
* 非阻塞IO

##  Servlet3.1 新特性

## 1. 异步Servlet
从Servlet3.0开始，具备异步请求响应编程模型。即servlet实例所在线程可以不用等待response写返回，而直接释放serlvet线程，因为有些response有比较大的开销，可能会消耗过大的时间，造成线程阻塞，比如等待JDBC连接，等待网络请求等。

### 如何开启子线程
1. 使用线程池
```
public class DemoServlet extends HttpServlet {
    private final AtomicInteger counter = new AtomicInteger(1);
    private ExecutorService pool = Executors.newFixedThreadPool(5);

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        this.doGet(req, resp);
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        int seq = counter.getAndIncrement();
        System.out.println("收到请求:"+seq);
        final AsyncContext context = req.startAsync();
        context.setTimeout(10*1000);
        //1.开启异步线程
        pool.execute(new Runnable() {
            @Override
            public void run() {

                sleep(2000);

                context.complete();
            }
        });
    }
}
```

2. 不采用线程池
```
public class FooServlet extends HttpServlet {
    private final AtomicInteger counter = new AtomicInteger(1);

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        this.doGet(req, resp);
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        int seq = counter.getAndIncrement();
        System.out.println("收到请求:"+seq);
        final AsyncContext context = req.startAsync();
        context.setTimeout(10*1000);
        //1.开启异步线程
        context.start(new Runnable() {
            @Override
            public void run() {

                sleep(2000);
                context.complete();
            }
        });
    }
}
```

web.xml
```
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
		 http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">

    <display-name>Servlet 3.1 Demo</display-name>

    <filter>
        <filter-name>characterEncodingFilter</filter-name>
        <filter-class>com.mindflow.servlet3.demo.filter.CharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
        <init-param>
            <param-name>forceEncoding</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>characterEncodingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <servlet>
        <servlet-name>DemoServlet</servlet-name>
        <servlet-class>com.mindflow.servlet3.demo.servlet.DemoServlet</servlet-class>
    </servlet>
    <servlet>
        <servlet-name>FooServlet</servlet-name>
        <servlet-class>com.mindflow.servlet3.demo.servlet.FooServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>DemoServlet</servlet-name>
        <url-pattern>/demo</url-pattern>
    </servlet-mapping>
    <servlet-mapping>
        <servlet-name>FooServlet</servlet-name>
        <url-pattern>/foo</url-pattern>
    </servlet-mapping>
    
    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```


