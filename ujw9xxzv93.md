<h1>持续集成流水线设计：从提交到部署的自动化</h1>
<p>流水线很容易写成一张很长的 YAML。看起来什么都有，真正跑起来却慢、脆、难改。问题通常不在工具，而在设计。提交、构建、测试、制品、部署、验证，这几个环节的目标不一样，失败代价也不一样。把它们塞进同一条流水线，所有阶段互相等待，反馈时间被拉长，开发者开始绕过流程。真正可用的设计，先把边界划清，再决定哪些步骤必须串行，哪些可以并行，哪些可以删除。</p>
<p>持续集成的核心不是“每次提交都跑全部测试”。核心是频繁把代码合入主干，尽早暴露集成问题。Martin Fowler 对持续集成的描述里，开发者每天多次提交，构建和测试自动化，失败后优先修复。这个原则放到今天仍然成立。工具变了，提交节奏和反馈速度仍然是根本。<a href="https://martinfowler.com/articles/continuousIntegration.html">持续集成的基本实践</a></p>
<h2>先定流水线边界</h2>
<p>一条从提交到部署的流水线，至少分成四层。提交层负责快速检查，几分钟内给出结果。构建层产出可复用制品，保证一次构建、多处部署。验证层覆盖单元、集成、契约、端到端测试，不同测试放在不同阶段。部署层负责环境推进、审批、渐进式发布和回滚。层次不清，流水线就会变成“所有事情都在一起”的黑箱。</p>
<p>提交层要快。格式化、静态检查、编译、单元测试、依赖漏洞检查，这些放在合并请求里跑。慢测试放到主干构建或夜间任务。反馈时间超过十分钟，开发者就会切走注意力。合并队列能缓解主干频繁失败的问题，但它不是慢流水线的解药。GitHub 的合并队列文档明确说，它会在合并前创建临时分支并运行必需检查，通过后才合并。<a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue">GitHub 合并队列</a></p>
<p>构建层要稳定。依赖版本锁定，构建环境固定，产物带唯一版本号。构建脚本不要在开发机和 CI 上表现不同。容器化能减少差异，但容器不是万能药。镜像基础层、系统包、编译参数、环境变量，任何一项漂移都会让“本地能过、CI 不过”反复出现。把构建环境当成产品维护，流水线才可预测。</p>
<p>验证层要分层。单元测试覆盖逻辑分支，集成测试覆盖数据库、消息队列、外部服务边界，契约测试覆盖服务之间的接口约定，端到端测试只保留少量关键路径。测试金字塔不是教条，它提醒我们别把大量业务逻辑压在浏览器测试里。浏览器测试慢、脆弱、定位困难，适合验证“用户能否完成关键任务”，不适合验证每个分支。<a href="https://martinfowler.com/articles/practical-test-pyramid.html">实用测试金字塔</a></p>
<p>部署层要可重复。部署脚本、环境配置、数据库迁移、回滚策略都要版本化。手工 SSH 上服务器、手工改配置、手工执行 SQL，这些动作会制造不可追踪的变更。部署流水线应该像构建流水线一样，有输入、有输出、有日志、有失败处理。一次部署失败，应该能回答三个问题：部署了什么版本，改了什么配置，如何退回上一个稳定版本。</p>
<br>https://iz.ijxzvm.cn/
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
<br>https://fw.iisxzf.cn/<h2>提交阶段：让问题尽早暴露</h2>
<p>提交阶段的第一目标不是“全面”，是“快速且可信”。开发者在本地提交前能跑的检查，尽量不要留到 CI。格式化、lint、类型检查、单元测试，本地钩子可以拦住一部分低级问题。pre-commit 这类工具能把检查绑定到提交动作上，减少无意义的 CI 往返。<a href="https://pre-commit.com/">pre-commit 框架</a></p>
<p>提交信息也值得规范。不是为了好看，是为了让流水线能根据变更类型做判断。文档变更不必跑完整端到端测试，依赖升级可以走专门的审查路径，数据库迁移需要额外检查。Conventional Commits 提供了一套轻量约定，把提交类型、范围、破坏性变更写进消息里。工具可以解析它，人也可以快速读懂。<a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a></p>
<p>分支策略直接影响流水线复杂度。长期存在的功能分支越多，合并冲突越大，集成风险越晚暴露。主干开发配合短生命周期分支，能让集成问题更早出现。短分支不意味着不需要代码审查。它意味着审查和合并之间的时间要短，分支不要活几周。流水线应该围绕“合入主干”设计，而不是围绕“每个分支都长期部署一套环境”设计。<a href="https://trunkbaseddevelopment.com/">主干开发</a></p>
<p>路径过滤是提交阶段的实用技巧。前端改动触发前端测试，后端改动触发后端测试，基础设施改动触发计划检查和策略检查。路径过滤不能替代全量构建。合并到主干时仍然需要完整验证。路径过滤的价值在合并请求阶段，让无关任务不占用队列。GitLab CI 的 rules 支持根据文件变化、分支、合并请求事件决定任务是否运行。<a href="https://docs.gitlab.com/ee/ci/yaml/#rules">GitLab CI rules</a></p>
<p>并发控制也重要。同一分支连续推送两次，旧流水线应该被取消。否则队列里堆满过期构建，反馈时间被拖长。GitHub Actions 的 concurrency 可以按分支或工作流分组，新任务取消旧任务。<a href="https://docs.github.com/en/actions/using-jobs/using-concurrency">GitHub Actions concurrency</a></p>
<pre><code class="language-yaml">name: ci
on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      backend: ${{ steps.filter.outputs.backend }}
      frontend: ${{ steps.filter.outputs.frontend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            backend:
              - 'server/'
              - 'pom.xml'
            frontend:
              - 'web/'
              - 'package-lock.json'

  backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - run: mvn -B -ntp verify

  frontend:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
          cache-dependency-path: web/package-lock.json
      - run: npm ci
        working-directory: web
      - run: npm test -- --runInBand
        working-directory: web
</code></pre>
<h2>构建阶段：一次构建，多处部署</h2>
<p>构建阶段的目标是产出不可变制品。同一个提交，构建一次，生成带版本号的镜像或包。测试环境、预发环境、生产环境都使用同一个制品。部署时只改变配置和运行时参数，不重新编译。12-Factor 把构建、发布、运行拆成三个阶段，构建是代码到制品，发布是制品加配置，运行是启动进程。这个拆分能避免“测试环境构建一次、生产环境再构建一次”的漂移。<a href="https://12factor.net/build-release-run">12-Factor Build, Release, Run</a></p>
<p>版本号要可追溯。语义化版本适合库和公开制品，内部服务可以用提交哈希加构建序号。版本号不要手工填写。流水线根据提交、标签、构建号自动生成。制品仓库保存版本、校验和、构建来源。回滚时按版本号找制品，不靠“重新跑一次流水线”。重新构建可能得到不同依赖，也可能得到不同基础镜像。</p>
<p>依赖锁定是构建可复现的基础。锁文件要提交。CI 使用锁文件安装依赖，不要用浮动版本。依赖升级交给机器人处理，升级后跑测试，合并后进入构建。Dependabot、Renovate 这类工具能定期提出升级请求。升级不是越多越好，关键依赖要分批推进，避免一次升级几十个包导致问题难以定位。<a href="https://docs.github.com/en/code-security/dependabot">Dependabot 文档</a></p>
<p>缓存能加速构建，也能制造假象。缓存键要包含锁文件哈希、构建参数、工具版本。缓存命中后仍然要校验产物。不要把缓存当成正确性来源。Maven、npm、Gradle、Docker layer 缓存都有失效策略。缓存跨分支共享时要小心，污染缓存会让奇怪问题反复出现。GitLab CI 的缓存文档明确区分 cache 和 artifacts，cache 用于加速，artifacts 用于传递产物。<a href="https://docs.gitlab.com/ee/ci/caching/">GitLab CI 缓存</a></p>
<pre><code class="language-dockerfile"># syntax=docker/dockerfile:1.7
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN ./mvnw -B -ntp dependency:go-offline
COPY src src
RUN ./mvnw -B -ntp package -DskipTests

FROM eclipse-temurin:21-jre
RUN useradd -r -u 10001 app
WORKDIR /app
COPY --from=build /src/target/app.jar /app/app.jar
USER app
EXPOSE 8080
ENTRYPOINT [&quot;java&quot;, &quot;-XX:MaxRAMPercentage=75&quot;, &quot;-jar&quot;, &quot;/app/app.jar&quot;]
</code></pre>
<h2>测试分层：不要把所有信心押在 E2E</h2>
<p>单元测试是流水线的地基。它们快、稳定、定位准。业务规则、边界条件、错误分支，应该尽量在单元测试覆盖。单元测试不依赖网络、不依赖真实数据库、不依赖外部服务。测试里出现随机端口、真实时钟、真实文件系统，往往意味着它已经不是单元测试。</p>
<p>集成测试负责验证边界。数据库迁移能否执行，ORM 映射是否正确，消息队列能否收发，HTTP 客户端能否处理超时和重试。集成测试可以慢一些，但要有明确范围。Testcontainers 能在测试期间启动真实数据库、消息队列、缓存，用完销毁。它比内存数据库更接近真实环境，也比共享测试环境更可控。<a href="https://testcontainers.com/">Testcontainers</a></p>
<pre><code class="language-java">@Testcontainers
class OrderRepositoryTest {
    @Container
    static PostgreSQLContainer&lt;?&gt; pg = new PostgreSQLContainer&lt;&gt;(&quot;postgres:16-alpine&quot;)
        .withDatabaseName(&quot;orders&quot;)
        .withUsername(&quot;test&quot;)
        .withPassword(&quot;test&quot;);

    static OrderRepository repository;

    @BeforeAll
    static void setup() {
        var ds = new PGSimpleDataSource();
        ds.setURL(pg.getJdbcUrl());
        ds.setUser(pg.getUsername());
        ds.setPassword(pg.getPassword());
        Flyway.configure().dataSource(ds).load().migrate();
        repository = new OrderRepository(ds);
    }

    @Test
    void saves_and_loads_order() {
        var id = repository.save(new Order(&quot;A-100&quot;, 2));
        var loaded = repository.findById(id).orElseThrow();
        assertEquals(&quot;A-100&quot;, loaded.sku());
        assertEquals(2, loaded.quantity());
    }
}
</code></pre>
<p>契约测试解决服务之间的“我以为你知道”。消费者定义期望，提供者验证契约。契约测试比端到端测试快，比单元测试更接近真实接口。它不能替代集成测试，但能减少联调阶段的意外。契约变更需要版本化，破坏性变更要显式处理。</p>
<p>端到端测试保留关键路径。登录、下单、支付、退款，这类跨系统流程值得覆盖。端到端测试要少、要稳、要可诊断。失败时保存截图、日志、追踪 ID、请求响应。测试数据要隔离，不要依赖共享环境的脏数据。端到端测试环境要可重建，失败后能快速重置。Google 的测试分类文章把测试按大小和资源需求区分，提醒团队别把大量测试放进最慢的层级。<a href="https://testing.googleblog.com/2010/12/test-sizes.html">测试大小分类</a></p>
<p>测试并行能缩短反馈时间，但并行会放大资源竞争。数据库连接池、临时端口、共享缓存、测试数据冲突，都会让并行测试变得不稳定。并行前先做隔离。每个测试用独立 schema、独立命名空间、独立队列。测试分片要按耗时均衡，不要简单按文件数量切分。失败重试要谨慎。重试只能处理已知的瞬时故障，不能掩盖真实缺陷。重试次数和原因要记录，频繁重试的测试应该被修复或删除。</p>
<h2>制品与供应链安全</h2>
<p>流水线产出制品，也产出信任。制品仓库要保存镜像、包、校验和、签名、来源证明。SBOM 记录依赖清单，漏洞扫描根据 SBOM 判断影响范围。签名证明制品由谁、在什么流水线、用什么源码构建。SLSA 把供应链安全分成多个层级，核心是构建过程可追溯、构建平台可信、产物有来源证明。<a href="https://slsa.dev/spec/v1.0/levels">SLSA 规范</a></p>
<p>镜像扫描要放在构建后、部署前。扫描结果要能阻断高危漏洞。扫描不是一次性任务，基础镜像更新后要重新扫描。Trivy 可以扫描容器镜像、文件系统、依赖清单，输出多种格式。扫描结果进入流水线报告，严重问题阻断发布，低危问题进入跟踪列表。<a href="https://trivy.dev/">Trivy 文档</a></p>
<p>签名让部署端能验证制品来源。Cosign 支持对容器镜像签名，公钥可以放在集群策略里。部署时验证签名，未签名或签名不匹配的镜像不能运行。签名密钥要放在密钥管理系统里，不要写进仓库。CI 通过 OIDC 获取短期凭证，减少长期密钥泄露风险。GitHub Actions 的 OIDC 文档说明工作流可以请求短期令牌，换取云平台凭证，不需要把长期密钥存进仓库。<a href="https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect">GitHub Actions OIDC</a></p>
<pre><code class="language-bash">syft &quot;$IMAGE&quot; -o spdx-json &gt; sbom.spdx.json
trivy image --exit-code 1 --severity CRITICAL,HIGH &quot;$IMAGE&quot;
cosign sign --key env://COSIGN_PRIVATE_KEY &quot;$IMAGE&quot;
cosign attest --key env://COSIGN_PRIVATE_KEY \
  --predicate sbom.spdx.json \
  --type spdxjson &quot;$IMAGE&quot;
</code></pre>
<p>供应链安全不是“加一个扫描步骤”。它涉及依赖来源、构建隔离、凭证权限、制品签名、部署验证。OWASP 的 CI/CD 安全 Top 10 把流水线配置错误、凭证泄露、依赖混淆、制品完整性等问题列出来。流水线本身也是攻击面。<a href="https://owasp.org/www-project-top-10-ci-cd-security-risks/">OWASP CI/CD 安全风险</a></p>
<h2>部署阶段：环境推进与渐进式发布</h2>
<p>部署流水线要把“发布”和“上线”分开。发布是制品进入环境，上线是用户流量切过去。蓝绿、金丝雀、滚动更新，都是流量切换策略。Kubernetes Deployment 默认滚动更新，通过 maxSurge 和 maxUnavailable 控制替换节奏。滚动更新能减少停机，但不能自动判断新版本是否健康。就绪探针、存活探针、启动探针要配置合理。<a href="https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/">Kubernetes 探针</a></p>
<p>GitOps 把集群状态放进 Git。Argo CD 持续对比 Git 仓库和集群实际状态，发现漂移后同步。部署变成提交变更，审查变成合并请求。回滚变成 revert 提交。GitOps 不是万能药，它要求集群状态可声明、密钥管理清晰、环境差异可控。Argo CD 官方文档强调它支持多集群、同步策略、健康检查、漂移检测。<a href="https://argo-cd.readthedocs.io/en/stable/">Argo CD 文档</a></p>
<pre><code class="language-yaml">apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://git.example.com/platform/deploy.git
    targetRevision: main
    path: envs/prod/orders
  destination:
    server: https://kubernetes.default.svc
    namespace: orders
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=false
</code></pre>
<p>渐进式发布要绑定指标。金丝雀发布先切少量流量，观察错误率、延迟、饱和度。指标正常再扩大流量。指标异常自动回滚。Argo Rollouts 支持 canary、blue-green、analysis。AnalysisTemplate 可以查询 Prometheus，根据成功率或延迟决定继续还是中止。<a href="https://argoproj.github.io/argo-rollouts/features/canary/">Argo Rollouts Canary</a></p>
<pre><code class="language-yaml">apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: orders
spec:
  replicas: 10
  strategy:
    canary:
      stableService: orders-stable
      canaryService: orders-canary
      trafficRouting:
        nginx:
          stableIngress: orders-stable
          canaryIngress: orders-canary
      steps:
        - setWeight: 5
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: success-rate
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 50
        - pause: { duration: 10m }
</code></pre>
<p>数据库迁移要单独设计。应用可以回滚，数据库回滚通常代价高。扩展-收缩模式先加新字段、双写、回填、切读、删旧字段。每个阶段都可以独立部署和回滚。迁移脚本要版本化，执行前备份，执行后验证。Flyway 这类工具用版本化迁移记录数据库变更，保证环境之间迁移顺序一致。<a href="https://documentation.red-gate.com/flyway">Flyway 文档</a></p>
<p>功能开关能把发布和启用分开。代码先部署，开关默认关闭。需要时按用户、租户、百分比打开。开关不是永久配置，过期开关要清理。功能开关适合降低发布风险，不适合替代分支策略。开关过多会让测试矩阵爆炸，也会让代码路径难以理解。<a href="https://martinfowler.com/articles/feature-toggles.html">功能开关</a></p>
<h2>部署后验证与回滚</h2>
<p>部署完成不等于发布成功。部署后验证要检查应用 readiness、关键接口、核心业务指标、错误日志、追踪链路。验证脚本要幂等，可以重复执行。验证失败触发回滚，不要等人手工判断。回滚目标要明确：上一个稳定镜像、上一个配置版本、上一个数据库迁移状态。回滚演练要定期做，否则回滚脚本只是文档里的传说。</p>
<p>可观测性要进入流水线。每次部署打上版本标签、提交哈希、环境标签。日志、指标、追踪都带这些标签。发布后对比新旧版本错误率、P95 延迟、吞吐量。Google SRE 的发布工程实践强调渐进式发布、金丝雀、错误预算和自动化回滚。发布不是终点，是观测的开始。<a href="https://sre.google/sre-book/release-engineering/">Google SRE 发布工程</a></p>
<p>告警要可行动。部署期间屏蔽已知噪音，但不要屏蔽所有告警。发布窗口内提高关键指标敏感度，发现异常快速回滚。发布后恢复常规告警。告警规则要版本化，和部署配置一起审查。告警阈值不能拍脑袋，要基于历史数据和 SLO。</p>
<h2>流水线工程化：可维护、可复用、可审计</h2>
<p>流水线代码也是代码。重复的 YAML 会腐烂。公共步骤抽成 reusable workflow、composite action、GitLab CI include、Jenkins shared library。参数要有默认值，版本要固定。复用不是把所有东西塞进一个模板，而是把稳定不变的步骤封装，把差异留给调用方。GitHub Actions 的 reusable workflows 支持跨仓库复用，调用方可以传参、传密钥、继承权限。<a href="https://docs.github.com/en/actions/using-workflows/reusing-workflows">GitHub Actions 复用工作流</a></p>
<p>权限要最小化。CI 令牌只给需要的作用域。部署 job 才拿部署凭证，测试 job 不拿生产密钥。云平台使用 OIDC 短期凭证，密钥管理系统按环境隔离。密钥不要出现在日志里，不要写进制品，不要通过命令行参数传递。Vault 这类系统提供动态凭证、租约、审计日志，适合多环境密钥管理。<a href="https://developer.hashicorp.com/vault/docs">Vault 文档</a></p>
<p>流水线要可审计。谁触发了构建，用了哪个提交，跑了哪些测试，产出了哪个制品，部署到哪个环境，谁批准了发布，全部可查。审计不是形式，它能在故障复盘时回答“到底发生了什么”。保留构建日志、测试报告、扫描报告、部署记录。保留周期按合规要求设置，不要无限堆积。</p>
<p>成本也要管理。流水线分钟数、缓存存储、制品仓库、测试环境，都会产生费用。合并请求取消过期任务，夜间清理临时环境，制品设置保留策略，缓存设置过期时间。成本优化不能牺牲反馈速度。最贵的不是 CI 分钟，是开发者等待和上下文切换。</p>
<h2>常见坑</h2>
<p>第一个坑是“假绿”。测试跳过、扫描忽略、部署验证只检查进程存活。流水线显示绿色，生产已经坏了。假绿比红灯更危险。修复假绿要优先于增加新检查。</p>
<p>第二个坑是“全能流水线”。一个 job 做构建、测试、扫描、部署，失败后不知道哪一步出问题。阶段拆分要清晰，日志要分段，失败要快速定位。</p>
<p>第三个坑是“环境漂移”。测试环境手工改配置，生产环境另一套配置。部署成功依赖某台机器的特殊状态。环境要代码化，配置要版本化，漂移要检测。</p>
<p>第四个坑是“审批瓶颈”。每次生产部署都要等某个人点按钮。审批不是越多越好。低风险变更自动发布，高风险变更保留审批。审批人要能看到变更内容、测试结果、扫描结果、回滚方案。</p>
<p>第五个坑是“重试掩盖问题”。测试失败自动重试三次，部署失败自动重试五次。瞬时故障可以重试，逻辑缺陷不能。重试要记录原因，频繁重试的步骤要修复。</p>
<p>第六个坑是“没有回滚演练”。回滚脚本写了两年没跑过。数据库迁移不可逆，镜像仓库没有旧版本，配置开关失效。回滚能力要像发布能力一样被测试。</p>
<h2>一个可落地的参考流水线</h2>
<p>下面这个例子把提交检查、构建、扫描、签名、GitOps 更新串起来。它不追求覆盖所有场景，重点展示阶段边界。实际落地时，测试矩阵、环境推进、审批策略按团队情况调整。</p>
<pre><code class="language-yaml">name: release
on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write
  packages: write

env:
  IMAGE: ghcr.io/example/orders
  VERSION: ${{ github.sha }}

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - run: mvn -B -ntp verify

  build:
    needs: verify
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.image }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo &quot;image=$IMAGE:$VERSION&quot; &gt;&gt; &quot;$GITHUB_OUTPUT&quot;
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.image }}

  scan-sign:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
      packages: write
    steps:
      - uses: sigstore/cosign-installer@v3
      - run: |
          trivy image --exit-code 1 --severity CRITICAL,HIGH &quot;${{ needs.build.outputs.image }}&quot;
          syft &quot;${{ needs.build.outputs.image }}&quot; -o spdx-json &gt; sbom.spdx.json
          cosign sign --yes &quot;${{ needs.build.outputs.image }}&quot;
          cosign attest --yes --predicate sbom.spdx.json \
            --type spdxjson &quot;${{ needs.build.outputs.image }}&quot;

  deploy-dev:
    needs: scan-sign
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: actions/checkout@v4
      - name: Update image tag
        run: |
          yq -i '.spec.template.spec.containers[0].image = strenv(IMAGE)' \
            envs/dev/orders/deployment.yaml
          git config user.name &quot;ci-bot&quot;
          git config user.email &quot;ci-bot@example.com&quot;
          git add envs/dev/orders/deployment.yaml
          git commit -m &quot;deploy orders ${GITHUB_SHA::7} to dev&quot;
          git push
        env:
          IMAGE: ${{ needs.build.outputs.image }}
</code></pre>
<p>生产环境推进不要和开发环境绑在同一条自动路径上。开发环境可以自动部署，预发环境自动部署并跑冒烟测试，生产环境按策略审批后部署。审批放在环境配置里，不要写死在脚本里。部署 job 只负责更新声明式配置，由 Argo CD 同步到集群。流水线不直接操作生产集群，减少权限暴露。</p>
<h2>落地路线</h2>
<p>第一周先做最小可用流水线。合并请求触发格式化、编译、单元测试。主干合并触发构建和镜像推送。所有环境使用同一个制品。先让反馈时间降下来，再增加检查。</p>
<p>第二到第四周补测试分层。把慢测试从合并请求阶段移走。引入集成测试容器。端到端测试只保留关键路径。测试结果、耗时、失败原因进入报告。清理频繁失败的测试。</p>
<p>第一个月到第三个月补部署流水线。环境配置代码化。引入 GitOps。生产部署加审批和渐进式发布。配置就绪探针、存活探针、启动探针。做一次回滚演练。把部署版本标签打到日志和指标里。</p>
<p>第三个月以后补供应链安全。生成 SBOM，扫描高危漏洞，签名镜像，部署时验证签名。CI 凭证改用 OIDC 短期令牌。依赖升级自动化。流水线权限按 job 最小化。</p>
<p>持续集成流水线的设计没有标准答案。有标准问题：反馈够快吗，制品可追溯吗，测试可信吗，部署可重复吗，失败能回滚吗。每一条都能用具体工程手段回答。工具只是载体。流程、边界、观测、回滚，才是从提交到部署自动化的骨架。</p>