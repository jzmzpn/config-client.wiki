Welcome to the config-client wiki!

    因为spring cloud config的服务端和客户端比较简单，分析后比较容易模仿


自定义客户端配置中心请求

分为两部分：

1.源码分析

### 配置：`spring.cloud.config.xxxx=`

spring cloud config 客户端实现时需要通过以下配置去定义spring cloud config的基础配置信息（以下只是spring cloud config的其中两个配置）

    spring.cloud.config.profile=dev
    spring.cloud.config.label=master

如果是使用过spring boot通过`@ConfigurationProperties`自定义配置信息，那么我们就可以很容易地发现`spring.cloud.config`是不是存在一个XXXXProperties的配置类与之对应（是不是可以认为，spring cloud 在实现时，对应配置的定义都有一个XXXXProperties类与之对应，这样我们以后在学习中，都可以想到配置对应的类）。通过搜索可以发现`spring cloud config`配置对应的类为`ConfigClientProperties`：

    @ConfigurationProperties("spring.cloud.config")
    public class ConfigClientProperties {
        public static final String PREFIX = "spring.cloud.config";
        public static final String TOKEN_HEADER = "X-Config-Token";
        public static final String STATE_HEADER = "X-Config-State";
        public static final String AUTHORIZATION = "authorization";
        private boolean enabled = true;
        private String profile = "default";
        @Value("${spring.application.name:application}")
        private String name;
        private String label;
        private String username;
        private String password;
        //当我们不配置对应的uri时，默认会使用localhost:8888
        private String[] uri = new String[]{"http://localhost:8888"};
        private ConfigClientProperties.Discovery discovery = new ConfigClientProperties.Discovery();
        private boolean failFast = false;
        private String token;
        private int requestReadTimeout = 185000;
        private boolean sendState = true;
        private Map<String, String> headers = new HashMap();

        private ConfigClientProperties() {
        }
        省略其他代码...
    }

当我们不配置对应的uri信息时，它将默认使用`http://localhost:8888`作为配置中心的请求路径

### 启动：`spring.factories`

首先，查询spring cloud config文档的[7.8.2 Providing A Custom RestTemplate](http://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html#_jdbc_backend)，这里是告诉我们如何去自定义一个`RestTemplate`，以下是它的原文

    In some cases, you might need to customize the requests made to the config server from the client. Typically, doing so involves passing special Authorization headers to authenticate requests to the server. To provide a custom RestTemplate:

    1.Create a new configuration bean with an implementation of PropertySourceLocator, as shown in the following example:CustomConfigServiceBootstrapConfiguration.java. 

    @Configuration
    public class CustomConfigServiceBootstrapConfiguration {
        @Bean
        public ConfigServicePropertySourceLocator configServicePropertySourceLocator() {
            ConfigClientProperties clientProperties = configClientProperties();
            ConfigServicePropertySourceLocator configServicePropertySourceLocator =  new ConfigServicePropertySourceLocator(clientProperties);
            configServicePropertySourceLocator.setRestTemplate(customRestTemplate(clientProperties));
            return configServicePropertySourceLocator;
        }
    }
    2.In resources/META-INF, create a file called spring.factories and specify your custom configuration, as shown in the following example: ### spring.factories. 

    org.springframework.cloud.bootstrap.BootstrapConfiguration = com.my.config.client.CustomConfigServiceBootstrapConfiguration

这里只有有两步：

1).创建一个`Configuration`->ConfigServicePropertySourceLocator，并且创建一个实现了`PropertySourceLocator`接口的`Bean`

2).创建一个spring.factories的文件，并指定我们自定义的配置，如上所示，然后放到`resources/META-INF`（一般我们项目里是没有这个文件夹的，需要自已创建）

    补充：spring.factories的作用:
    `spring.factories`的作用其实和spring的加载有关，在`spring.factories`中可以去定义一些启动时加载的Configuration，
    下面简单地来看一下spring的执行上步骤。（感觉代码贴得有点多，最好自己去学习一下spring boot，并且单步去调试看一下，运行结果不会骗人）

    a.SpringApplication.run(String... args)
    public ConfigurableApplicationContext run(String... args) {
        StopWatch stopWatch = new StopWatch();
        stopWatch.start();
        ConfigurableApplicationContext context = null;
        Collection<SpringBootExceptionReporter> exceptionReporters = new ArrayList();
        this.configureHeadlessProperty();
        SpringApplicationRunListeners listeners = this.getRunListeners(args);
        listeners.starting();

        Collection exceptionReporters;
        try {
            ApplicationArguments applicationArguments = new DefaultApplicationArguments(args);
            ConfigurableEnvironment environment = this.prepareEnvironment(listeners, applicationArguments);
            this.configureIgnoreBeanInfo(environment);
            Banner printedBanner = this.printBanner(environment);
            context = this.createApplicationContext();
            exceptionReporters = this.getSpringFactoriesInstances(SpringBootExceptionReporter.class, new Class[]{ConfigurableApplicationContext.class}, context);
            this.prepareContext(context, environment, listeners, applicationArguments, printedBanner);
            this.refreshContext(context);
            this.afterRefresh(context, applicationArguments);
            stopWatch.stop();
            if (this.logStartupInfo) {
                (new StartupInfoLogger(this.mainApplicationClass)).logStarted(this.getApplicationLog(), stopWatch);
            }

            listeners.started(context);
            this.callRunners(context, applicationArguments);
        } catch (Throwable var10) {
            this.handleRunFailure(context, var10, exceptionReporters, listeners);
            throw new IllegalStateException(var10);
        }

        try {
            listeners.running(context);
            return context;
        } catch (Throwable var9) {
            this.handleRunFailure(context, var9, exceptionReporters, (SpringApplicationRunListeners)null);
            throw new IllegalStateException(var9);
        }
    }
    代码中，this.getSpringFactoriesInstances从字面意思上我们就可以知道它是去获取spring.factories对应的实例
    
    b.SpringApplication.getSpringFactoriesInstances
    private <T> Collection<T> getSpringFactoriesInstances(Class<T> type, Class<?>[] parameterTypes, Object... args) {
        ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
        Set<String> names = new LinkedHashSet(SpringFactoriesLoader.loadFactoryNames(type, classLoader));
        List<T> instances = this.createSpringFactoriesInstances(type, parameterTypes, classLoader, args, names);
        AnnotationAwareOrderComparator.sort(instances);
        return instances;
    }
    以上代码分为两步：1是获取spring.factories中配置对应的Configuration的全限定名；2是创建对应的实例

    c.SpringFactoriesLoader.loadFactoryNames，下面的代码是如何去获取对应的spring.factories的信息
    public static List<String> loadFactoryNames(Class<?> factoryClass, @Nullable ClassLoader classLoader) {
        String factoryClassName = factoryClass.getName();
        return (List)loadSpringFactories(classLoader).getOrDefault(factoryClassName, Collections.emptyList());
    }

    private static Map<String, List<String>> loadSpringFactories(@Nullable ClassLoader classLoader) {
        MultiValueMap<String, String> result = (MultiValueMap)cache.get(classLoader);
        if (result != null) {
            return result;
        } else {
            try {
                Enumeration<URL> urls = classLoader != null ? classLoader.getResources("META-INF/spring.factories") : ClassLoader.getSystemResources("META-INF/spring.factories");
                LinkedMultiValueMap result = new LinkedMultiValueMap();

                while(urls.hasMoreElements()) {
                    URL url = (URL)urls.nextElement();
                    UrlResource resource = new UrlResource(url);
                    Properties properties = PropertiesLoaderUtils.loadProperties(resource);
                    Iterator var6 = properties.entrySet().iterator();

                    while(var6.hasNext()) {
                        Entry<?, ?> entry = (Entry)var6.next();
                        List<String> factoryClassNames = Arrays.asList(StringUtils.commaDelimitedListToStringArray((String)entry.getValue()));
                        result.addAll((String)entry.getKey(), factoryClassNames);
                    }
                }

                cache.put(classLoader, result);
                return result;
            } catch (IOException var9) {
                throw new IllegalArgumentException("Unable to load factories from location [META-INF/spring.factories]", var9);
            }
        }
    }
    复制了很长的代码就是为了体现出spring.factories的加载（突然在想，我们弄懂了这些是不是可以很随心地对spring的相关东西进行扩展？找个时间再去试一下）

回到下文，在spring-cloud-config-client.jar包中，我们可以看到以下配置：

    # Auto Configure
    org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
    org.springframework.cloud.config.client.ConfigClientAutoConfiguration

    # Bootstrap components
    org.springframework.cloud.bootstrap.BootstrapConfiguration=\org.springframework.cloud.config.client.ConfigServiceBootstrapConfiguration,\org.springframework.cloud.config.client.DiscoveryClientConfigServiceBootstrapConfiguration

其中ConfigServiceBootstrapConfiguration就是定义了sprin cloud config怎么从config server中获取对应的配置信息，ConfigServiceBootstrapConfiguration中创建了一个`ConfigServicePropertySourceLocator`的Bean，点击进去之后，可以发现`ConfigServicePropertySourceLocator`就是实现了`PropertySourceLocator`接口，也就是说，跟上文中自定义`RestTemplate`是一样的，看到这里，是不是说明我们也可以通过实现`PropertySourceLocator`接口去自定义config client的配置获取方式，将数据源直接作为配置中心（例如直接连接git，数据库，redis或者mongodb等等，这个程序就是根据这个自定义了redis的实现，代码中也写了一个jdbc locator的类，但因为原理是和redis的实现一样，就没有去写了，我们可以通过继承自定义的`AbstractCustomConfigServerLocator`，然后去实现对应的getMap方法）

### 获取配置信息：ConfigServicePropertySourceLocator
在学习spring cloud config server时了解到，spring cloud config server有一个EnvironmentController类定义了配置的请求接口（我在学习spring cloud config server时中[最后](https://github.com/jzmzpn/config-expansions/wiki)那里也记了一下），所以，我们不难猜出，spring cloud config client就是通过http请求的方式去获得配置信息的，下面是ConfigServicePropertySourceLocator的locate方法的实现代码（不看细节部分，所以删除了很多代码，有兴趣可以自己去查看一下这个实现，分析每一段代码的意思，感觉太累人了）

        public PropertySource<?> locate(Environment environment) {
            ... 代码省略 ...

            try {
                ... 代码省略 ...
                for(int var11 = 0; var11 < var10; ++var11) {
                    String label = var9[var11];
                    org.springframework.cloud.config.environment.Environment result = this.getRemoteEnvironment(restTemplate, properties, label.trim(), state);
                    if (result != null) {
                        this.log(result);
                        if (result.getPropertySources() != null) {
                            Iterator var14 = result.getPropertySources().iterator();

                            while(var14.hasNext()) {
                                org.springframework.cloud.config.environment.PropertySource source = (org.springframework.cloud.config.environment.PropertySource)var14.next();
                                Map<String, Object> map = source.getSource();
                                composite.addPropertySource(new MapPropertySource(source.getName(), map));
                            }
                        }

                        if (StringUtils.hasText(result.getState()) || StringUtils.hasText(result.getVersion())) {
                            HashMap<String, Object> map = new HashMap();
                            this.putValue(map, "config.client.state", result.getState());
                            this.putValue(map, "config.client.version", result.getVersion());
                            composite.addFirstPropertySource(new MapPropertySource("configClient", map));
                        }

                        return composite;
                    }
                }
            } catch (HttpServerErrorException var17) {
                ... 代码省略 ...
            } catch (Exception var18) {
                error = var18;
            }
            ... 代码省略 ...
        }

代码中显示，spring cloud config client就是通过RestTemplate去请求config server的服务器端获取对应的配置信息的，然后用Environment接收数据

2.自定义
结合文档和spring cloud config client代码的实现，通过自定义spring cloud config client加深自己的印象，这个程序中的代码是以redis作为配置中心
1). 自定义抽象类`AbstractCustomConfigServerLocator`实现`PropertySourceLocator`接口，然后子类通过实现getMap()方法返回参数信息
2). 添加`RedisCustomConfigServerLocator`类，继承抽象类`AbstractCustomConfigServerLocator`，并且添加了@Profile("redis")的注解，也就是说，当`spring.profiles.active=redis`时，该Configuration才会生效，在使用时，我们可以根据自己的需要去添加数据源，并且通过`spring.profiles.active`去指定

    @Profile("redis")
    @Configuration
    public class RedisCustomConfigServerLocator extends AbstractCustomConfigServerLocator {

        @Override
        public Map<String, String> getMap() {
            Environment environment = getEnvironment();
            String applicationName = this.getApplicationName();

            String profile = this.getProfile();

            String label = this.getLabel();
            String redisHost = environment.getProperty("redis.host") == null ? "127.0.0.1" : environment.getProperty("redis.host");
            int port = environment.getProperty("redis.host") == null ? 6379 : Integer.parseInt(environment.getProperty("redis.host"));
            Jedis jedis = new Jedis(redisHost, port);
            try {
                String key = applicationName + "-" + profile + "-" + label;
                Map<String, String> properties = jedis.hgetAll(key);
                if (!properties.isEmpty()) {
                    return properties;
                }
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                jedis.close();
            }
            return new HashMap<>();
        }
    }

3). 添加resources/META-INF/spring.factories，将对应的`PropertySourceLocator`实现类注册到spring中
    org.springframework.cloud.bootstrap.BootstrapConfiguration = com.config.config.JdbcCustomConfigServerLocator,com.config.config.RedisCustomConfigServerLocator

4). 检验结果
通过redis的命令添加对应的配置信息：`hmset config-client-1-dev-master password config`；

输出结果：

    public static void main(String[] args) {
        ConfigurableApplicationContext run = SpringApplication.run(ClientApplication.class, args);
        Object password = run.getEnvironment().getProperty("password");
        System.out.println(password);
    }


