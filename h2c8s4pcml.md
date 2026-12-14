<h1>新人上手体验优化：把开发环境做成一次点击的事</h1>
<p>新人入职第一天，电脑上装什么、先跑哪条命令、报错找谁，这三件事决定了他对团队的初印象。很多团队把这件事交给一份 README 和一位倒霉的老同事。README 半年没更新，老同事在开会，新人对着 Node 18 和 Node 20 的报错猜了一下午。开发环境一键搭建要解决的就是这段体验，不是炫技，是让新人尽快跑到“第一行代码生效”的那一刻。</p>
<p>我见过不少“一键脚本”，点下去确实能跑，跑完却没人知道发生了什么。版本写死在脚本里，数据库初始化靠手动，端口冲突靠重启，Windows 同事永远卡在路径和换行符上。这类脚本只能算半成品。真正的一键搭建是一套产品：入口清楚，过程可重复，失败能诊断，版本能回滚，文档跟得上。</p>
<p>这篇文章从新人视角拆开发环境一键搭建。会讲选型、目录结构、容器、声明式版本管理、云开发环境、跨平台细节、CI 验证、安全边界和文档写法。代码示例会给出可直接改的骨架。文章偏工程实践，不追求“最先进”，追求新人第一次打开仓库时少踩坑。</p>
<h2>新人到底卡在哪</h2>
<p>新人环境问题的根子通常不是“不会装”，而是信息不对称。README 说装 Node，没说是 LTS 还是当前版；说装 PostgreSQL，没说端口、用户名、初始化 SQL；说跑 <code>npm install</code>，没说公司内网要走代理。每一条缺失都会变成一次提问。提问本身不丢人，反复问同一类问题才是团队成本。</p>
<p>依赖版本是第一大坑。前端项目锁了 <code>package-lock.json</code>，全局 Node 版本不对，安装依赖时 native 模块编译失败。Python 项目更明显，系统 Python、pyenv、conda、venv 混在一起，新人不知道当前 <code>python</code> 指向哪里。Go 和 Rust 相对好一些，工具链版本和 <code>go.mod</code>、<code>Cargo.lock</code> 也会带来差异。版本问题最烦的地方在于报错不直说，新人看到一屏红色日志，第一反应是“我是不是不适合写代码”。</p>
<p>系统差异是第二大坑。Windows 的路径分隔符、换行符、文件监听、Docker 卷挂载，和 macOS、Linux 不完全一样。Apple Silicon 上拉 amd64 镜像可能慢，甚至跑不起来。Linux 上 Docker 权限、用户 UID、文件属主又容易出问题。团队里只要有三种系统，环境文档就会开始分叉。分叉一多，维护的人失去耐心，文档迅速过期。</p>
<p>第三大坑是本地依赖服务。一个稍微像样的项目，本地要起数据库、缓存、消息队列、对象存储、邮件测试服务。每个服务都有自己的安装方式、端口、账号密码、初始化步骤。新人装完 PostgreSQL，发现项目还要 PostGIS；装完 Redis，发现还要 Redis Stack；对象存储用 MinIO，控制台地址又和 API 地址混在一起。手动装这些服务，时间花得冤枉，出了问题也不好复现。</p>
<p><br>https://hw.ijxzvm.cn/
<br>https://hw.axznbh.cn/
<br>https://hw.xzruck.cn/
<br>https://hw.oxzdpn.cn/
<br>https://hw.iisxzf.cn/
<br>https://lm.ijxzvm.cn/
<br>https://lm.axznbh.cn/
<br>https://lm.xzruck.cn/
<br>https://lm.oxzdpn.cn/
<br>https://lm.iisxzf.cn/
<br>https://oc.ijxzvm.cn/
<br>https://oc.axznbh.cn/
<br>https://oc.xzruck.cn/
<br>https://oc.oxzdpn.cn/
<br>https://oc.iisxzf.cn/
<br>https://ss.ijxzvm.cn/
<br>https://ss.axznbh.cn/
<br>https://ss.xzruck.cn/
<br>https://ss.oxzdpn.cn/
<br>https://ss.iisxzf.cn/
<br>https://oi.ijxzvm.cn/
<br>https://oi.axznbh.cn/
<br>https://oi.xzruck.cn/
<br>https://oi.oxzdpn.cn/
<br>https://oi.iisxzf.cn/
<br>https://sy.ijxzvm.cn/
<br>https://sy.axznbh.cn/
<br>https://sy.xzruck.cn/
<br>https://sy.oxzdpn.cn/
<br>https://sy.iisxzf.cn/
<br>https://wo.ijxzvm.cn/
<br>https://wo.axznbh.cn/
<br>https://wo.xzruck.cn/
<br>https://wo.oxzdpn.cn/
<br>https://wo.iisxzf.cn/
<br>https://ae.ijxzvm.cn/
<br>https://ae.axznbh.cn/
<br>https://ae.xzruck.cn/
<br>https://ae.oxzdpn.cn/
<br>https://ae.iisxzf.cn/
<br>https://eu.ijxzvm.cn/
<br>https://eu.axznbh.cn/
<br>https://eu.xzruck.cn/
<br>https://eu.oxzdpn.cn/
<br>https://eu.iisxzf.cn/
<br>https://ik.ijxzvm.cn/
<br>https://ik.axznbh.cn/
<br>https://ik.xzruck.cn/
<br>https://ik.oxzdpn.cn/
<br>https://ik.iisxzf.cn/
<br>https://ma.ijxzvm.cn/
<br>https://ma.axznbh.cn/
<br>https://ma.xzruck.cn/
<br>https://ma.oxzdpn.cn/
<br>https://ma.iisxzf.cn/
<br>https://qq.ijxzvm.cn/
<br>https://qq.axznbh.cn/
<br>https://qq.xzruck.cn/
<br>https://qq.oxzdpn.cn/
<br>https://qq.iisxzf.cn/
<br>https://ug.ijxzvm.cn/
<br>https://ug.axznbh.cn/
<br>https://ug.xzruck.cn/
<br>https://ug.oxzdpn.cn/
<br>https://ug.iisxzf.cn/
<br>https://yw.ijxzvm.cn/
<br>https://yw.axznbh.cn/
<br>https://yw.xzruck.cn/
<br>https://yw.oxzdpn.cn/
<br>https://yw.iisxzf.cn/
<br>https://cm.ijxzvm.cn/
<br>https://cm.axznbh.cn/
<br>https://cm.xzruck.cn/
<br>https://cm.oxzdpn.cn/
<br>https://cm.iisxzf.cn/
<br>https://gc.ijxzvm.cn/
<br>https://gc.axznbh.cn/
<br>https://gc.xzruck.cn/
<br>https://gc.oxzdpn.cn/
<br>https://gc.iisxzf.cn/
<br>https://ks.ijxzvm.cn/
<br>https://ks.axznbh.cn/
<br>https://ks.xzruck.cn/
<br>https://ks.oxzdpn.cn/
<br>https://ks.iisxzf.cn/
<br>https://cn.ijxzvm.cn/
<br>https://cn.axznbh.cn/
<br>https://cn.xzruck.cn/
<br>https://cn.oxzdpn.cn/
<br>https://cn.iisxzf.cn/
<br>https://gd.ijxzvm.cn/
<br>https://gd.axznbh.cn/
<br>https://gd.xzruck.cn/
<br>https://gd.oxzdpn.cn/
<br>https://gd.iisxzf.cn/
<br>https://kt.ijxzvm.cn/
<br>https://kt.axznbh.cn/
<br>https://kt.xzruck.cn/
<br>https://kt.oxzdpn.cn/
<br>https://kt.iisxzf.cn/
<br>https://oj.ijxzvm.cn/
<br>https://oj.axznbh.cn/
<br>https://oj.xzruck.cn/
<br>https://oj.oxzdpn.cn/
<br>https://oj.iisxzf.cn/
<br>https://sz.ijxzvm.cn/
<br>https://sz.axznbh.cn/
<br>https://sz.xzruck.cn/
<br>https://sz.oxzdpn.cn/
<br>https://sz.iisxzf.cn/
<br>https://wx.ijxzvm.cn/
<br>https://wx.axznbh.cn/
<br>https://wx.xzruck.cn/
<br>https://wx.oxzdpn.cn/
<br>https://wx.iisxzf.cn/
<br>https://an.ijxzvm.cn/
<br>https://an.axznbh.cn/
<br>https://an.xzruck.cn/
<br>https://an.oxzdpn.cn/
<br>https://an.iisxzf.cn/
<br>https://ed.ijxzvm.cn/
<br>https://ed.axznbh.cn/
<br>https://ed.xzruck.cn/
<br>https://ed.oxzdpn.cn/
<br>https://ed.iisxzf.cn/
<br>https://it.ijxzvm.cn/
<br>https://it.axznbh.cn/
<br>https://it.xzruck.cn/
<br>https://it.oxzdpn.cn/
<br>https://it.iisxzf.cn/
<br>https://mj.ijxzvm.cn/
<br>https://mj.axznbh.cn/
<br>https://mj.xzruck.cn/
<br>https://mj.oxzdpn.cn/
<br>https://mj.iisxzf.cn/
<br>https://qz.ijxzvm.cn/
<br>https://qz.axznbh.cn/
<br>https://qz.xzruck.cn/
<br>https://qz.oxzdpn.cn/
<br>https://qz.iisxzf.cn/
<br>https://up.ijxzvm.cn/
<br>https://up.axznbh.cn/
<br>https://up.xzruck.cn/
<br>https://up.oxzdpn.cn/
<br>https://up.iisxzf.cn/
<br>https://yf.ijxzvm.cn/
<br>https://yf.axznbh.cn/
<br>https://yf.xzruck.cn/
<br>https://yf.oxzdpn.cn/
<br>https://yf.iisxzf.cn/
<br>https://cv.ijxzvm.cn/
<br>https://cv.axznbh.cn/
<br>https://cv.xzruck.cn/
<br>https://cv.oxzdpn.cn/
<br>https://cv.iisxzf.cn/
<br>https://gl.ijxzvm.cn/
<br>https://gl.axznbh.cn/
<br>https://gl.xzruck.cn/
<br>https://gl.oxzdpn.cn/
<br>https://gl.iisxzf.cn/
<br>https://kb.ijxzvm.cn/
<br>https://kb.axznbh.cn/
<br>https://kb.xzruck.cn/
<br>https://kb.oxzdpn.cn/
<br>https://kb.iisxzf.cn/
<br>https://or.ijxzvm.cn/
<br>https://or.axznbh.cn/
<br>https://or.xzruck.cn/
<br>https://or.oxzdpn.cn/
<br>https://or.iisxzf.cn/
<br>https://kh.ijxzvm.cn/
<br>https://kh.axznbh.cn/
<br>https://kh.xzruck.cn/
<br>https://kh.oxzdpn.cn/
<br>https://kh.iisxzf.cn/
<br>https://ox.ijxzvm.cn/
<br>https://ox.axznbh.cn/
<br>https://ox.xzruck.cn/
<br>https://ox.oxzdpn.cn/
<br>https://ox.iisxzf.cn/
<br>https://sn.ijxzvm.cn/
<br>https://sn.axznbh.cn/
<br>https://sn.xzruck.cn/
<br>https://sn.oxzdpn.cn/
<br>https://sn.iisxzf.cn/
<br>https://wd.ijxzvm.cn/
<br>https://wd.axznbh.cn/
<br>https://wd.xzruck.cn/
<br>https://wd.oxzdpn.cn/
<br>https://wd.iisxzf.cn/
<br>https://at.ijxzvm.cn/
<br>https://at.axznbh.cn/
<br>https://at.xzruck.cn/
<br>https://at.oxzdpn.cn/
<br>https://at.iisxzf.cn/
<br>https://ej.ijxzvm.cn/
<br>https://ej.axznbh.cn/
<br>https://ej.xzruck.cn/
<br>https://ej.oxzdpn.cn/
<br>https://ej.iisxzf.cn/第四大坑是“空数据库”。项目能启动，登录页也能打开，但没有种子数据。新人不知道管理员账号，不知道示例租户 ID，不知道测试支付怎么触发。最后还是要找老人要一份 SQL。种子数据不是可有可无的装饰，它是一键搭建的一部分。</p>
<p>Docker 官方文档把容器描述为把应用和依赖打包在一起的标准化单元，这个定义正好对应一键环境要解决的一致性问题：同一份描述，在不同机器上得到相近结果。<a href="https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/">Docker 官方文档：什么是容器</a></p>
<p>目标可以量化。团队可以跟踪“首次成功时间”：从拿到仓库地址，到本地服务启动、测试通过、页面上出现 Hello World 的耗时。还可以跟踪首次搭建失败率、求助次数、CI 中环境搭建耗时。没有指标，一键搭建容易变成一次性工程，上线后没人维护。指标不用复杂，README 里放一个匿名反馈链接，问一句“你今天卡在哪一步”，就能收到很多真实信息。</p>
<h2>一键搭建不是“一个脚本”</h2>
<p>“一键”是入口，不是全部。入口背后至少要有四层：环境描述、执行器、初始化数据、验证。环境描述回答“需要什么版本、什么服务、什么配置”。执行器回答“在哪跑、怎么跑、失败怎么办”。初始化数据回答“新人打开后看到什么”。验证回答“怎么确认真的成功了”。四层缺一层，体验就会漏。</p>
<p>环境描述要版本化。脚本里写 <code>brew install node</code> 不算描述，那叫碰运气。<code>node = 20.11.1</code>、<code>postgres:16.2</code>、<code>redis:7.2</code> 这种写法才可重复。锁文件、镜像 digest、工具链版本文件都算环境描述。描述越明确，新人越不需要猜。</p>
<p>执行器要幂等。重复执行不能把环境弄坏。第一次跑安装依赖，第二次跑应该检测到已安装并跳过。数据库初始化要判断表是否已存在。端口被占用要给出明确提示，不要直接退出。幂等听起来像后端术语，放到搭建脚本里同样适用。新人失败一次后会再点一次，脚本必须扛得住。</p>
<p>验证要自动化。<code>make setup</code> 成功退出不等于环境可用。服务可能起来了，数据库连接却失败；前端可能编译了，API 代理却没配。验证步骤要打真实请求：访问健康检查接口、跑一条最小测试、连一次数据库、查一次种子数据。验证通过再打印“下一步”。</p>
<p>Dev Containers 规范把开发环境描述成可复现的容器化工作区，编辑器、工具链、运行时都可以围绕一份配置展开。这个思路适合做统一入口，尤其是团队已经有 Docker 的情况。<a href="https://containers.dev/implementors/spec/">Dev Containers 规范</a></p>
<p>选型不要一次上全套。五个人小团队，先做 <code>Makefile + Docker Compose + 版本文件</code> 就能覆盖大半问题。团队跨系统严重，再上 Dev Container。新人多、机器配置差、网络不稳定，再考虑云开发环境。工具是手段，首次成功时间才是目标。选型会上最容易跑偏，大家开始争论 Nix 和 mise 谁更优雅，新人还在等数据库密码。先把最短路径跑通，再优化优雅。</p>
<h2>容器：统一环境的地基</h2>
<p>容器最适合解决“本地依赖服务”和“工具链版本”两类问题。数据库、缓存、对象存储放进 Compose，新人不用装服务端软件。工具链放进开发容器，Node、Python、Go、Rust 的版本由镜像决定。容器不是银弹，文件监听、图形界面、USB 设备、内核模块这些场景仍然麻烦。普通 Web 项目、后端服务、数据处理项目，容器收益很高。</p>
<p>Docker Compose 适合编排本地依赖。一个 <code>compose.yaml</code> 描述 PostgreSQL、Redis、MinIO、MailHog，新人一条命令起全套。端口映射要避开常用端口，数据库用 <code>5433:5432</code> 比直接占 <code>5432</code> 更安全。数据卷要命名，删除容器不丢数据。健康检查要写，启动顺序不能靠 <code>sleep 10</code>。Docker Compose 文档对健康检查和依赖启动顺序有明确说明，<code>depends_on</code> 配合 <code>condition: service_healthy</code> 比盲等可靠。<a href="https://docs.docker.com/compose/compose-file/05-services/#healthcheck">Docker Compose 服务健康检查</a></p>
<p>代码示例先给一个本地依赖编排：</p>
<pre><code class="language-yaml"># compose.yaml
services:
  postgres:
    image: postgres:16.2
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app_dev
    ports:
      - &quot;5433:5432&quot;
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./scripts/initdb:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: [&quot;CMD-SHELL&quot;, &quot;pg_isready -U app -d app_dev&quot;]
      interval: 3s
      timeout: 3s
      retries: 20

  redis:
    image: redis:7.2-alpine
    ports:
      - &quot;6380:6379&quot;
    command: [&quot;redis-server&quot;, &quot;--appendonly&quot;, &quot;yes&quot;]
    volumes:
      - redis_data:/data
    healthcheck:
      test: [&quot;CMD&quot;, &quot;redis-cli&quot;, &quot;ping&quot;]
      interval: 3s
      timeout: 3s
      retries: 20

  minio:
    image: minio/minio:RELEASE.2024-05-10T01-41-38Z
    command: server /data --console-address &quot;:9001&quot;
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio123
    ports:
      - &quot;9000:9000&quot;
      - &quot;9001:9001&quot;
    volumes:
      - minio_data:/data

  mailhog:
    image: mailhog/mailhog:v1.0.1
    ports:
      - &quot;8025:8025&quot;
      - &quot;1025:1025&quot;

volumes:
  pg_data:
  redis_data:
  minio_data:
</code></pre>
<p>这段配置的重点不是服务多，而是每个服务都有固定镜像版本、固定端口、持久化卷和健康检查。新人不用装 PostgreSQL，也不用记本地密码。数据库初始化脚本挂到 <code>/docker-entrypoint-initdb.d</code>，第一次启动自动执行。这里要注意，初始化脚本只在数据卷为空时执行。新人第二次跑发现种子数据没更新，不要以为脚本坏了，先看数据卷是不是已存在。</p>
<p>容器镜像要固定版本，最好固定 digest。<code>postgres:16</code> 会随上游更新漂移，今天能跑明天不一定。开发环境不追求自动升级，追求可重复。升级镜像走单独提交，CI 跑一遍，文档写清楚迁移步骤。镜像 digest 看起来长，实际很省心。团队可以把 digest 写在 <code>.env</code> 或 Compose 覆盖文件里，升级时统一替换。</p>
<p>Docker 官方安全文档提醒，容器不是天然安全边界，镜像来源、权限、挂载、网络都要管。开发环境也别用 <code>--privileged</code> 图省事，不要把宿主机根目录挂进容器。<a href="https://docs.docker.com/engine/security/">Docker 引擎安全</a></p>
<h2>Dev Container：把编辑器也放进同一份描述</h2>
<p>Dev Container 的价值在于“打开仓库即工作区”。VS Code、JetBrains、Codespaces 都能识别 <code>.devcontainer/devcontainer.json</code>。新人装好 Docker 和编辑器插件，点“Reopen in Container”，工具链、扩展、端口转发、初始化命令一次到位。对新人来说，少装一堆全局软件，少配一堆编辑器插件。</p>
<p>一个可用的 <code>devcontainer.json</code> 不需要很长。镜像可以用官方基础镜像，也可以用项目自己的 Dockerfile。<code>postCreateCommand</code> 跑依赖安装和种子数据。<code>forwardPorts</code> 把前端、API、数据库控制台转出来。<code>remoteUser</code> 不要用 root，缓存目录挂载到命名卷，避免每次重建容器重新下载依赖。</p>
<pre><code class="language-json">// .devcontainer/devcontainer.json
{
  &quot;name&quot;: &quot;app-dev&quot;,
  &quot;build&quot;: {
    &quot;dockerfile&quot;: &quot;Dockerfile&quot;,
    &quot;context&quot;: &quot;..&quot;
  },
  &quot;remoteUser&quot;: &quot;vscode&quot;,
  &quot;features&quot;: {
    &quot;ghcr.io/devcontainers/features/github-cli:1&quot;: {},
    &quot;ghcr.io/devcontainers/features/docker-in-docker:2&quot;: {}
  },
  &quot;forwardPorts&quot;: [3000, 8080, 5433, 9001, 8025],
  &quot;portsAttributes&quot;: {
    &quot;3000&quot;: { &quot;label&quot;: &quot;web&quot;, &quot;onAutoForward&quot;: &quot;notify&quot; },
    &quot;8080&quot;: { &quot;label&quot;: &quot;api&quot;, &quot;onAutoForward&quot;: &quot;notify&quot; },
    &quot;9001&quot;: { &quot;label&quot;: &quot;minio-console&quot;, &quot;onAutoForward&quot;: &quot;silent&quot; }
  },
  &quot;postCreateCommand&quot;: &quot;make setup&quot;,
  &quot;postStartCommand&quot;: &quot;make up&quot;,
  &quot;customizations&quot;: {
    &quot;vscode&quot;: {
      &quot;extensions&quot;: [
        &quot;dbaeumer.vscode-eslint&quot;,
        &quot;esbenp.prettier-vscode&quot;,
        &quot;ms-azuretools.vscode-docker&quot;
      ],
      &quot;settings&quot;: {
        &quot;terminal.integrated.defaultProfile.linux&quot;: &quot;bash&quot;
      }
    }
  }
}
</code></pre>
<p>配套 Dockerfile 要利用缓存。先复制依赖清单，安装依赖，再复制源码。这样源码改动不会让依赖层失效。Node 项目用 <code>npm ci</code>，Python 项目用锁文件安装，Go 项目先下载模块。开发镜像不用追求最小，追求启动快、工具全。生产镜像另做多阶段构建。</p>
<pre><code class="language-dockerfile"># .devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

ARG NODE_VERSION=20.11.1
ARG PNPM_VERSION=9.1.0

RUN apt-get update \
  &amp;&amp; apt-get install -y --no-install-recommends \
    build-essential curl git jq make postgresql-client redis-tools \
  &amp;&amp; rm -rf /var/lib/apt/lists/*

USER vscode
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - \
  &amp;&amp; sudo apt-get install -y nodejs \
  &amp;&amp; sudo corepack enable \
  &amp;&amp; corepack prepare pnpm@${PNPM_VERSION} --activate

WORKDIR /workspaces/app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .
</code></pre>
<p>Microsoft 的 Dev Containers 文档把容器作为完整开发环境，编辑器在容器内运行扩展和终端。这个模式对新人很友好，环境问题从“每个人电脑不同”收敛到“镜像和配置不同”。代价是首次构建慢、Docker 资源占用高、图形界面和本地设备访问受限。团队要接受这些代价，或者提供云开发环境作为替代。<a href="https://code.visualstudio.com/docs/devcontainers/containers">VS Code Dev Containers 文档</a></p>
<p>Dev Container 常见坑有几个。<code>postCreateCommand</code> 失败不会阻止容器启动，新人可能以为成功了，实际依赖没装。命令里加 <code>set -e</code>，失败就退出。端口转发只影响编辑器，终端里服务仍要监听 <code>0.0.0.0</code>。文件监听在挂载卷上可能失效，需要配置轮询。Docker-in-Docker 在部分环境需要额外权限，能不用就不用。缓存卷要挂到用户目录，比如 <code>~/.pnpm-store</code>、<code>~/.cache/go-build</code>，不要挂到项目目录里。</p>
<h2>版本管理：把“装哪个版本”写进仓库</h2>
<p>一键搭建最怕“脚本能跑，版本靠猜”。版本管理工具要解决三件事：项目声明版本、机器自动切换、CI 复用同一份声明。mise、asdf、Nix 都能做。选择看团队习惯。mise 上手快，支持多语言，配置文件简单。asdf 插件生态成熟，老项目多。Nix 可复现性强，学习曲线也陡。小团队从 mise 或 asdf 开始更现实。</p>
<p>mise 官方文档把它定位为开发工具版本管理器和任务运行器，<code>.mise.toml</code> 可以声明 Node、Python、Go 等版本，还能定义任务。对新人来说，装一次 mise，进目录自动切版本，少记一堆 <code>nvm use</code>、<code>pyenv local</code>。<a href="https://mise.jdx.dev/">mise 官方文档</a></p>
<pre><code class="language-toml"># mise.toml
[tools]
node = &quot;20.11.1&quot;
pnpm = &quot;9.1.0&quot;
python = &quot;3.11.9&quot;
go = &quot;1.22.3&quot;

[env]
DATABASE_URL = &quot;postgres://app:app@localhost:5433/app_dev&quot;
REDIS_URL = &quot;redis://localhost:6380&quot;
S3_ENDPOINT = &quot;http://localhost:9000&quot;

[tasks.setup]
run = &quot;bash scripts/bootstrap.sh&quot;

[tasks.up]
run = &quot;docker compose up -d --wait&quot;

[tasks.test]
run = &quot;pnpm test&quot;
</code></pre>
<p>版本文件要进仓库，锁文件也要进仓库。<code>package-lock.json</code>、<code>pnpm-lock.yaml</code>、<code>poetry.lock</code>、<code>uv.lock</code>、<code>go.sum</code>、<code>Cargo.lock</code> 都是环境描述的一部分。新人执行安装命令时用冻结模式，不要让他现场解析最新版本。<code>npm ci</code> 比 <code>npm install</code> 更适合一键搭建，<code>pnpm install --frozen-lockfile</code> 同理。Python 用 <code>uv sync --frozen</code> 或 <code>pip install -r requirements.txt</code> 加哈希校验。Go 用 <code>go mod download</code>。Rust 用 <code>cargo fetch --locked</code>。</p>
<p>镜像版本也要锁。Dockerfile 里 <code>FROM node:20</code> 会漂移，<code>FROM node:20.11.1-bookworm-slim</code> 更稳。追求更强可复现性就写 digest。Compose 里的镜像同样处理。升级依赖走依赖机器人或人工提交，CI 跑完整验证。不要让“一键搭建”每次执行都从互联网拉最新版，那不是一键，是抽奖。</p>
<p>版本管理工具本身也要有退路。公司网络装不了 mise，能不能手动按 <code>.tool-versions</code> 装？CI 里能不能用同一份版本文件？新人机器是 Windows，mise 在 WSL 里跑还是 PowerShell 里跑？这些问题要在文档里写清楚。工具越自动，失败时的解释成本越高。脚本要打印当前工具版本，出错时让新人能复制一段诊断信息。</p>
<h2>一键命令的骨架</h2>
<p>入口命令要少。新人记不住十个 make 目标。<code>make setup</code> 负责首次搭建，<code>make up</code> 启动依赖，<code>make dev</code> 启动应用，<code>make test</code> 跑测试，<code>make doctor</code> 诊断环境，<code>make reset</code> 重置本地数据。命令少，语义清楚，README 一张表就能讲完。</p>
<p>Makefile 不是唯一选择，Shell 脚本、Taskfile、just 都可以。Makefile 的好处是 macOS、Linux、WSL 默认都有，坏处是 Windows 原生环境不友好。团队主推 WSL 或 Dev Container 时，Makefile 够用。跨平台要求高，可以用 Node 脚本或 Go 写的小工具，但别为了跨平台引入一堆运行时。新人环境越简单越好。</p>
<pre><code class="language-makefile"># Makefile
SHELL := /usr/bin/env bash
.SHELLFLAGS := -eu -o pipefail -c

.PHONY: setup up down dev test doctor reset

setup:
    @bash scripts/bootstrap.sh

up:
    @docker compose up -d --wait

down:
    @docker compose down

dev:
    @pnpm dev

test:
    @pnpm test

doctor:
    @bash scripts/doctor.sh

reset:
    @bash scripts/reset.sh
</code></pre>
<p><code>bootstrap.sh</code> 要承担首次搭建的编排，不要把所有安装逻辑塞进 Makefile。脚本结构清楚：检查系统、检查 Docker、检查工具版本、启动依赖、安装依赖、初始化数据、验证、打印下一步。每一步输出可读日志。失败时给下一步，不要只给堆栈。</p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR=&quot;$(cd &quot;$(dirname &quot;${BASH_SOURCE[0]}&quot;)/..&quot; &amp;&amp; pwd)&quot;
cd &quot;$ROOT_DIR&quot;

log() { printf &quot;\n[%s] %s\n&quot; &quot;$(date +%H:%M:%S)&quot; &quot;$*&quot;; }
fail() { printf &quot;\n[ERROR] %s\n&quot; &quot;$*&quot; &gt;&amp;2; exit 1; }

log &quot;检查 Docker&quot;
command -v docker &gt;/dev/null 2&gt;&amp;1 || fail &quot;未找到 docker。请先安装 Docker Desktop 或 Docker Engine，然后重开终端。&quot;
docker info &gt;/dev/null 2&gt;&amp;1 || fail &quot;Docker 守护进程未运行。请启动 Docker Desktop，或在 Linux 上检查 docker 服务。&quot;

log &quot;检查 compose 插件&quot;
docker compose version &gt;/dev/null 2&gt;&amp;1 || fail &quot;未找到 docker compose。请升级 Docker 或安装 compose 插件。&quot;

log &quot;启动本地依赖&quot;
docker compose up -d --wait

log &quot;安装项目依赖&quot;
if command -v pnpm &gt;/dev/null 2&gt;&amp;1; then
  pnpm install --frozen-lockfile
else
  fail &quot;未找到 pnpm。请先执行 corepack enable，或按 README 安装 Node 20.11.1。&quot;
fi

log &quot;初始化数据库&quot;
bash scripts/seed.sh

log &quot;运行冒烟测试&quot;
pnpm run smoke

log &quot;环境就绪。执行 make dev 启动应用。前端 http://localhost:3000，API http://localhost:8080&quot;
</code></pre>
<p>脚本里每个失败分支都要写人话。新人看到“未找到 pnpm”比看到 <code>command not found</code> 更知道下一步。错误信息包含三样东西：发生了什么、可能原因、下一步动作。不要写“请联系管理员”就结束，管理员也不知道你卡在哪。让新人运行 <code>make doctor</code>，把输出贴到群里，诊断效率高很多。</p>
<h2>初始化数据：别让新人面对空库</h2>
<p>种子数据是新人体验的分水岭。空数据库能启动，但新人不知道系统长什么样。种子数据要覆盖登录账号、示例租户、基础配置、几条业务数据、测试支付方式。数据要可重复执行，重复跑不报错，不产生重复记录。用固定 ID 或唯一键做 upsert，比每次清库更适合日常开发。</p>
<p><code>seed.sh</code> 不要直接写死一堆 SQL。可以调用项目里的 seed 命令，或者执行 <code>scripts/seeds/*.sql</code>。SQL 文件按编号排序，幂等执行。敏感信息用开发环境专用值，不要复制生产数据。生产数据脱敏不彻底会把真实手机号、地址带进开发库，这是安全事故。</p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR=&quot;$(cd &quot;$(dirname &quot;${BASH_SOURCE[0]}&quot;)/..&quot; &amp;&amp; pwd)&quot;
cd &quot;$ROOT_DIR&quot;

DATABASE_URL=&quot;${DATABASE_URL:-postgres://app:app@localhost:5433/app_dev}&quot;

echo &quot;等待 PostgreSQL 可连接...&quot;
for i in {1..30}; do
  if psql &quot;$DATABASE_URL&quot; -c &quot;select 1&quot; &gt;/dev/null 2&gt;&amp;1; then
    break
  fi
  sleep 1
done

psql &quot;$DATABASE_URL&quot; -v ON_ERROR_STOP=1 &lt;&lt;'SQL'
create table if not exists app_user (
  id bigserial primary key,
  email text unique not null,
  name text not null
);

insert into app_user (email, name)
values ('demo@example.com', 'Demo User')
on conflict (email) do update set name = excluded.name;

create table if not exists tenant (
  id bigserial primary key,
  slug text unique not null,
  name text not null
);

insert into tenant (slug, name)
values ('demo', 'Demo Tenant')
on conflict (slug) do update set name = excluded.name;
SQL

echo &quot;种子数据完成：demo@example.com / demo&quot;
</code></pre>
<p>种子数据要跟文档一致。README 写“用 <a href="mailto:demo@example.com">demo@example.com</a> 登录”，脚本里就必须有这条记录。文档写“示例租户 slug 是 demo”，种子数据就不能改。团队改种子数据时顺手改 README，CI 可以加一个检查：启动环境后跑冒烟测试，用文档里的账号登录。文档和脚本不一致，新人会先怀疑自己，再怀疑团队。</p>
<p>对象存储也要初始化。MinIO 启动后创建 bucket、上传示例文件、设置公开读或签名访问。邮件测试服务 MailHog 不需要种子，但 README 要写清楚 SMTP 地址和 Web 界面地址。缓存一般不需要种子，除非项目依赖特定 key。初始化脚本按服务拆分，失败时能看出是哪一步。</p>
<h2>云开发环境：零安装的选项</h2>
<p>云开发环境适合三类场景：新人机器配置低、跨系统问题多、需要快速试用。GitHub Codespaces 直接读取 Dev Container 配置，浏览器打开就能写代码。Gitpod 也支持 <code>.gitpod.yml</code> 和 Dev Container。云环境把“装 Docker”这一步也省了，新人只需要浏览器和网络。</p>
<p>GitHub Codespaces 文档说明它基于 Dev Container 配置创建云端开发环境，支持预构建和端口转发。对开源项目或企业团队，配置得当可以显著缩短首次成功时间。<a href="https://docs.github.com/en/codespaces">GitHub Codespaces 文档</a></p>
<pre><code class="language-json">// .devcontainer/devcontainer.json 中可加
{
  &quot;name&quot;: &quot;app-dev&quot;,
  &quot;image&quot;: &quot;mcr.microsoft.com/devcontainers/base:ubuntu-22.04&quot;,
  &quot;postCreateCommand&quot;: &quot;make setup&quot;,
  &quot;hostRequirements&quot;: {
    &quot;cpus&quot;: 4,
    &quot;memory&quot;: &quot;8gb&quot;,
    &quot;storage&quot;: &quot;32gb&quot;
  }
}
</code></pre>
<p>云环境不是免费午餐。网络延迟、代理、私有依赖、云资源成本、数据合规都要考虑。公司代码放在云端，安全团队要评估。云端环境启动慢，预构建能缓解。预构建失败时，新人看到的是“环境创建失败”，比本地报错更难排查。团队要保留本地容器路径，云环境作为补充。</p>
<p>README 里可以放一键创建链接。GitHub 支持用 URL 参数创建 Codespace，Gitpod 也有类似按钮。新人点按钮比复制一串命令更顺。链接要指向正确分支和配置，别指向已经废弃的仓库。文档里写清楚云环境的额度、空闲超时、数据持久化范围。新人以为云端数据永久保存，结果超时回收，损失半天工作。</p>
<h2>跨平台：Windows、macOS、Linux 都要照顾</h2>
<p>Windows 是跨平台问题的重灾区。原生 Windows 跑 Docker、Make、Shell 脚本都容易出问题。团队主推 WSL2 更稳。WSL2 里跑 Docker、Make、bash，和 Linux 行为接近。项目放在 WSL 文件系统里，不要放在 <code>/mnt/c</code>，文件监听和性能都好很多。Microsoft 的 WSL 文档对文件系统性能有说明，跨文件系统访问会慢。<a href="https://learn.microsoft.com/en-us/windows/wsl/filesystems">WSL 文件系统文档</a></p>
<p>macOS 要注意 Apple Silicon 和 Intel 的镜像架构差异。Compose 镜像尽量选多架构支持。只有 amd64 镜像时，Docker Desktop 可以模拟运行，速度慢，偶尔崩。数据库镜像、Playwright 镜像、部分企业内部镜像最容易踩。CI 用 amd64、本地用 arm64 时，依赖 native 模块也可能不同。团队要在文档里写明支持架构，CI 矩阵至少覆盖主力开发架构。</p>
<p>Linux 要注意 Docker 权限和 UID/GID。容器内用户 UID 和宿主机用户不一致，挂载文件会变成 root 所有。开发容器里用 <code>remoteUser</code> 和 <code>updateRemoteUserUID</code> 可以缓解。Compose 里跑服务时，数据卷权限也要检查。不要建议新人直接 <code>chmod 777</code>，那是把问题延后。</p>
<p>换行符问题老生常谈。仓库加 <code>.gitattributes</code>，脚本强制 LF。Windows 上编辑过的 <code>.sh</code> 文件带回 Mac 可能报 <code>bad interpreter: /bin/bash^M</code>。CI 加一步 <code>git diff --check</code> 或 shellcheck，能提前发现。文档里写清楚“Windows 用户请在 WSL 中执行命令”，比让新人自己猜更有效。</p>
<pre><code class="language-bash"># scripts/doctor.sh 片段：跨平台诊断
#!/usr/bin/env bash
set -euo pipefail

echo &quot;OS: $(uname -a)&quot;
echo &quot;Shell: $SHELL&quot;
echo &quot;Docker: $(docker --version 2&gt;/dev/null || echo missing)&quot;
echo &quot;Compose: $(docker compose version 2&gt;/dev/null || echo missing)&quot;
echo &quot;Node: $(node --version 2&gt;/dev/null || echo missing)&quot;
echo &quot;pnpm: $(pnpm --version 2&gt;/dev/null || echo missing)&quot;
echo &quot;磁盘:&quot;
df -h . || true
echo &quot;端口占用:&quot;
for port in 3000 8080 5433 6380 9000 9001; do
  if command -v lsof &gt;/dev/null 2&gt;&amp;1; then
    lsof -iTCP:&quot;$port&quot; -sTCP:LISTEN -n -P || true
  fi
done
</code></pre>
<h2>速度：别让一键搭建变成“一键等待”</h2>
<p>首次搭建慢会劝退新人。慢的来源通常有几类：镜像拉取、依赖下载、容器构建、数据库初始化。优化要按瓶颈来，不要一上来搞复杂缓存。先测一遍冷启动时间，记录每一步耗时。新人网络环境不同，团队要准备镜像代理或内部 registry。</p>
<p>Docker 构建缓存要用好。Dockerfile 指令顺序影响缓存命中。依赖清单先复制，安装依赖，再复制源码。<code>RUN</code> 指令合并减少层数，但别为了层数牺牲可读性。BuildKit 默认开启后，缓存挂载可以加速包管理器下载。Docker 官方构建缓存文档对缓存挂载、多阶段构建、缓存后端有详细说明。<a href="https://docs.docker.com/build/cache/">Docker 构建缓存</a></p>
<pre><code class="language-dockerfile"># 带缓存挂载的依赖安装层
FROM node:20.11.1-bookworm-slim AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,target=/root/.local/share/pnpm/store \
    corepack enable &amp;&amp; pnpm install --frozen-lockfile
</code></pre>
<p>Compose 服务启动也可以优化。数据库初始化脚本不要每次跑全量迁移。开发环境用迁移工具的一次性命令，或者用快照恢复。种子数据用 upsert，跳过已存在记录。MinIO bucket 创建前先判断是否存在。<code>docker compose up --wait</code> 比 <code>sleep</code> 可靠，健康检查间隔别设太长。新人等 30 秒能接受，等 5 分钟会开始刷手机。</p>
<p>云环境用预构建。GitHub Codespaces 支持预构建 Dev Container，依赖安装和镜像构建提前完成。预构建配置变更后要重新构建，否则新人拿到旧环境。预构建不是一劳永逸，团队要监控失败率和构建时长。缓存失效时要有降级路径：预构建失败，仍能回退到普通创建。</p>
<p>依赖下载加速要合规。公司内网配 npm、pip、Go、Cargo 镜像，文档写清楚配置方式。不要把内部镜像地址硬编码进公开仓库。用 <code>.npmrc.example</code>、<code>pip.conf.example</code> 提供模板，新人复制后填自己的 token。代理环境变量统一在 <code>doctor.sh</code> 里检查。新人卡在代理上很常见，报错却是 <code>ETIMEDOUT</code>。脚本可以打印 <code>HTTP_PROXY</code>、<code>HTTPS_PROXY</code>、<code>NO_PROXY</code> 是否设置，提醒不要漏掉内部域名。</p>
<h2>CI 验证：一键搭建必须被持续测试</h2>
<p>本地一键搭建最容易腐烂。今天能跑，下周基础镜像更新，下个月依赖升级，半年后新人再来就坏了。解决办法只有一个：CI 每次提交都跑一遍“从零搭建”。CI 环境干净，能暴露缓存掩盖的问题。CI 跑通，不代表所有系统都通，至少代表主干路径可用。</p>
<p>GitHub Actions 可以矩阵测试 Ubuntu、macOS、Windows。全部系统都跑容器成本高，可以主系统跑完整搭建，其他系统跑静态检查或轻量冒烟。CI 步骤：检出代码、安装 Docker、缓存依赖、执行 <code>make setup</code>、执行 <code>make test</code>、收集诊断日志。失败时上传日志和 <code>doctor.sh</code> 输出。新人本地失败时，团队可以先看 CI 是否也失败，缩小范围。</p>
<pre><code class="language-yaml"># .github/workflows/dev-env.yml
name: dev-env

on:
  pull_request:
  push:
    branches: [main]

jobs:
  bootstrap:
    runs-on: ubuntu-22.04
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.11.1
          cache: pnpm
      - run: corepack enable
      - run: pnpm install --frozen-lockfile
      - run: docker compose up -d --wait
      - run: bash scripts/seed.sh
      - run: pnpm run smoke
      - run: bash scripts/doctor.sh
        if: failure()
</code></pre>
<p>CI 里要注意端口冲突、资源限制、Docker 服务可用性。GitHub Actions 的 Ubuntu runner 自带 Docker，macOS runner 的 Docker 支持不同。Compose 服务启动慢，给足超时。数据库健康检查失败时打印容器日志：<code>docker compose logs postgres</code>。CI 日志要能直接定位问题，不要只显示“exit code 1”。团队可以写一个 <code>scripts/ci-diagnostics.sh</code>，失败时自动收集版本、端口、容器状态、最近日志。</p>
<p>CI 验证还要覆盖文档命令。README 写 <code>make setup</code>，CI 就跑 <code>make setup</code>。README 写 <code>make dev</code>，CI 至少检查命令存在。文档里的示例账号、示例 URL、环境变量名都要在冒烟测试里出现。文档和脚本分离是腐烂的开始。把 README 当代码测，成本不高，收益很大。</p>
<h2>诊断与错误信息：让新人能自助</h2>
<p>一键搭建不可能永不失败。失败后的体验决定新人是否崩溃。错误信息要具体。<code>Error: exit code 1</code> 没有信息量。<code>PostgreSQL 5433 端口被占用，可能是你本机已安装 PostgreSQL。执行 lsof -i :5433 查看，或修改 .env 中的 POSTGRES_PORT</code> 才是有效信息。</p>
<p><code>make doctor</code> 要成为固定入口。输出系统版本、Docker 版本、Compose 版本、工具链版本、端口占用、磁盘空间、代理变量、容器状态、最近日志。新人把输出贴到群里，老人一眼能看出问题。诊断脚本不要收集敏感信息，token、密码、私有仓库地址要过滤。收集前告诉新人会收集什么。</p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

redact() {
  sed -E 's/(TOKEN|PASSWORD|SECRET|KEY)=.*/\1=[REDACTED]/Ig'
}

{
  echo &quot;=== system ===&quot;
  uname -a || true
  echo
  echo &quot;=== tools ===&quot;
  docker --version 2&gt;/dev/null || true
  docker compose version 2&gt;/dev/null || true
  node --version 2&gt;/dev/null || true
  pnpm --version 2&gt;/dev/null || true
  echo
  echo &quot;=== docker ps ===&quot;
  docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' 2&gt;/dev/null || true
  echo
  echo &quot;=== compose ps ===&quot;
  docker compose ps 2&gt;/dev/null || true
  echo
  echo &quot;=== env ===&quot;
  env | grep -E '^(HTTP_PROXY|HTTPS_PROXY|NO_PROXY|DATABASE_URL|REDIS_URL)=' | redact || true
  echo
  echo &quot;=== disk ===&quot;
  df -h . || true
} &gt; doctor-output.txt

echo &quot;诊断信息已写入 doctor-output.txt，请检查后粘贴到求助线程。&quot;
</code></pre>
<p>诊断脚本要快。跑 5 分钟的诊断没人用。容器日志只取最近 100 行。端口检查只查项目相关端口。网络检查只请求健康检查地址，不要扫描整个网段。脚本失败也要继续收集其他信息，不要第一项失败就退出。用 <code>|| true</code> 包住非关键命令。</p>
<p>错误信息里放文档链接。新人不会搜内部 Wiki，但会点链接。链接指向具体故障排查段落，不要指向首页。比如“端口冲突见 README#port-conflict”。文档锚点要稳定，重命名标题时记得改链接。团队可以做一个短链接服务，但别增加维护负担。相对链接就够。</p>
<h2>安全边界：一键不能变成“一键盘”</h2>
<p>一键搭建脚本会被新人直接执行，权限要给足，风险要控制。最忌讳 <code>curl http://… | bash</code>，尤其是没有 HTTPS、没有校验和、没有版本锁。安装脚本从官方源下载，固定版本，校验 checksum。内部脚本走代码审查。脚本里不要写死生产密钥。开发环境密钥用 <code>.env.example</code> 提供模板，<code>.env</code> 进 <code>.gitignore</code>。</p>
<p>容器里不要用 root 跑应用。Dev Container 用 <code>remoteUser</code>，Dockerfile 创建普通用户。Compose 服务尽量用镜像默认非 root 用户，数据库除外。挂载宿主机目录要最小化，不要挂 <code>/</code>、<code>$HOME</code>、Docker socket。需要 Docker 命令时用 Docker-in-Docker 或远程 Docker，别把宿主机 Docker socket 直接挂进去。Docker 安全文档明确提醒 Docker daemon 权限很高，挂 socket 等于给容器很大权限。<a href="https://docs.docker.com/engine/security/">Docker 安全文档</a></p>
<p>密钥管理要区分环境。开发环境用假密钥，测试支付用沙箱。README 写清楚哪些密钥必须自己申请，哪些可以用默认值。内部服务 token 不要提交到仓库，CI 用 secrets。新人本地跑不起来，很多时候是缺一个内部 token。文档要给申请路径和大概耗时，别让新人以为是自己命令写错了。</p>
<p>依赖安装也要注意供应链。锁文件进仓库，CI 用冻结模式。内部 registry 配 token 时用环境变量，不写进 <code>.npmrc</code> 提交。Docker 镜像固定版本或 digest，定期扫描漏洞。开发环境不追求零漏洞，关键镜像要跟进安全更新。团队可以每月跑一次镜像更新，CI 通过后合并。别让开发环境停在两年前的 PostgreSQL。</p>
<h2>文档：一键搭建的另一半</h2>
<p>一键搭建的文档不是“安装说明”，是新人路径。README 开头给三条命令，五分鐘内能跑起来。后面再讲原理、配置、故障排查。文档顺序按新人需要排，不按技术模块排。新人先要“跑起来”，再要“知道为什么”，最后才要“改配置”。</p>
<p>README 骨架可以这样：项目一句话、环境要求、三条命令、访问地址、示例账号、常用命令表、故障排查、架构图、贡献指南。环境要求写清楚 Docker 版本、内存建议、支持系统。三条命令不要超过三行，超过就不是一键。访问地址用表格列出前端、API、数据库、MinIO、MailHog。示例账号和密码写在同一屏，别让新人翻三页。</p>
<p>Diátaxis 文档框架把文档分成教程、操作指南、参考、解释四类。新人上手文档主要是教程和操作指南，参考内容放后面。教程要带人走通一次，操作指南解决具体任务。概念解释不要塞进入门教程，新人会被劝退。<a href="https://diataxis.fr/">Diátaxis 文档框架</a></p>
<p>文档要有人味。不要写“执行以下命令即可完成环境初始化”，写“先跑这条，第一次会下载镜像，大概 3 到 5 分钟”。告诉新人正常现象：第一次慢、日志多、某个警告可以忽略。告诉新人异常现象：端口冲突、代理报错、Docker 没启动。新人最怕“不知道现在正不正常”。</p>
<p>文档要跟脚本一起改。PR 改了一键命令，README 必须同步。CI 可以检查 README 里的命令是否存在。更简单的方法：让新人在入职第一周按 README 走一遍，记录卡点。老人已经环境就绪，看不出问题。新人是最好的文档测试员。每季度找一位没跑过项目的人做一次“冷启动演练”，把卡点写进 issue。</p>
<h2>迁移、回滚和清理</h2>
<p>一键搭建要能升级，也要能回滚。镜像升级、依赖大版本升级、数据库 schema 变更，都可能让旧环境不兼容。升级脚本要备份数据卷，迁移前打印影响范围。回滚要保留旧镜像 tag 和旧依赖锁文件。新人不需要懂所有迁移细节，但要知道“升级失败怎么回到昨天”。</p>
<p>数据卷是本地开发数据的主要存放位置。Docker 卷文档说明卷由 Docker 管理，删除容器不会自动删除卷。重置环境时要明确是否删卷。<code>make reset</code> 可以删容器和卷，但必须二次确认。删除数据库卷前提醒新人备份。别让一条命令把一周测试数据清空。<a href="https://docs.docker.com/engine/storage/volumes/">Docker 卷文档</a></p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

read -r -p &quot;这会删除本地数据库、缓存和 MinIO 数据，确定？输入 RESET 继续：&quot; answer
if [[ &quot;$answer&quot; != &quot;RESET&quot; ]]; then
  echo &quot;已取消。&quot;
  exit 0
fi

docker compose down -v
docker compose up -d --wait
bash scripts/seed.sh
echo &quot;环境已重置，种子数据已恢复。&quot;
</code></pre>
<p>清理脚本也要有。新人试用后离职或换项目，本地镜像和卷占几十 GB。提供 <code>make clean</code> 删除项目相关容器、网络、卷和镜像。不要清理全局 Docker 资源，别影响其他项目。清理前列出将删除的内容，让用户确认。文档写清楚哪些数据会丢，哪些可以恢复。</p>
<h2>指标与迭代：把新人体验当产品运营</h2>
<p>一键搭建上线不是终点。团队要跟踪首次成功时间、失败率、求助次数、CI 搭建耗时。数据不用复杂，入职问卷、群聊关键词、CI 日志都能用。新人卡在哪一步，往往就是文档和脚本的下一版重点。每季度复盘一次，别等新人抱怨才修。</p>
<p>可以做一个简单埋点：<code>bootstrap.sh</code> 结束时输出总耗时，失败时输出失败步骤。CI 收集这些数据，汇总成趋势。注意隐私，不要收集用户目录、用户名、IP。只收集步骤名、耗时、错误码。数据量小也能看出问题。比如“安装依赖”经常失败，可能是 registry 配置不清楚；“启动数据库”经常超时，可能是健康检查太短。</p>
<p>Google SRE 的实践强调用可观测性理解系统行为，开发环境也可以借鉴。搭建脚本的日志、耗时、失败步骤就是开发环境的可观测性。没有这些，优化只能靠感觉。<a href="https://sre.google/">Google SRE</a></p>
<p>迭代节奏别太猛。每月修一个高频卡点，比一次性重写整个脚本有效。新人反馈里出现三次的问题优先修。文档里搜不到的报错，补进故障排查。CI 里反复超时的步骤，查缓存和网络。一键搭建是长期维护的基础设施，不是一次性项目。</p>
<h2>一个最小完整骨架</h2>
<p>把上面的东西收拢成一个仓库骨架。不要照抄全部，按项目裁剪。下面这个结构适合中小型 Web 项目，Docker + Makefile + Dev Container + Compose + 种子数据 + CI。</p>
<pre><code class="language-text">.
├── .devcontainer/
│   ├── Dockerfile
│   └── devcontainer.json
├── .github/
│   └── workflows/
│       └── dev-env.yml
├── scripts/
│   ├── bootstrap.sh
│   ├── doctor.sh
│   ├── reset.sh
│   ├── seed.sh
│   └── initdb/
│       └── 001-extensions.sql
├── compose.yaml
├── Makefile
├── mise.toml
├── .env.example
├── .gitattributes
└── README.md
</code></pre>
<p>README 的开头可以短一些：</p>
<pre><code class="language-markdown"># App

 五分钟启动

需要 Docker Desktop 4.30+，建议内存 8GB。

```bash
make setup
make dev
</code></pre>
<p>打开 http://localhost:3000，使用 <a href="mailto:demo@example.com">demo@example.com</a> / demo 登录。</p>
<p>常见问题见 <a href="#%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5">故障排查</a>。卡住了运行 <code>make doctor</code>，把 <code>doctor-output.txt</code> 发到 #dev-help。</p>
<pre><code>
这个骨架的关键不是文件多，而是每个文件都有明确职责。`bootstrap.sh` 编排首次搭建，`doctor.sh` 诊断，`seed.sh` 初始化数据，`compose.yaml` 管依赖服务，`devcontainer.json` 管统一工作区，CI 管持续验证。新人只需要记住两三条命令，其余由脚本和文档兜底。

 最后几句实在话

开发环境一键搭建不是把命令包一层。它要让新人知道现在发生了什么、失败了怎么办、下一步去哪。容器、Dev Container、mise、Codespaces 都是工具，工具解决一致性和速度，解决不了文档腐烂和错误信息含糊。团队愿意把新人体验当产品维护，一键搭建才有生命。

先做最小闭环：一条命令起依赖，一条命令装依赖，一条命令验证，一份种子数据，一页 README。跑通后再加 Dev Container、云环境、CI 矩阵、缓存优化。每次新人卡住，都是一次改进机会。把卡点修掉，下一位新人就少走一段弯路。开发环境这件事，做一次不够，持续做才有复利。
</code></pre>