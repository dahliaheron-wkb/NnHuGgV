<h1>容器化构建：Dockerfile 最佳实践与多阶段构建</h1>
<p>Dockerfile 经常被当成一串命令的集合。写起来很快，跑起来也能用。问题通常不在第一次构建，而在半年后的 CI：缓存命中率越来越低，镜像从 200MB 涨到 1.2GB，漏洞扫描报告里多出几百个包，构建时间从三分钟变成二十分钟。回头一看，根源大多在最初那份 Dockerfile 里。Docker 官方最佳实践把构建缓存、构建上下文、镜像层、最小化安装这些问题放在很靠前的位置，这些建议看起来朴素，落到生产环境都对应真实的成本。<a href="https://docs.docker.com/build/building/best-practices/">Best practices for writing Dockerfiles</a></p>
<p>容器化构建的第一层认识：Dockerfile 不是部署脚本，而是构建说明书。它描述输入、步骤、产物和运行环境。输入越干净，步骤越稳定，产物越可控。多阶段构建不是高级技巧，它解决的是构建工具链和运行环境混在一起的老问题。构建阶段需要编译器、包管理器、测试工具，运行阶段只需要二进制、运行时和配置。两者放在同一个镜像里，体积和安全面都会失控。<a href="https://docs.docker.com/build/building/multi-stage/">Multi-stage builds</a></p>
<h2>构建上下文先于 Dockerfile</h2>
<p>很多人调 Dockerfile 很认真，却忽略 <code>docker build .</code> 最后那个点。这个点代表构建上下文。Docker 客户端会把上下文里的文件发送给构建器，除非被 <code>.dockerignore</code> 排除。上下文里躺着 <code>node_modules</code>、<code>.git</code>、本地数据库、日志、压缩包，构建还没开始，传输和扫描已经付出了代价。官方文档对构建上下文的解释很直接：上下文是构建器可访问的文件集合，不是整个磁盘，也不是 Dockerfile 所在目录这么简单。<a href="https://docs.docker.com/build/building/context/">Build context</a></p>
<p><code>.dockerignore</code> 是最便宜的优化。它不改变业务代码，不影响运行逻辑，只减少构建器看到的无关文件。一个 Node 项目如果不忽略 <code>node_modules</code>，本地安装的依赖可能被复制进镜像，和镜像内 <code>npm ci</code> 的结果打架。一个 Java 项目如果不忽略 <code>target</code>，旧构建产物可能被误复制。一个仓库如果不忽略 <code>.env</code>，密钥还有进入镜像层的风险。<a href="https://docs.docker.com/build/building/context/#dockerignore-files">.dockerignore</a></p>
<pre><code class="language-dockerignore">.git
.gitignore
node_modules
dist
build
target
coverage
*.log
.env
.env.*
!.env.example
Dockerfile
.dockerignore
README.md
</code></pre>
<p><code>.dockerignore</code> 也要有边界。有人把整个目录都排除，后面又用 <code>COPY . .</code>，结果配置文件没进镜像，构建在 CI 上失败，本地却正常。比较稳妥的做法是先写下必须进入构建的文件类型，再排除明显无关的目录。前端项目通常需要源码、锁文件、构建配置、静态资源。后端项目通常需要源码、依赖描述文件、构建脚本。测试数据、文档、截图、本地缓存大多不需要。</p>
<p>构建上下文还会影响缓存。文件内容变化会改变 <code>COPY</code> 指令对应的缓存键。上下文里无关文件频繁变化，<code>COPY . .</code> 这一层就频繁失效。把依赖描述文件单独复制、单独安装依赖，再复制源码，是缓存友好的常见写法。这个顺序不是仪式，它让依赖安装层在源码变化时继续命中缓存。Docker 官方缓存文档把这种分层思路讲得很清楚：缓存键由指令和输入决定，输入稳定，缓存才稳定。<a href="https://docs.docker.com/build/cache/">Build cache</a></p>
<h2>基础镜像决定了下限</h2>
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
<br>https://fw.iisxzf.cn/基础镜像选择没有唯一答案，但有明确的取舍。<code>alpine</code> 体积小，包管理器和 libc 与 Debian/Ubuntu 不同，某些二进制依赖 glibc 时会踩坑。<code>slim</code> 比完整发行版小，兼容性通常比 Alpine 稳一些。<code>distroless</code> 更接近只包含运行时和必要文件，没有 shell、包管理器，攻击面小，调试也少一些便利。官方镜像、发行版镜像、语言官方镜像、distroless 镜像，各有适用场景。<a href="https://docs.docker.com/trusted-content/official-images/">Docker Official Images</a></p>
<p>基础镜像不要只写 <code>latest</code>。<code>latest</code> 不是版本承诺，它只是标签。今天构建成功，明天基础镜像更新，构建结果可能变化。生产环境至少固定主版本和发行版，例如 <code>node:20-bookworm-slim</code>、<code>python:3.12-slim</code>、<code>eclipse-temurin:21-jre-jammy</code>。更严格的做法是固定到 digest，把镜像内容锁死。固定 digest 会牺牲自动更新，换来可复现。团队需要决定多久更新一次基础镜像，谁负责跟进安全修复。<a href="https://docs.docker.com/reference/dockerfile/#from">Dockerfile reference: FROM</a></p>
<p>基础镜像也要看维护状态。长期不更新的镜像，即使体积小，也不适合作为生产底座。安全扫描报告里的基础镜像漏洞，很多来自系统包。换一个更小的运行镜像，或者把构建工具移出运行镜像，往往比在运行镜像里逐个升级系统包更有效。Docker 安全最佳实践建议减少镜像中的软件数量，这不是口号，软件越少，需要跟踪的 CVE 越少。<a href="https://docs.docker.com/develop/security-best-practices/">Docker security best practices</a></p>
<h2>层、缓存与指令顺序</h2>
<p>Dockerfile 的每条指令都会形成层或构建步骤。<code>RUN</code>、<code>COPY</code>、<code>ADD</code> 这类指令对缓存尤其敏感。把变化频繁的指令放在后面，把变化少的指令放在前面，是缓存优化的基本盘。依赖描述文件变化频率低于业务源码，所以先复制锁文件、安装依赖，再复制源码。这个顺序在 Node、Python、Java、Go 项目里都成立。<a href="https://docs.docker.com/build/cache/optimize/">Optimize build cache</a></p>
<p><code>RUN</code> 合并有过一段被滥用的历史。为了减少层数，把所有命令塞进一行，加一堆 <code>&amp;&amp;</code>，可读性很差，缓存粒度也很粗。现在更值得关注的是命令是否产生稳定结果、是否留下无用文件、是否能利用缓存挂载。层数不是唯一指标。把 <code>apt-get update</code> 和 <code>apt-get install</code> 放在同一个 <code>RUN</code> 里仍然重要，分开写可能因为缓存导致安装时使用过期的包索引。官方文档也提醒，包管理器缓存和索引文件应在同一层清理。<a href="https://docs.docker.com/build/building/best-practices/#run">Best practices: RUN</a></p>
<pre><code class="language-Dockerfile"># 不推荐：索引和安装分离，缓存可能让索引过期
RUN apt-get update
RUN apt-get install -y curl

# 更稳妥：更新、安装、清理放在同一个 RUN
RUN apt-get update \
    &amp;&amp; apt-get install -y --no-install-recommends curl ca-certificates \
    &amp;&amp; rm -rf /var/lib/apt/lists/*
</code></pre>
<p><code>apt-get upgrade</code> 在 Dockerfile 里要谨慎。它会把基础镜像里的包升到未知状态，构建结果不稳定，也可能引入新的兼容问题。基础镜像的安全更新应该通过更新基础镜像标签或 digest 来完成。运行镜像里临时 <code>upgrade</code> 看似修了漏洞，实际让镜像不可复现。这个取舍在安全评审里经常被问到，回答要基于团队的基础镜像更新机制，而不是在 Dockerfile 里打补丁。<a href="https://docs.docker.com/build/building/best-practices/#apt-get">Best practices: apt-get</a></p>
<p>多行参数排序是另一个小细节。<code>apt-get install</code> 的包列表按字母排序，<code>pip install</code> 的依赖按文件管理，<code>apk add</code> 的包也尽量稳定排序。排序不会提升运行性能，它减少无意义 diff，让代码评审更容易看出新增了哪个包。包列表变化会触发缓存失效，排序本身不解决缓存问题，但能让变化原因更清楚。Docker 官方最佳实践也建议对多行参数排序，目的是可读性和可维护性。<a href="https://docs.docker.com/build/building/best-practices/#sort-multi-line-arguments">Best practices: sort multi-line arguments</a></p>
<h2>少装、晚装、运行阶段不装</h2>
<p>镜像里的每个包都要付出体积、启动扫描、漏洞跟踪的代价。构建阶段需要 <code>gcc</code>、<code>make</code>、<code>git</code>、测试框架，运行阶段通常不需要。有人图省事，在运行镜像里保留完整构建工具链，理由是“以后可能调试”。这个理由很贵。调试可以靠临时 debug 镜像、<code>docker exec</code> 进入带工具的容器、或者单独的多阶段目标，不必让生产镜像长期背着一套编译器。<a href="https://docs.docker.com/build/building/multi-stage/#name-your-build-stages">Multi-stage builds: name your build stages</a></p>
<p><code>--no-install-recommends</code> 在 Debian/Ubuntu 上很实用。推荐依赖会悄悄增加很多包，很多包对当前服务没有价值。<code>rm -rf /var/lib/apt/lists/*</code> 清理包索引，<code>npm cache clean --force</code> 清理 npm 缓存，<code>pip --no-cache-dir</code> 避免 pip 缓存，<code>go clean -cache</code> 在普通构建里未必需要，使用 BuildKit 缓存挂载更合适。清理动作要和安装动作放在同一层，否则上一层留下的文件仍然在镜像历史里。<a href="https://docs.docker.com/build/building/best-practices/#minimize-the-number-of-layers">Best practices: minimize layers</a></p>
<pre><code class="language-Dockerfile">FROM debian:12-slim

RUN apt-get update \
    &amp;&amp; apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        tzdata \
    &amp;&amp; rm -rf /var/lib/apt/lists/*
</code></pre>
<p>“晚装”还有一层意思：把不需要进入最终镜像的安装放在构建阶段。构建阶段可以放心使用完整镜像，运行阶段只复制产物。Go 项目用 <code>golang</code> 镜像编译，运行阶段用 <code>distroless/static</code> 或 <code>scratch</code>。Java 项目用 JDK 构建，运行阶段用 JRE。前端项目用 Node 构建，运行阶段用 Nginx 或静态文件服务器。构建工具留在构建阶段，运行镜像自然瘦下来。<a href="https://docs.docker.com/build/building/multi-stage/">Multi-stage builds</a></p>
<h2>构建参数、环境变量与秘密</h2>
<p><code>ARG</code> 和 <code>ENV</code> 经常被混用。<code>ARG</code> 是构建时参数，默认不进入最终镜像的运行环境，但会出现在构建历史和缓存键里。<code>ENV</code> 会进入镜像配置，影响运行时。把密钥放进 <code>ARG</code> 不是安全做法，构建历史、镜像元数据、CI 日志都可能泄露。Docker 官方文档对 <code>ARG</code> 和 <code>ENV</code> 的边界有明确说明，构建参数适合版本号、构建开关，不适合密码和令牌。<a href="https://docs.docker.com/build/building/variables/#arg-and-env">ARG and ENV</a></p>
<p>构建秘密应该用 BuildKit 的 secret 挂载。秘密在构建时临时挂载，不写入镜像层，不进入缓存。npm 私有源、Maven <code>settings.xml</code>、pip 私有索引认证、Git 凭据，都适合这种方式。<code>COPY</code> 密钥文件再删除并不能真正删除，文件仍在历史层里。<code>RUN --mount=type=secret</code> 是更干净的方案。<a href="https://docs.docker.com/build/building/secrets/">Build secrets</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM node:20-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
</code></pre>
<pre><code class="language-bash">docker build \
  --secret id=npmrc,src=&quot;$HOME/.npmrc&quot; \
  -t example/app:dev .
</code></pre>
<p>构建参数还会影响缓存。<code>ARG</code> 的值变化会让后续指令缓存失效。把 <code>ARG</code> 放在合适的位置，避免无意义地打断缓存。例如 <code>ARG APP_VERSION</code> 如果只用于生成标签，可以放在靠后的阶段。<code>ARG</code> 放在 <code>FROM</code> 前可以用于选择基础镜像，但它会影响后续所有层。缓存设计要和参数使用一起看，不能只看 Dockerfile 行数。<a href="https://docs.docker.com/build/building/variables/">Build arguments</a></p>
<h2>运行身份与文件权限</h2>
<p>容器默认以 root 运行。这个默认值在开发环境很方便，在生产环境不合适。应用被攻破后，root 身份会放大影响。运行镜像创建普通用户，<code>USER</code> 指令切换身份，是基础安全动作。Node 官方镜像自带 <code>node</code> 用户，Nginx 镜像自带 <code>nginx</code> 用户，Debian/Ubuntu 可以显式创建用户。Java、Python、Go 静态二进制都可以用非 root 用户运行。<a href="https://docs.docker.com/develop/security-best-practices/#run-containers-as-a-non-privileged-user">Docker security: run as non-root</a></p>
<p>非 root 用户要配合文件权限。<code>COPY --chown</code> 可以在复制时设置属主，避免运行阶段再 <code>chown -R</code> 产生大层。应用需要写临时目录时，提前创建并授权。只读根文件系统是更强的约束，Kubernetes 里可以配 <code>readOnlyRootFilesystem</code>，应用需要写 <code>/tmp</code> 时用 <code>emptyDir</code> 挂载。Dockerfile 层面能做的是不把文件权限放得太开，不默认 <code>chmod 777</code>，不把应用目录交给 root 所有却让普通用户运行。<a href="https://docs.docker.com/reference/dockerfile/#copy---chown">COPY --chown</a></p>
<pre><code class="language-Dockerfile">FROM python:3.12-slim

WORKDIR /app
RUN useradd --create-home --uid 10001 appuser

COPY --chown=appuser:appuser requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=appuser:appuser . .
USER appuser

CMD [&quot;python&quot;, &quot;-m&quot;, &quot;app&quot;]
</code></pre>
<p><code>USER</code> 指令的位置也重要。放在最后只影响启动进程，之前的 <code>RUN</code> 仍然以 root 执行。构建阶段用 root 安装系统包没问题，运行阶段在复制产物后切换用户。不要为了“看起来安全”在构建中途切到普通用户，导致包管理器无法安装。安全要看最终运行身份和最终镜像内容，不是看某一行有没有 <code>USER</code>。<a href="https://docs.docker.com/reference/dockerfile/#user">Dockerfile reference: USER</a></p>
<h2>元数据、入口点与信号</h2>
<p>镜像标签不是装饰。<code>LABEL org.opencontainers.image.source</code>、<code>revision</code>、<code>version</code>、<code>created</code>、<code>licenses</code> 这些 OCI 注解能帮助镜像仓库、扫描工具、部署平台追溯来源。构建时把 Git 提交号、构建时间、仓库地址写进去，排障时省很多沟通。标签不要塞密钥，不要塞过长的构建日志。元数据应该稳定、可读、可机器解析。<a href="https://github.com/opencontainers/image-spec/blob/main/annotations.md">OCI image annotations</a></p>
<p><code>ENTRYPOINT</code> 和 <code>CMD</code> 的配合要明确。<code>ENTRYPOINT</code> 定义可执行文件，<code>CMD</code> 提供默认参数。<code>docker run image</code> 不传参数时使用 <code>CMD</code>，传参数时覆盖 <code>CMD</code>。如果 <code>ENTRYPOINT</code> 写成 shell 形式，PID 1 可能是 shell，信号转发会出问题。exec 形式让应用直接成为 PID 1，SIGTERM 能到达进程。很多优雅停机问题不是应用代码的锅，是容器入口写成了 shell 形式。<a href="https://docs.docker.com/reference/dockerfile/#entrypoint">ENTRYPOINT and CMD</a></p>
<pre><code class="language-Dockerfile"># 推荐：exec 形式，信号直达应用
ENTRYPOINT [&quot;/usr/local/bin/app&quot;]
CMD [&quot;--config&quot;, &quot;/etc/app/config.yaml&quot;]

# 不推荐：shell 形式，PID 1 可能是 /bin/sh
ENTRYPOINT /usr/local/bin/app --config /etc/app/config.yaml
</code></pre>
<p>健康检查要分清场景。Docker <code>HEALTHCHECK</code> 适合单机 Docker 环境，Kubernetes 更常用 <code>readinessProbe</code> 和 <code>livenessProbe</code>。镜像里写 <code>HEALTHCHECK</code> 不是错，但不要把重逻辑塞进去。检查命令要轻量，超时和重试要合理。一个包含数据库迁移、外部 API 调用、复杂鉴权的健康检查，会把容器状态搅乱。健康检查回答的是“这个进程现在能不能接流量”，不是“整个系统是否完美”。<a href="https://docs.docker.com/reference/dockerfile/#healthcheck">Dockerfile reference: HEALTHCHECK</a></p>
<h2>多阶段构建：把构建环境和运行环境分开</h2>
<p>多阶段构建的核心很简单：一个 Dockerfile 里可以有多个 <code>FROM</code>，每个 <code>FROM</code> 是一个阶段。后面的阶段可以从前面的阶段复制文件，最终镜像只保留最后一个阶段。构建工具、源码、测试报告留在前面，运行镜像只拿产物。这个机制解决了很多团队长期用两个 Dockerfile 或外部脚本拼接的问题。<a href="https://docs.docker.com/build/building/multi-stage/">Multi-stage builds</a></p>
<p>多阶段构建不是越复杂越好。两个阶段够用就不要拆五个。阶段命名要能看懂：<code>build</code>、<code>deps</code>、<code>test</code>、<code>runtime</code>、<code>debug</code>。阶段之间用 <code>COPY --from=build</code> 复制产物，不要复制整个工作目录。复制目录会把源码、缓存、测试文件一起带进运行镜像。复制具体文件或明确产物目录，镜像内容更可控。<a href="https://docs.docker.com/build/building/multi-stage/#copy-from-a-stage">Copy from a stage</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM golang:1.22-alpine AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build \
      -trimpath \
      -ldflags=&quot;-s -w&quot; \
      -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT [&quot;/app&quot;]
</code></pre>
<p>Go 项目是多阶段构建的典型受益者。构建阶段需要 Go 工具链、模块缓存、编译器，运行阶段只需要静态二进制和 CA 证书。<code>CGO_ENABLED=0</code> 让二进制更容易在 <code>scratch</code> 或 distroless 里运行。<code>-trimpath</code> 去掉构建路径信息，<code>-ldflags=&quot;-s -w&quot;</code> 去掉符号表和调试信息，体积更小。缓存挂载让模块下载和编译缓存跨构建复用，CI 里效果明显。<a href="https://pkg.go.dev/cmd/go#hdr-Compile_packages_and_dependencies">Go build flags</a></p>
<h2>Node 项目的多阶段构建</h2>
<p>Node 项目的坑集中在依赖和构建产物。<code>npm ci</code> 需要锁文件，比 <code>npm install</code> 更适合 CI。<code>node_modules</code> 不应该从宿主机复制，应该在镜像内安装。构建阶段安装全部依赖，运行阶段只安装生产依赖。前端项目还要区分构建产物和静态服务器。后端 Node 项目要确保 <code>NODE_ENV=production</code> 在运行阶段生效。<a href="https://docs.npmjs.com/cli/v10/commands/npm-ci">npm ci</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM node:20-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

FROM deps AS build
COPY . .
RUN npm run build

FROM node:20-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev \
    &amp;&amp; npm cache clean --force

COPY --from=build /app/dist ./dist
USER node
CMD [&quot;node&quot;, &quot;dist/server.js&quot;]
</code></pre>
<p><code>npm ci --omit=dev</code> 会跳过开发依赖，但有些包在构建后仍需要。比如某些 ORM 的 CLI、原生模块、运行时配置加载器。运行阶段依赖要看实际启动路径，不要机械地删开发依赖。原生模块还要注意构建镜像和运行镜像的 libc 是否一致。Alpine 构建、Debian 运行，或者反过来，原生模块可能不兼容。基础镜像一致性比体积优化更优先。<a href="https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md">Node Docker best practices</a></p>
<p>前端项目常见做法是构建阶段用 Node，运行阶段用 Nginx。Nginx 配置里要处理 SPA 路由回退、静态资源缓存、gzip 或 brotli、安全响应头。<code>COPY --from=build /app/dist /usr/share/nginx/html</code> 只带构建产物，不带 Node 工具链。Nginx 用户运行，监听 80 需要权限时注意基础镜像配置。生产环境还可以用非 root 端口，配合 Kubernetes Service 转发。<a href="https://hub.docker.com/_/nginx">Nginx official image</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM node:20-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
USER nginx
EXPOSE 8080
</code></pre>
<h2>Java 与 Python 的构建分层</h2>
<p>Java 项目构建慢，依赖多，缓存收益高。Maven 和 Gradle 都应该先复制依赖描述文件，再下载依赖，最后复制源码编译。Gradle 可以用 <code>--no-daemon</code> 避免 CI 里残留守护进程。运行阶段用 JRE，不用 JDK。Spring Boot 的 fat jar 可以直接运行，也可以拆层提升镜像复用。拆层太细会增加复杂度，普通服务用 JRE + jar 已经够用。<a href="https://hub.docker.com/_/eclipse-temurin">Eclipse Temurin</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM eclipse-temurin:21-jdk-jammy AS build
WORKDIR /workspace

COPY gradlew settings.gradle* build.gradle* gradle.properties ./
COPY gradle ./gradle
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon dependencies

COPY src ./src
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon bootJar

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
COPY --from=build /workspace/build/libs/*.jar app.jar
RUN useradd --uid 10001 --create-home appuser
USER appuser
ENTRYPOINT [&quot;java&quot;, &quot;-jar&quot;, &quot;app.jar&quot;]
</code></pre>
<p>Python 项目的关键是虚拟环境或前缀安装。多阶段构建里，构建阶段用 <code>--prefix=/install</code> 把依赖安装到独立目录，运行阶段复制过去。这样运行镜像不带编译工具链。<code>requirements.txt</code> 要固定版本，最好有 hash 锁定。<code>pip</code> 缓存用 BuildKit 挂载，不要写进镜像。Python 运行镜像还要注意 <code>PYTHONDONTWRITEBYTECODE=1</code> 和 <code>PYTHONUNBUFFERED=1</code>，日志和文件系统行为更符合容器环境。<a href="https://docs.docker.com/language/python/containerize/">Python Docker best practices</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM python:3.12-slim AS build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /app

COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install -r requirements.txt

FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app

COPY --from=build /install /usr/local
COPY . .

RUN useradd --uid 10001 --create-home appuser
USER appuser
CMD [&quot;python&quot;, &quot;-m&quot;, &quot;app&quot;]
</code></pre>
<h2>BuildKit 缓存挂载与构建检查</h2>
<p>BuildKit 是现代 Docker 构建的默认后端。缓存挂载、秘密挂载、多平台构建、SBOM、provenance 都依赖它。<code>RUN --mount=type=cache</code> 把包管理器缓存挂到构建步骤，不写入最终镜像。Go 模块缓存、npm 缓存、pip 缓存、apt 缓存、Gradle 缓存都能受益。缓存目录的 <code>sharing</code> 参数在多并发构建时要考虑，<code>locked</code> 可以避免同时写坏缓存。<a href="https://docs.docker.com/build/building/cache-mounts/">Build cache mounts</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM debian:12-slim

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update \
    &amp;&amp; apt-get install -y --no-install-recommends ca-certificates curl \
    &amp;&amp; rm -rf /var/lib/apt/lists/*
</code></pre>
<p>构建检查容易被忽略。<code>docker build --check</code> 可以发现 Dockerfile 里的常见问题，比如 <code>FROM</code> 使用 <code>latest</code>、<code>ADD</code> 远程 URL、缺少 <code>--no-install-recommends</code>、<code>apt-get update</code> 和安装分离。检查不是万能的，它不能判断业务依赖是否合理，但能拦住低级问题。把构建检查放进 CI，比代码评审时靠肉眼找更稳定。<a href="https://docs.docker.com/build/building/checks/">Build checks</a></p>
<pre><code class="language-bash">docker build --check -t example/app:check .
</code></pre>
<p>多平台构建也要在 Dockerfile 层面考虑。<code>FROM --platform=$BUILDPLATFORM</code> 可以让构建阶段运行在构建机架构，运行阶段使用目标架构。Go 交叉编译需要设置 <code>GOOS</code>、<code>GOARCH</code>，并配合 <code>TARGETOS</code>、<code>TARGETARCH</code> 参数。Node 原生模块、Python C 扩展、Java JNI 库跨平台时要特别小心。构建参数能解决一部分问题，依赖本身不支持目标平台时，构建会失败，这是好事，早失败比运行时崩溃强。<a href="https://docs.docker.com/build/building/multi-platform/">Multi-platform builds</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags=&quot;-s -w&quot; -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
ENTRYPOINT [&quot;/app&quot;]
</code></pre>
<h2>可复现、可扫描、可追溯</h2>
<p>可复现构建不是一句口号。固定基础镜像、固定依赖版本、固定构建参数、避免构建时访问不稳定网络、记录构建元数据，都是可复现的一部分。完全可复现很难，尤其依赖外部包管理器。工程上可以先做到“同一提交在相近时间构建结果稳定”，再逐步收紧。锁文件、digest、构建缓存、镜像标签策略一起用，效果比单点优化好。<a href="https://docs.docker.com/build/building/best-practices/#reproducible-builds">Reproducible builds</a></p>
<p>镜像扫描要进 CI，但不要只看漏洞数量。基础镜像不同，扫描结果差异很大。Alpine 的包少，报告可能短；Debian 完整镜像包多，报告可能长。报告里的漏洞是否可达、是否在运行路径、是否有修复版本，比总数更有意义。运行镜像只装必要包，扫描噪音自然下降。扫描工具输出的 SBOM 还能帮助追踪依赖来源。<a href="https://docs.docker.com/build/metadata/attestations/sbom/">SBOM attestations</a></p>
<p>构建来源证明也越来越常见。SLSA provenance 记录构建过程、输入、构建器信息，供应链安全评审时会用到。Docker Buildx 支持生成 provenance 和 SBOM attestation。不是每个团队都需要一开始就上全套，至少要知道镜像从哪里来、由什么构建、对应哪个提交。镜像标签可以伪造，构建来源和 digest 更难伪造。<a href="https://docs.docker.com/build/metadata/attestations/slsa-provenance/">SLSA provenance</a></p>
<pre><code class="language-bash">docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --sbom=true \
  --provenance=true \
  -t registry.example.com/app:${GIT_SHA} \
  --push .
</code></pre>
<h2>调试阶段与生产阶段分开</h2>
<p>多阶段构建可以留一个 <code>debug</code> 阶段。生产阶段用 distroless 或 slim，debug 阶段从生产阶段继承，再安装 <code>curl</code>、<code>bash</code>、<code>tcpdump</code>、<code>strace</code> 等工具。需要排障时构建 debug 目标，用完即弃。这样生产镜像保持干净，调试需求也有出口。把调试工具长期塞进生产镜像，短期方便，长期增加漏洞和体积。<a href="https://docs.docker.com/build/building/multi-stage/#name-your-build-stages">Named stages</a></p>
<pre><code class="language-Dockerfile">FROM runtime AS debug
USER root
RUN apt-get update \
    &amp;&amp; apt-get install -y --no-install-recommends curl bash tcpdump \
    &amp;&amp; rm -rf /var/lib/apt/lists/*
USER appuser
</code></pre>
<pre><code class="language-bash">docker build --target debug -t example/app:debug .
</code></pre>
<p><code>--target</code> 还能用于 CI 分步构建。测试阶段单独构建，测试通过后再构建运行阶段。前端可以先构建 <code>test</code> 阶段跑单元测试，再构建 <code>build</code> 阶段产出静态文件。Java 可以跑 <code>test</code> 阶段执行测试，再跑 <code>package</code> 阶段。阶段依赖关系让 CI 复用同一份 Dockerfile，减少本地和 CI 的差异。<a href="https://docs.docker.com/build/building/multi-stage/#stop-at-a-specific-build-stage">Build targets</a></p>
<h2>CI 里的构建策略</h2>
<p>CI 构建要关注三件事：缓存、并发、推送。缓存要跨流水线复用，Docker Buildx 支持 <code>--cache-from</code> 和 <code>--cache-to</code>，可以接 registry、GitHub Actions cache、S3 等后端。并发构建要避免缓存互相污染，尤其是 apt 缓存和包管理器缓存。推送要使用不可变标签，比如 Git SHA，再打环境标签。只推 <code>latest</code> 的镜像很难回溯。<a href="https://docs.docker.com/build/cache/backends/">Build cache backends</a></p>
<pre><code class="language-bash">docker buildx build \
  --cache-from type=registry,ref=registry.example.com/app:buildcache \
  --cache-to type=registry,ref=registry.example.com/app:buildcache,mode=max \
  --push \
  -t registry.example.com/app:${GIT_SHA} \
  .
</code></pre>
<p>CI 里还要控制构建上下文。很多流水线在仓库根目录构建，但 Dockerfile 在子目录。可以用 <code>--file</code> 指定 Dockerfile，用构建上下文控制可见文件。不要把整个 monorepo 上下文发送给构建器，除非确实需要。大仓库构建慢，常见原因不是代码多，是上下文太大。<code>.dockerignore</code> 加上合理的上下文目录，效果立竿见影。<a href="https://docs.docker.com/build/building/context/">Build context in CI</a></p>
<h2>常见反模式</h2>
<p><code>COPY . .</code> 后面才安装依赖，缓存经常失效。这个写法在本地快，在 CI 里慢。正确顺序是先复制依赖描述文件，安装依赖，再复制源码。源码一变，依赖层仍然命中缓存。这个问题在 Node 和 Python 项目里最常见，修复成本很低。<a href="https://docs.docker.com/build/cache/optimize/">Cache optimization</a></p>
<p>把密钥写进 <code>ARG</code> 或 <code>ENV</code>，再在后面的层删除，仍然不安全。镜像历史、缓存、CI 日志都可能留下痕迹。构建秘密用 secret 挂载，运行秘密用 Kubernetes Secret、Vault、云密钥管理服务。Dockerfile 不负责保存长期秘密，它只负责构建。<a href="https://docs.docker.com/build/building/secrets/">Build secrets</a></p>
<p>运行镜像里保留完整构建工具链，镜像体积大，漏洞多。用多阶段构建，把编译器和包管理器留在构建阶段。运行阶段只复制产物和必要运行时。需要调试时用 debug 阶段。这个模式在 Go、Java、Node、Python 里都适用，不是语言特性，是构建分层。<a href="https://docs.docker.com/build/building/multi-stage/">Multi-stage builds</a></p>
<p>只用 <code>latest</code> 标签，构建结果不可复现。基础镜像和业务镜像都至少固定主版本，生产环境用 digest 或不可变标签。基础镜像更新要有节奏，不要靠 <code>latest</code> 自动漂移。镜像仓库里的标签策略要和发布流程绑定，避免同名标签反复覆盖。<a href="https://docs.docker.com/build/building/best-practices/#use-small-base-images">Image tags</a></p>
<h2>一份可落地的检查清单</h2>
<p>构建前看上下文。<code>.dockerignore</code> 是否排除 <code>.git</code>、依赖目录、构建产物、日志、密钥文件。上下文是否只包含构建需要的内容。大文件是否误入上下文。上下文变化是否频繁打断缓存。<a href="https://docs.docker.com/build/building/context/#dockerignore-files">.dockerignore</a></p>
<p>看基础镜像。是否固定版本。是否选择合适发行版。运行阶段是否比构建阶段更小。是否定期更新基础镜像。是否评估过 distroless、slim、Alpine 的兼容性。<a href="https://docs.docker.com/build/building/best-practices/#use-small-base-images">Base images</a></p>
<p>看缓存顺序。依赖描述文件是否先复制。依赖安装是否单独成层。源码是否后复制。<code>RUN</code> 是否合并了必要的更新和清理。包管理器缓存是否用 BuildKit 挂载。构建参数是否放在合适位置。<a href="https://docs.docker.com/build/cache/">Build cache</a></p>
<p>看运行身份。是否使用非 root 用户。文件属主是否正确。是否避免 <code>chmod 777</code>。是否只复制必要产物。<code>ENTRYPOINT</code> 是否使用 exec 形式。信号是否能到达应用进程。<a href="https://docs.docker.com/develop/security-best-practices/#run-containers-as-a-non-privileged-user">Run as non-root</a></p>
<p>看安全与追溯。是否使用 secret 挂载。是否生成 SBOM。是否记录提交号和来源。是否扫描镜像。是否使用不可变标签。是否保留构建缓存策略。是否区分生产阶段和调试阶段。<a href="https://docs.docker.com/develop/security-best-practices/">Docker security</a></p>
<pre><code class="language-Dockerfile"># syntax=docker/dockerfile:1.7

FROM node:20-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM deps AS build
COPY . .
RUN npm run build

FROM node:20-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev \
    &amp;&amp; npm cache clean --force
COPY --from=build /app/dist ./dist
USER node
CMD [&quot;node&quot;, &quot;dist/server.js&quot;]
</code></pre>
<p>这份示例不复杂，覆盖了依赖缓存、构建阶段、运行阶段、非 root、生产依赖。真实项目还要加健康检查、标签、时区、CA 证书、日志配置。Dockerfile 不需要一次写到完美。先消除上下文浪费、缓存失效、root 运行、构建工具进入运行镜像这几个大问题，收益已经很明显。多阶段构建也不是终点，它让构建环境和运行环境各归其位。镜像变小，扫描变轻，启动变快，排障边界更清楚。构建这件事，稳定比花哨重要。</p>