<h1>配置管理最佳实践：环境变量、配置中心与密钥管理</h1>
<p>配置管理出问题，往往不是工具选错。多数事故来自边界模糊：把密钥塞进环境变量，把业务配置写死在镜像里，把配置中心当成远程数据库，把生产变更交给某个人在页面上直接改。系统一旦多环境、多服务、多团队，配置就会从“几个参数”变成一套运行契约。契约没有版本、没有校验、没有审计，故障只是时间问题。</p>
<p>环境变量、配置中心、密钥管理不是三选一。它们解决不同层面的问题。环境变量适合注入启动期确定、非敏感、变更频率低的参数；配置中心适合集中治理、动态调整、灰度发布和审计追踪的非敏感配置；密钥管理负责凭证、证书、令牌、数据库密码这类高敏感数据。把三者混在一起用，短期省事，长期会把排障成本推高。</p>
<p>配置管理的目标不是“把值放到某个地方”。目标是让配置可追溯、可验证、可回滚、最小权限、故障可定位。每次发布知道用了哪版配置，每次变更知道谁改了什么，每次读密钥知道服务身份是否合法，每次事故能迅速判断是代码问题还是配置问题。下面按环境变量、配置中心、密钥管理三条线展开，再给一套组合落地方案。</p>
<h2>一、先把配置分清楚，再谈工具</h2>
<p>配置可以按生命周期分：构建期配置、部署期配置、运行期配置。构建期配置进入镜像或二进制，部署期配置随环境变化，运行期配置需要动态刷新。三类配置混在一起，最典型的结果是“同一个镜像在测试环境能跑，生产环境换了个参数就崩”。12-Factor App 把配置从代码中分离，强调通过环境变量管理部署差异，这个原则今天依然成立，但它不等于所有配置都该塞进环境变量。<a href="https://12factor.net/config">12-Factor App 的配置原则</a></p>
<p>配置也可以按敏感程度分：普通配置、受限配置、密钥。普通配置包括日志级别、超时时间、功能开关；受限配置包括内部服务地址、限流阈值、租户白名单；密钥包括数据库密码、API Token、TLS 私钥、签名密钥。三类数据的访问控制、存储介质、审计要求完全不同。用同一套 KV 存所有东西，等于把最敏感的数据暴露给最宽松的权限。</p>
<p>配置还可以按变更频率分：静态配置、低频配置、高频配置。静态配置适合放在代码默认值或镜像内；低频配置适合 ConfigMap、配置中心；高频配置适合功能开关平台，但要有边界和熔断。把高频变更的开关做成全局配置中心条目，一次误发会影响所有实例。功能开关属于配置的一种，但它需要独立的生命周期和治理规则。</p>
<p>一个实用判断表：值是否敏感？敏感走密钥管理；值是否随环境变化？变化走部署配置；值是否需要不发版调整？需要走配置中心；值是否影响启动安全？影响启动安全的关键配置保留本地兜底。这个判断不复杂，复杂的是团队愿不愿意在提交配置前做判断。</p>
<p><br>https://iz.ijxzvm.cn/
<br>https://iz.axznbh.cn/
<br>https://iz.xzruck.cn/
<br>https://iz.oxzdpn.cn/
<br>https://iz.iisxzf.cn/
<br>https://mp.ijxzvm.cn/
<br>https://mp.axznbh.cn/
<br>https://mp.xzruck.cn/
<br>https://mp.oxzdpn.cn/
<br>https://mp.iisxzf.cn/
<br>https://qf.ijxzvm.cn/
<br>https://qf.axznbh.cn/
<br>https://qf.xzruck.cn/
<br>https://qf.oxzdpn.cn/
<br>https://qf.iisxzf.cn/
<br>https://uv.ijxzvm.cn/
<br>https://uv.axznbh.cn/
<br>https://uv.xzruck.cn/
<br>https://uv.oxzdpn.cn/
<br>https://uv.iisxzf.cn/
<br>https://yl.ijxzvm.cn/
<br>https://yl.axznbh.cn/
<br>https://yl.xzruck.cn/
<br>https://yl.oxzdpn.cn/
<br>https://yl.iisxzf.cn/
<br>https://cb.ijxzvm.cn/
<br>https://cb.axznbh.cn/
<br>https://cb.xzruck.cn/
<br>https://cb.oxzdpn.cn/
<br>https://cb.iisxzf.cn/
<br>https://gs.ijxzvm.cn/
<br>https://gs.axznbh.cn/
<br>https://gs.xzruck.cn/
<br>https://gs.oxzdpn.cn/
<br>https://gs.iisxzf.cn/
<br>https://ki.ijxzvm.cn/
<br>https://ki.axznbh.cn/
<br>https://ki.xzruck.cn/
<br>https://ki.oxzdpn.cn/
<br>https://ki.iisxzf.cn/
<br>https://oy.ijxzvm.cn/
<br>https://oy.axznbh.cn/
<br>https://oy.xzruck.cn/
<br>https://oy.oxzdpn.cn/
<br>https://oy.iisxzf.cn/
<br>https://so.ijxzvm.cn/
<br>https://so.axznbh.cn/
<br>https://so.xzruck.cn/
<br>https://so.oxzdpn.cn/
<br>https://so.iisxzf.cn/
<br>https://we.ijxzvm.cn/
<br>https://we.axznbh.cn/
<br>https://we.xzruck.cn/
<br>https://we.oxzdpn.cn/
<br>https://we.iisxzf.cn/
<br>https://au.ijxzvm.cn/
<br>https://au.axznbh.cn/
<br>https://au.xzruck.cn/
<br>https://au.oxzdpn.cn/
<br>https://au.iisxzf.cn/
<br>https://ek.ijxzvm.cn/
<br>https://ek.axznbh.cn/
<br>https://ek.xzruck.cn/
<br>https://ek.oxzdpn.cn/
<br>https://ek.iisxzf.cn/
<br>https://ia.ijxzvm.cn/
<br>https://ia.axznbh.cn/
<br>https://ia.xzruck.cn/
<br>https://ia.oxzdpn.cn/
<br>https://ia.iisxzf.cn/
<br>https://mq.ijxzvm.cn/
<br>https://mq.axznbh.cn/
<br>https://mq.xzruck.cn/
<br>https://mq.oxzdpn.cn/
<br>https://mq.iisxzf.cn/
<br>https://qg.ijxzvm.cn/
<br>https://qg.axznbh.cn/
<br>https://qg.xzruck.cn/
<br>https://qg.oxzdpn.cn/
<br>https://qg.iisxzf.cn/
<br>https://uw.ijxzvm.cn/
<br>https://uw.axznbh.cn/
<br>https://uw.xzruck.cn/
<br>https://uw.oxzdpn.cn/
<br>https://uw.iisxzf.cn/
<br>https://sw.ijxzvm.cn/
<br>https://sw.axznbh.cn/
<br>https://sw.xzruck.cn/
<br>https://sw.oxzdpn.cn/
<br>https://sw.iisxzf.cn/
<br>https://wm.ijxzvm.cn/
<br>https://wm.axznbh.cn/
<br>https://wm.xzruck.cn/
<br>https://wm.oxzdpn.cn/
<br>https://wm.iisxzf.cn/
<br>https://ac.ijxzvm.cn/
<br>https://ac.axznbh.cn/
<br>https://ac.xzruck.cn/
<br>https://ac.oxzdpn.cn/
<br>https://ac.iisxzf.cn/
<br>https://cq.ijxzvm.cn/
<br>https://cq.axznbh.cn/
<br>https://cq.xzruck.cn/
<br>https://cq.oxzdpn.cn/
<br>https://cq.iisxzf.cn/
<br>https://gh.ijxzvm.cn/
<br>https://gh.axznbh.cn/
<br>https://gh.xzruck.cn/
<br>https://gh.oxzdpn.cn/
<br>https://gh.iisxzf.cn/
<br>https://kx.ijxzvm.cn/
<br>https://kx.axznbh.cn/
<br>https://kx.xzruck.cn/
<br>https://kx.oxzdpn.cn/
<br>https://kx.iisxzf.cn/
<br>https://on.ijxzvm.cn/
<br>https://on.axznbh.cn/
<br>https://on.xzruck.cn/
<br>https://on.oxzdpn.cn/
<br>https://on.iisxzf.cn/
<br>https://rd.ijxzvm.cn/
<br>https://rd.axznbh.cn/
<br>https://rd.xzruck.cn/
<br>https://rd.oxzdpn.cn/
<br>https://rd.iisxzf.cn/
<br>https://vt.ijxzvm.cn/
<br>https://vt.axznbh.cn/
<br>https://vt.xzruck.cn/
<br>https://vt.oxzdpn.cn/
<br>https://vt.iisxzf.cn/
<br>https://zj.ijxzvm.cn/
<br>https://zj.axznbh.cn/
<br>https://zj.xzruck.cn/
<br>https://zj.oxzdpn.cn/
<br>https://zj.iisxzf.cn/
<br>https://dz.ijxzvm.cn/
<br>https://dz.axznbh.cn/
<br>https://dz.xzruck.cn/
<br>https://dz.oxzdpn.cn/
<br>https://dz.iisxzf.cn/
<br>https://hp.ijxzvm.cn/
<br>https://hp.axznbh.cn/
<br>https://hp.xzruck.cn/
<br>https://hp.oxzdpn.cn/
<br>https://hp.iisxzf.cn/
<br>https://lf.ijxzvm.cn/
<br>https://lf.axznbh.cn/
<br>https://lf.xzruck.cn/
<br>https://lf.oxzdpn.cn/
<br>https://lf.iisxzf.cn/
<br>https://pv.ijxzvm.cn/
<br>https://pv.axznbh.cn/
<br>https://pv.xzruck.cn/
<br>https://pv.oxzdpn.cn/
<br>https://pv.iisxzf.cn/
<br>https://tl.ijxzvm.cn/
<br>https://tl.axznbh.cn/
<br>https://tl.xzruck.cn/
<br>https://tl.oxzdpn.cn/
<br>https://tl.iisxzf.cn/
<br>https://xb.ijxzvm.cn/
<br>https://xb.axznbh.cn/
<br>https://xb.xzruck.cn/
<br>https://xb.oxzdpn.cn/
<br>https://xb.iisxzf.cn/
<br>https://br.ijxzvm.cn/
<br>https://br.axznbh.cn/
<br>https://br.xzruck.cn/
<br>https://br.oxzdpn.cn/
<br>https://br.iisxzf.cn/
<br>https://fh.ijxzvm.cn/
<br>https://fh.axznbh.cn/
<br>https://fh.xzruck.cn/
<br>https://fh.oxzdpn.cn/
<br>https://fh.iisxzf.cn/
<br>https://jx.ijxzvm.cn/
<br>https://jx.axznbh.cn/
<br>https://jx.xzruck.cn/
<br>https://jx.oxzdpn.cn/
<br>https://jx.iisxzf.cn/
<br>https://nn.ijxzvm.cn/
<br>https://nn.axznbh.cn/
<br>https://nn.xzruck.cn/
<br>https://nn.oxzdpn.cn/
<br>https://nn.iisxzf.cn/
<br>https://ta.ijxzvm.cn/
<br>https://ta.axznbh.cn/
<br>https://ta.xzruck.cn/
<br>https://ta.oxzdpn.cn/
<br>https://ta.iisxzf.cn/
<br>https://bg.ijxzvm.cn/
<br>https://bg.axznbh.cn/
<br>https://bg.xzruck.cn/
<br>https://bg.oxzdpn.cn/
<br>https://bg.iisxzf.cn/
<br>https://fw.ijxzvm.cn/
<br>https://fw.axznbh.cn/
<br>https://fw.xzruck.cn/
<br>https://fw.oxzdpn.cn/
<br>https://fw.iisxzf.cn/配置契约要写下来。每个服务维护一份配置清单：键名、类型、默认值、是否必填、作用域、敏感级别、负责人、变更影响。清单进入代码仓库，和接口文档一样接受评审。没有契约，配置中心只是一个更贵的草稿本。</p>
<p>配置命名要有统一前缀。服务名、模块名、环境名不要靠目录猜。键名建议用 <code>APP_&lt;DOMAIN&gt;_&lt;KEY&gt;</code> 或 <code>app.&lt;domain&gt;.&lt;key&gt;</code> 的层级结构。环境隔离放在命名空间或路径里，不要放在键名里硬编码。<code>prod</code> 和 <code>staging</code> 混在同一命名空间，权限和审计都会变得含糊。</p>
<p>配置默认值要保守。超时默认值不能无限大，重试默认值不能无限次，功能开关默认关闭。默认值代表“配置缺失时系统的最小风险姿态”。很多事故不是配置写错，而是配置缺失后系统用了危险默认值。</p>
<p>配置变更要有影响面描述。改连接池大小、改批处理条数、改缓存 TTL，不只是改一个数字。变更单里写清楚预期影响、回滚条件、观察指标。配置中心提供审计日志只是底线，不等于变更管理。</p>
<h2>二、环境变量：好用，但有边界</h2>
<p>环境变量最大的优点是跨语言、跨平台、容器友好。进程启动时读取，代码不用关心配置来自文件还是编排系统。Docker Compose、Kubernetes、Systemd、Serverless 平台都支持环境变量注入。它适合把“这个环境是什么”传给进程，比如 <code>APP_ENV</code>、<code>APP_LOG_LEVEL</code>、<code>APP_HTTP_ADDR</code>。Docker Compose 的环境变量文档也明确支持通过 env_file 和 environment 注入变量，本地开发用起来很顺手。<a href="https://docs.docker.com/compose/environment-variables/">Docker Compose 环境变量文档</a></p>
<p>环境变量不适合承载复杂结构。把一整段 JSON 塞进一个变量，解析失败时错误信息很难看，日志里也容易泄露。复杂配置应该拆成多个键，或者放到配置文件、配置中心。环境变量适合扁平、短小、启动期确定的参数。</p>
<p>环境变量不是密钥保险箱。进程环境可以被同机进程、调试工具、崩溃转储、日志采集器看到。容器里也不是绝对隔离。OWASP 的密钥管理备忘单明确建议不要把密钥硬编码或长期放在不安全的环境变量里，应使用专用密钥管理方案。<a href="https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html">OWASP Secrets Management Cheat Sheet</a></p>
<p>本地开发用 <code>.env</code> 文件可以，但不要提交真实值。仓库里放 <code>.env.example</code>，只写键名和占位符。开发者复制成 <code>.env.local</code>，该文件加入 <code>.gitignore</code>。CI 里用平台密钥注入，不要读取开发者本地文件。这个习惯很小，能挡住大量“密钥进 Git”的事故。</p>
<pre><code class="language-dotenv"># .env.example
APP_ENV=local
APP_HTTP_ADDR=:8080
APP_DB_HOST=127.0.0.1
APP_DB_PORT=5432
APP_DB_NAME=app
APP_DB_USER=app
APP_DB_PASSWORD=__SET_IN_LOCAL_SECRET__
APP_LOG_LEVEL=debug
</code></pre>
<pre><code class="language-yaml"># docker-compose.yml
services:
  api:
    image: registry.example.com/app/api:${APP_VERSION:-local}
    env_file:
      - .env.local
    environment:
      APP_ENV: ${APP_ENV:-local}
    ports:
      - &quot;8080:8080&quot;
</code></pre>
<p>环境变量要有启动校验。缺必填项、类型错误、端口越界、URL 格式错误，进程应该直接退出。不要等到第一次请求才报错。启动失败比半运行状态好排查。下面用 Python 的 pydantic-settings 做一个例子，密钥字段用 <code>SecretStr</code>，避免日志里直接打印明文。</p>
<pre><code class="language-python">from pydantic import Field, SecretStr, ValidationError
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_prefix=&quot;APP_&quot;,
        env_file=&quot;.env.local&quot;,
        extra=&quot;forbid&quot;,
    )

    env: str = Field(default=&quot;local&quot;)
    http_addr: str = &quot;0.0.0.0:8080&quot;
    db_host: str
    db_port: int = 5432
    db_name: str
    db_user: str
    db_password: SecretStr
    log_level: str = &quot;info&quot;


def load_settings() -&gt; Settings:
    try:
        return Settings()
    except ValidationError as exc:
        raise SystemExit(f&quot;invalid configuration: {exc}&quot;) from exc
</code></pre>
<p>环境变量要有优先级说明。常见顺序是：代码默认值 &lt; 配置文件 &lt; <code>.env</code> 文件 &lt; 进程环境变量 &lt; 命令行参数。顺序不写清楚，排障时就会出现“我明明改了文件为什么不生效”。优先级不要太多层，三层到四层足够。多层覆盖是排障噩梦。</p>
<p>Kubernetes 里用 ConfigMap 注入普通配置，用 Secret 注入敏感配置。要注意，环境变量方式注入的配置不会自动热更新，Pod 不重启通常读不到新值。ConfigMap 以 volume 方式挂载可以更新文件，但应用是否重新加载取决于实现。官方文档对 ConfigMap 的消费方式有明确说明，别把“更新了 ConfigMap”当成“应用已经生效”。<a href="https://kubernetes.io/docs/concepts/configuration/configmap/">Kubernetes ConfigMap 文档</a></p>
<pre><code class="language-yaml">apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_LOG_LEVEL: &quot;info&quot;
  APP_HTTP_TIMEOUT_MS: &quot;3000&quot;
---
apiVersion: v1
kind: Secret
metadata:
  name: app-db
type: Opaque
stringData:
  APP_DB_PASSWORD: &quot;replace-me&quot;
</code></pre>
<p>Kubernetes Secret 默认只是 base64 编码，不是加密。能读 Secret 的账号就能拿到明文。生产集群应开启 etcd 加密，限制 RBAC，禁止把 Secret 当普通配置随意挂载。官方文档专门讲了静态加密配置，这件事不能靠“集群是内网”来安慰自己。<a href="https://kubernetes.io/docs/concepts/configuration/secret/">Kubernetes Secret 文档</a> <a href="https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/">Kubernetes 静态加密文档</a></p>
<p>环境变量还要防日志泄露。启动时打印配置是常见调试手段，打印前要脱敏。密码、Token、私钥、连接串里的认证信息不能进日志。配置对象提供 <code>redacted()</code> 或 <code>__repr__</code> 脱敏，比依赖开发人员自觉可靠。</p>
<p>环境变量的测试要覆盖“缺失”和“非法”。单元测试里构造最小配置，集成测试里跑一遍启动校验。配置错误在测试环境暴露，成本远低于生产。配置契约测试可以很简单：所有必填键缺失时进程必须非零退出。</p>
<h2>三、配置中心：动态不是免费午餐</h2>
<p>配置中心解决的是集中治理问题。服务多、环境多、配置项多，靠 ConfigMap 和 <code>.env</code> 分散管理会失控。配置中心提供统一界面、版本、审计、权限、灰度、回滚。Spring Cloud Config、Apollo、Nacos 都覆盖这类能力。选型时先看治理流程，再看功能列表。没有审批和回滚的配置中心，只是把散落配置集中到一个更容易误操作的地方。<a href="https://cloud.spring.io/spring-cloud-config/reference/html/">Spring Cloud Config 文档</a> <a href="https://www.apolloconfig.com/#/zh/README">Apollo 配置中心文档</a> <a href="https://nacos.io/en-us/docs/what-is-nacos.html">Nacos 文档</a></p>
<p>配置中心的数据模型要提前设计。建议按“环境 / 应用 / 模块 / 配置集”分层。环境隔离必须硬隔离，生产配置和测试配置不能只靠键名前缀区分。应用级配置放应用命名空间，公共配置放共享命名空间，但共享范围要克制。共享命名空间一多，改一个公共键会影响一片服务，排查时很难定位。</p>
<p>配置要有 schema。自由文本 KV 很灵活，也很容易写错类型。JSON Schema 可以约束必填字段、类型、范围、枚举、额外字段。配置中心发布前跑 schema 校验，CI 也跑一遍。下面是一个服务配置的 schema 示例。</p>
<pre><code class="language-json">{
  &quot;$schema&quot;: &quot;https://json-schema.org/draft/2020-12/schema&quot;,
  &quot;type&quot;: &quot;object&quot;,
  &quot;required&quot;: [&quot;http&quot;, &quot;database&quot;, &quot;feature&quot;],
  &quot;properties&quot;: {
    &quot;http&quot;: {
      &quot;type&quot;: &quot;object&quot;,
      &quot;required&quot;: [&quot;addr&quot;, &quot;timeout_ms&quot;],
      &quot;properties&quot;: {
        &quot;addr&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;pattern&quot;: &quot;^:[0-9]{2,5}$&quot; },
        &quot;timeout_ms&quot;: { &quot;type&quot;: &quot;integer&quot;, &quot;minimum&quot;: 100, &quot;maximum&quot;: 30000 }
      },
      &quot;additionalProperties&quot;: false
    },
    &quot;database&quot;: {
      &quot;type&quot;: &quot;object&quot;,
      &quot;required&quot;: [&quot;host&quot;, &quot;port&quot;, &quot;name&quot;],
      &quot;properties&quot;: {
        &quot;host&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;minLength&quot;: 1 },
        &quot;port&quot;: { &quot;type&quot;: &quot;integer&quot;, &quot;minimum&quot;: 1, &quot;maximum&quot;: 65535 },
        &quot;name&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;minLength&quot;: 1 }
      }
    },
    &quot;feature&quot;: {
      &quot;type&quot;: &quot;object&quot;,
      &quot;required&quot;: [&quot;new_checkout&quot;],
      &quot;properties&quot;: {
        &quot;new_checkout&quot;: { &quot;type&quot;: &quot;boolean&quot; }
      }
    }
  }
}
</code></pre>
<p>配置发布要有审批。生产配置变更至少两人可见，关键配置需要负责人审批。审批不是形式，重点是让变更人写清楚影响面。配置中心记录“谁在什么时候改了哪个键”只是审计，不能替代变更设计。</p>
<p>动态刷新要谨慎。配置中心推送新值，应用不一定能安全处理。线程池大小、连接池大小、缓存容量这类配置，运行时修改可能引发资源抖动。功能开关可以动态，基础设施参数最好重启生效。把配置分成“可热更新”和“需重启”两类，在配置元数据里标出来。</p>
<p>Spring Boot 里常用 <code>@ConfigurationProperties</code> 绑定配置，<code>@RefreshScope</code> 支持部分 Bean 刷新。代码要避免在业务逻辑里到处 <code>@Value</code> 散读，集中到配置类更好测试。下面是一个支付模块配置类的例子。</p>
<pre><code class="language-java">@ConfigurationProperties(prefix = &quot;app.payment&quot;)
@Validated
public record PaymentProperties(
        @NotBlank String endpoint,
        @Min(100) @Max(30000) int timeoutMs,
        @DefaultValue(&quot;3&quot;) int retries,
        SecretRef refundSigningKey
) {
}

@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfig {
}

@RefreshScope
@RestController
class FeatureController {
    @Value(&quot;${app.feature.new-checkout:false}&quot;)
    private boolean newCheckout;
}
</code></pre>
<p>配置中心要有本地兜底。配置中心挂了，应用不能全部起不来。启动关键配置保留本地默认值或本地快照，运行期配置读取失败时按策略处理。非关键开关读取失败可以沿用上次值；安全相关配置读取失败应失败关闭。兜底策略要写进设计文档，不要临场发挥。</p>
<p>配置中心不是远程数据库。把业务数据、租户配置、商品价格放进配置中心，查询频率高、事务要求强、数据量大，最后会把配置中心拖垮。配置中心适合低频读、集中治理的运行参数。业务数据归数据库，功能开关归开关平台，运行参数归配置中心。</p>
<p>配置变更要有灰度。先改一个实例或一个小流量分组，观察错误率、延迟、资源使用，再扩大范围。配置中心支持灰度发布最好；不支持就通过发布分组控制。全量推送很快，事故扩散也很快。</p>
<p>配置版本要可回滚。每次发布生成不可变版本号，回滚时按版本恢复，不要靠人工记忆改回旧值。版本号进入发布记录，应用启动日志打印配置版本。事故复盘时能回答“当时用的是哪版配置”。</p>
<p>配置读取要有缓存和超时。每次请求都远程读配置，延迟和故障面都会扩大。客户端本地缓存加短 TTL，配置中心不可用时使用缓存。缓存过期策略要明确，避免密钥或敏感配置长期驻留内存。</p>
<p>配置项要有负责人。负责人不是挂名，要能回答这个键为什么存在、什么场景下改、改了影响谁。长期无人维护的配置项要清理。配置中心里最危险的不是错误值，是没人知道用途的历史遗留键。</p>
<h2>四、密钥管理：不把秘密交给配置</h2>
<p>密钥管理的核心是缩小暴露面。密钥不进代码、不进镜像、不进普通配置文件、不进日志、不进工单截图。理想状态下，应用只持有“取密钥的身份”和“密钥引用”，真实密钥在运行时从密钥管理系统获取。OWASP 的密钥管理备忘单把密钥生命周期、存储、访问控制、轮换、审计都列为关键控制点，值得团队逐条对照。<a href="https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html">OWASP Secrets Management Cheat Sheet</a></p>
<p>密钥管理系统选型看使用场景。AWS Secrets Manager、GCP Secret Manager、Azure Key Vault 适合云上工作负载，和 IAM 集成紧密。HashiCorp Vault 适合多云、混合云、动态凭证场景，数据库凭据可以按需生成、自动过期。Kubernetes 原生 Secret 适合作为交付载体，不适合作为唯一密钥存储。External Secrets Operator 这类工具可以把外部密钥同步成 Kubernetes Secret，但同步后的 Secret 仍然要控制 RBAC 和加密。<a href="https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html">AWS Secrets Manager 最佳实践</a> <a href="https://developer.hashicorp.com/vault/docs/what-is-vault">HashiCorp Vault 文档</a></p>
<p>应用配置里放密钥引用，不放密钥值。比如配置中心里写 <code>db.password.secretRef = prod/app/db#password</code>，应用启动时通过工作负载身份去密钥管理系统读取。这样配置中心泄露不会直接泄露密钥，密钥轮换也不需要改配置中心。</p>
<p>AWS Secrets Manager 读取示例要加缓存和错误处理。缓存时间不宜过长，轮换后应用要能拿到新值。缓存失败不能静默返回旧密钥太久。下面是一个简化示例。</p>
<pre><code class="language-python">import json
import time
from botocore.exceptions import ClientError
import boto3


class SecretCache:
    def __init__(self, ttl_seconds: int = 300):
        self._client = boto3.client(&quot;secretsmanager&quot;)
        self._ttl = ttl_seconds
        self._cache: dict[str, tuple[float, dict]] = {}

    def get(self, secret_id: str) -&gt; dict:
        now = time.monotonic()
        hit = self._cache.get(secret_id)
        if hit and now &lt; hit[0]:
            return hit[1]

        try:
            resp = self._client.get_secret_value(SecretId=secret_id)
        except ClientError as exc:
            raise RuntimeError(f&quot;cannot load secret {secret_id}&quot;) from exc

        raw = resp.get(&quot;SecretString&quot;)
        if raw is None:
            raise RuntimeError(f&quot;secret {secret_id} has no SecretString&quot;)

        value = json.loads(raw)
        self._cache[secret_id] = (now + self._ttl, value)
        return value
</code></pre>
<p>数据库凭证优先用动态凭证。Vault 的数据库密钥引擎可以按角色生成短期账号，租约到期自动失效。应用不再持有长期数据库密码，泄露窗口从“几个月”缩短到“几分钟或几小时”。代价是应用要处理租约续期和连接重建。对高安全要求系统，这个代价值得。<a href="https://developer.hashicorp.com/vault/docs/secrets/databases">Vault 数据库密钥引擎文档</a></p>
<pre><code class="language-hcl">path &quot;secret/data/prod/payment/*&quot; {
  capabilities = [&quot;read&quot;]
}

path &quot;database/creds/payment-readonly&quot; {
  capabilities = [&quot;read&quot;]
}
</code></pre>
<p>密钥轮换要设计成双凭据过渡。新密钥生效，旧密钥保留一段时间的只读或验证窗口，应用逐步切换。直接删旧密钥会让正在运行的实例瞬间失败。轮换流程要自动化，手动轮换迟早会漏。AWS Secrets Manager 支持轮换 Lambda，文档给了轮换策略和版本阶段说明，值得按官方模式落地。<a href="https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html">AWS Secrets Manager 轮换文档</a></p>
<p>CI/CD 里不要放长期云密钥。GitHub Actions 可以用 OIDC 换取短期云凭证，仓库里不保存 <code>AWS_ACCESS_KEY_ID</code> 和 <code>AWS_SECRET_ACCESS_KEY</code>。工作负载身份绑定到仓库、分支、环境，权限按需最小化。长期密钥一旦进了 CI 变量，审计和轮换都会变复杂。<a href="https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect">GitHub Actions OIDC 文档</a></p>
<pre><code class="language-yaml">permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy
          aws-region: ap-southeast-1
</code></pre>
<p>Kubernetes 里同步外部密钥可以用 External Secrets Operator。它的价值是把密钥来源和交付解耦，但不要把同步出来的 Secret 当成“安全了”。RBAC、命名空间隔离、静态加密、审计日志一个都不能少。</p>
<pre><code class="language-yaml">apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-db
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: app-db
  data:
    - secretKey: APP_DB_PASSWORD
      remoteRef:
        key: prod/app/db
        property: password
</code></pre>
<p>日志脱敏要覆盖异常路径。很多泄露不是主动打印配置，而是异常堆栈把请求头、连接串、Token 带出来。HTTP 客户端日志、ORM 日志、网关访问日志都要配置脱敏规则。密钥字段名包含 <code>password</code>、<code>token</code>、<code>secret</code>、<code>key</code>、<code>authorization</code> 时默认打码。脱敏规则要测试，别等泄露后才发现正则写错。</p>
<p>本地开发密钥也要管理。把生产密钥复制到开发者电脑是最危险的习惯之一。本地用 1Password CLI、Doppler、SOPS 这类工具注入短期凭据。SOPS 加密文件可以进 Git，但解密密钥不能进 Git。开发者权限按环境分级，生产密钥默认不可读。</p>
<p>密钥事故要有预案。发现泄露后先吊销或轮换，再评估影响范围，最后补控制措施。不要先花几个小时写复盘。密钥管理系统审计日志要能查“谁在什么时候读了哪个密钥”。没有审计日志，影响范围只能靠猜。</p>
<h2>五、组合落地方案：分层、校验、审计</h2>
<p>推荐一套分层模型：代码默认值提供最小可运行配置；部署环境注入非敏感差异；配置中心管理需要集中治理的运行参数；密钥管理系统提供敏感凭证；应用启动时合并、校验、记录配置版本。优先级建议：代码默认值 &lt; 配置文件 &lt; 配置中心 &lt; 环境变量 &lt; 密钥管理系统。密钥管理系统不参与普通覆盖，它只负责敏感字段。</p>
<p>配置加载器要集中。业务代码不直接读环境变量，不直接读配置文件。统一入口负责合并、类型转换、校验、脱敏、记录版本。这样测试和排障都有固定入口。下面是一个简化的 Python 配置合并示例，只演示思路。</p>
<pre><code class="language-python">import json
import os
from pathlib import Path


def deep_set(target: dict, path: list[str], value):
    cur = target
    for part in path[:-1]:
        cur = cur.setdefault(part, {})
    cur[path[-1]] = value


def load_config(base_file: str) -&gt; dict:
    config = json.loads(Path(base_file).read_text())
    for key, value in os.environ.items():
        if not key.startswith(&quot;APP__&quot;):
            continue
        parts = key.removeprefix(&quot;APP__&quot;).lower().split(&quot;__&quot;)
        deep_set(config, parts, value)
    return config
</code></pre>
<p>发布流水线要检查配置。提交代码时跑配置 schema 校验、密钥扫描、配置引用检查。部署前渲染最终配置，做一次 dry-run。部署后打印配置版本和校验和，不打印值。配置版本和发布单关联，回滚时一起回滚。</p>
<p>配置测试分三层。单元测试验证默认值和类型转换；集成测试验证配置中心不可用时的兜底；端到端测试验证灰度开关和回滚。配置错误很难靠代码覆盖率发现，需要专门的配置契约测试。</p>
<p>可观测性要围绕配置建立。应用启动日志记录配置来源、版本、校验和。配置读取失败打指标，密钥读取失败打指标，配置刷新次数打指标。配置中心变更事件进入审计系统。事故发生时，先看配置版本有没有变化，再看代码版本。</p>
<p>迁移路线可以分三步。第一步，清理硬编码和仓库明文密钥，建立 <code>.env.example</code> 和密钥扫描。第二步，把多环境差异收敛到部署配置，给关键配置加 schema 和启动校验。第三步，引入配置中心和密钥管理系统，先接一个非核心服务，跑通审批、灰度、回滚、轮换，再推广。不要一次全量迁移，配置管理迁移本身也需要灰度。</p>
<p>常见反模式清单：<code>.env</code> 提交到 Git；生产密钥复制到本地；配置中心存明文密码；Kubernetes Secret 不加密；CI 里放长期云密钥；配置项没有负责人；共享命名空间乱放公共配置；动态刷新所有参数；配置变更没有审批；日志打印完整配置；密钥轮换没有双凭据过渡；配置中心故障没有本地兜底。每一条都对应真实事故。</p>
<p>配置管理做得好，平时存在感很低。它不会让业务功能更炫，但会让发布更稳、排障更快、审计更清楚。环境变量、配置中心、密钥管理各司其职，边界清楚，流程可执行，工具才有价值。把这套东西落到代码、流水线和值班手册里，才算真正完成配置管理。</p>