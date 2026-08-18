# jdk8包内jar使用案例

> 基于 Amazon Corretto 8 (1.8.0_442) 的 JDK 8 内置 jar 包及其包含的包与作用说明。

---

## rt.jar

JDK 8 核心运行时类库，包含 Java SE 平台绝大多数基础 API 和内部实现类。

| 包名 | 作用 |
|---|---|
| `java.applet` | 提供 Applet 小程序的支持类（已废弃） |
| `java.awt` | 提供抽象窗口工具包（AWT），用于创建用户界面和绘制图形图像 |
| `java.beans` | 提供 JavaBeans 组件架构相关的类 |
| `java.io` | 提供通过数据流、序列化和文件系统进行的系统输入输出 |
| `java.lang` | 提供 Java 语言编程的基础类（Object、String、Thread、Math 等） |
| `java.math` | 提供大整数（BigInteger）和大浮点数（BigDecimal）运算 |
| `java.net` | 提供网络通信相关的类（Socket、URL、URLConnection 等） |
| `java.nio` | 提供 New I/O（缓冲区、通道、字符集等）支持 |
| `java.rmi` | 提供远程方法调用（RMI）相关类 |
| `java.security` | 提供安全框架相关类（签名、密钥、证书、访问控制等） |
| `java.sql` | 提供 JDBC 数据库访问 API |
| `java.text` | 提供文本处理类（日期格式化、数字格式化、消息格式化等） |
| `java.time` | Java 8 新增的日期时间 API（LocalDate、LocalDateTime、ZonedDateTime 等） |
| `java.util` | 提供集合框架、日期时间工具、随机数生成器、扫描器等实用工具类 |
| `javax.accessibility` | 提供辅助技术（无障碍访问）支持类 |
| `javax.activation` | 提供 MIME 类型数据处理框架（JavaBeans Activation Framework） |
| `javax.activity` | 提供活动服务相关类（OMG 活动协调机制） |
| `javax.annotation` | 提供注解支持（如 @Resource、@PostConstruct、@PreDestroy） |
| `javax.imageio` | 提供图像读写（Image I/O）API |
| `javax.jws` | 提供 Web 服务注解支持（JAX-WS 注解） |
| `javax.lang.model` | 提供语言模型 API，用于注解处理和源代码分析 |
| `javax.management` | 提供 JMX（Java 管理扩展）API |
| `javax.naming` | 提供命名和目录服务 API（JNDI） |
| `javax.net` | 提供网络扩展类（SSL Socket、URL Stream Handler 等） |
| `javax.print` | 提供打印服务 API |
| `javax.rmi` | 提供 RMI-IIOP 支持，将 RMI 与 CORBA 集成 |
| `javax.script` | 提供脚本引擎 API，支持在 Java 中执行脚本语言 |
| `javax.security` | 提供安全扩展类（认证、授权、SASL 等） |
| `javax.smartcardio` | 提供智能卡通信 API |
| `javax.sound` | 提供音频录制、播放和 MIDI 处理 API |
| `javax.sql` | 提供 JDBC 扩展 API（RowSet、连接池等） |
| `javax.swing` | 提供 Swing GUI 组件库（轻量级组件） |
| `javax.tools` | 提供工具 API，允许程序以编程方式调用编译器等工具 |
| `javax.transaction` | 提供事务 API（XA 资源、事务管理器等） |
| `javax.xml` | 提供 XML 处理 API（JAXP、JAXB、JAX-WS 等） |
| `jdk.internal` | JDK 内部实现类（不对外暴露） |
| `jdk.net` | 提供网络相关的 JDK 扩展 API |
| `jdk.xml` | 提供 XML 相关的 JDK 扩展 API |
| `org.ietf` | 提供 IETF 标准相关类（如 GSS-API 安全框架） |
| `org.jcp` | 提供 JCP（Java Community Process）标准相关类（如 XML 命名空间） |
| `org.omg` | 提供 CORBA（对象管理组）相关类 |
| `org.w3c` | 提供 W3C DOM（文档对象模型）相关类 |
| `org.xml` | 提供 XML 解析相关类（SAX） |
| `com.sun.*` | Sun/Oracle 内部实现类（CORBA、JMX、JNDI、安全、Swing、XML 等） |
| `com.apple.*` | macOS 平台特定的集成类（AppleScript、Aqua 外观等） |
| `com.oracle.*` | Oracle 内部实现类（网络、Web 服务等） |
| `sun.*` | Sun 内部实现类（底层 JVM 支持、网络、IO、安全等） |
| `apple.*` | macOS 平台特定类（AppleScript 引擎、外观、启动器、安全） |

---

## jsse.jar

Java 安全套接字扩展（Java Secure Socket Extension），提供 SSL/TLS 安全通信支持。

| 包名 | 作用 |
|---|---|
| `com.sun.net.ssl` | 提供 SSL/TLS 协议的内部实现类 |
| `sun.security.ssl` | 提供 SSL/TLS 协议引擎、握手协议、密钥交换等核心实现 |

---

## jce.jar

Java 加密扩展（Java Cryptography Extension），提供加密、解密、密钥生成等密码学功能。

| 包名 | 作用 |
|---|---|
| `javax.crypto` | 提供加密解密 API（Cipher、Mac、KeyAgreement、SecretKey 等） |
| `sun.security.provider` | 提供 JCE 安全提供者的内部实现类 |

---

## charsets.jar

提供 Java 字符编码（Charset）实现，包含各种字符集的编码器和解码器。

| 包名 | 作用 |
|---|---|
| `sun.nio.cs` | 提供各类字符集（UTF-8、GBK、ISO-8859 等）的编码器和解码器实现 |
| `sun.awt` | 提供与字符编码相关的 AWT 辅助类 |

---

## jfr.jar

Java 飞行记录器（Java Flight Recorder），提供 JVM 运行时性能监控和事件记录功能。

| 包名 | 作用 |
|---|---|
| `jdk.jfr` | 提供飞行记录器 API（事件定义、录制控制、数据消费等） |
| `jdk.management.jfr` | 提供通过 JMX 管理飞行记录器的接口 |

---

## resources.jar

提供 JDK 内部使用的资源文件，包括属性文件、图标、本地化字符串等，不包含 class 文件。

| 资源路径 | 作用 |
|---|---|
| `com/sun/corba/se/impl/logging/` | CORBA 日志消息资源文件 |
| `com/sun/corba/se/impl/orbutil/resources/` | CORBA 多语言本地化资源文件 |
| `com/sun/imageio/plugins/common/` | Image I/O 插件配置资源 |
| `com/sun/java/swing/plaf/gtk/` | GTK 外观主题资源（图标、主题文件） |
| `com/sun/java/swing/plaf/motif/` | Motif 外观主题资源（图标） |
| `com/sun/java/swing/plaf/windows/` | Windows 外观主题资源（图标） |
| `com/sun/swing/internal/plaf/` | Swing 基础外观资源文件 |
| `javax/swing/plaf/` | Swing 各外观组件的资源文件 |
| `sun/tools/` | 工具相关资源文件 |
| `sun/util/` | 工具类相关资源文件 |

---

## management-agent.jar

JVM 管理代理，用于在运行时动态加载到目标 JVM 中，启用本地 JMX 管理功能。该 jar 包含一个入口类，不含公开 API 包。

| 内容 | 作用 |
|---|---|
| 管理代理入口 | 在 JVM 启动时或运行时通过 Attach API 加载，用于初始化 JMX 连接，使 JConsole 等工具可以远程监控 JVM |

---

## tools.jar

JDK 工具类库，包含编译器、调试器、JVM 监控等工具的实现类，仅在 JDK（非 JRE）环境中可用。

| 包名 | 作用 |
|---|---|
| `com.sun.tools.javac` | 提供 Java 编译器（javac）的实现类 |
| `com.sun.tools.jdi` | 提供 Java 调试接口（JDI）的实现类 |
| `com.sun.tools.classfile` | 提供 class 文件解析和操作工具类 |
| `com.sun.tools.jar` | 提供 jar 工具的实现类 |
| `com.sun.tools.doclets` | 提供 Javadoc 文档生成工具的实现类 |
| `com.sun.tools.attach` | 提供 JVM Attach API，用于动态连接到目标 JVM |
| `com.sun.tools.jconsole` | 提供 JConsole 监控工具的实现类 |
| `com.sun.tools.apt` | 提供注解处理工具（APT）的实现类 |
| `sun.jvmstat` | 提供 JVM 性能统计和监控数据的访问类 |
| `sun.jvmstat.monitor` | 提供 JVM 性能监控计数器接口 |
| `sun.tools.jar` | 提供 jar 命令行工具的底层实现 |
| `sun.tools.threads` | 提供线程调试支持工具类 |
| `sun.rmi.rmid` | 提供 RMI 守护进程（rmid）的实现 |
| `sun.security.tools` | 提供安全工具（keytool、jarsigner 等）的实现 |
| `sun.applet` | 提供 Applet 查看器（appletviewer）的实现 |
| `org.relaxng` | 提供 RelaxNG 模式验证相关类 |

---

## dt.jar

Swing 设计时（Design Time）BeanInfo 类库，主要为可视化 GUI 设计器提供 Swing 组件的属性描述信息。

| 包名 | 作用 |
|---|---|
| `javax.swing` | 提供 Swing 组件的 BeanInfo 描述类，供 GUI 设计器使用 |
| `sun.swing` | 提供 Swing 内部组件的 BeanInfo 描述类 |

---

## jconsole.jar

JConsole 监控工具的实现类库，提供 JMX 连接管理和可视化监控界面。

| 包名 | 作用 |
|---|---|
| `com.sun.tools.jconsole` | 提供 JConsole 工具的主实现类（连接管理、监控面板等） |
| `sun.tools.jconsole` | 提供 JConsole 内部实现类（图表渲染、数据采集、MBean 浏览等） |

---

## sa-jdi.jar

Serviceability Agent JDI 实现，提供基于进程内存分析的调试接口，用于分析核心转储文件或挂起的 JVM 进程。

| 包名 | 作用 |
|---|---|
| `com.sun.tools.sa` | 提供 Serviceability Agent 的主实现类（进程分析、内存映射等） |
| `sun.jvm.hotspot` | 提供 HotSpot JVM 内部结构分析类（内存模型、对象堆、线程状态等） |
