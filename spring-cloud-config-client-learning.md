Welcome to the config-client wiki!

    因为spring cloud config的服务端和客户端比较简单，分析后比较容易模仿


自定义客户端配置中心请求

分为两部分：

1.源码分析

入口：+spring.cloud.config.xxxx=+

spring cloud config 客户端实现时需要通过以下配置去定义spring cloud config的基础配置信息（以下只是spring cloud config的其中两个配置）

    spring.cloud.config.profile=dev
    spring.cloud.config.label=master

如果是使用过spring boot通过`@ConfigurationProperties`自定义配置信息，那么我们就可以很容易地发现`spring.cloud.config`是不是存在一个XXXXProperties的配置类与之对应。通过搜索可以发现`spring cloud config`配置对应的类为`ConfigClientProperties`：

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

2.自定义