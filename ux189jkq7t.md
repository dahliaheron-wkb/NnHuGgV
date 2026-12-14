<h1>安全左移：把安全扫描嵌入开发流程</h1>
<p>安全左移这四个字，很多团队都听过。真做起来，常见画面是：安全团队买了几台扫描器，拉个群，让开发在发版前跑一遍。开发嫌慢，安全嫌漏，最后扫描报告躺在共享盘里，没人点开。这不叫左移。左移不是把扫描器从上线前搬到上线前两周。左移是改反馈回路：让问题在写代码的人手里出现，让修复成本低到愿意修，让门禁规则稳定、可解释、能申诉。NIST SSDF 把安全实践放回软件生命周期，强调组织要定义、实施、持续改进安全开发流程，不是靠一次渗透测试兜底。<a href="https://csrc.nist.gov/pubs/sp/800/218/final">NIST SP 800-218</a></p>
<p>我见过最有效的左移，往往不炫。开发提交代码前，本地钩子拦住一个硬编码密钥。PR 里只扫本次改动，十分钟内给出高置信度问题。依赖机器人每周提合并请求。镜像进仓库前被策略拦住。上线后 DAST 只负责验证暴露面。每一步都不大，串起来就是流程。安全团队的角色从“找漏洞的人”变成“做护栏的人”。CISA 的 Secure by Design 也把责任往前推：安全不该只由客户承担，产品制造方要把安全设计放进默认流程。<a href="https://www.cisa.gov/securebydesign">CISA Secure by Design</a></p>
<p>这篇文章写给正在落地左移的工程团队。不讲空泛原则，讲扫描放哪、规则怎么定、代码怎么写、门禁怎么不招人烦、度量怎么做才不变成考核漏洞数量。代码示例可以直接改。工具会换，思路别换。</p>
<h2>一、左移的目标不是“多扫几次”</h2>
<p>扫描次数多，不等于风险低。很多团队上线了 SAST、SCA、Secret Scanning、容器扫描、IaC 扫描，报告数量暴涨。开发打开 PR，看到四十条告警，其中三十条是测试代码里的假密钥、两条是框架误报、三条是低危信息泄露。人的注意力是有限资源。告警一多，开发学会一件事：忽略。左移失败，从告警疲劳开始。</p>
<p>左移的核心指标是反馈质量和修复速度。一个高危 SQL 注入，在 IDE 里提示，开发五分钟改完。在 PR 里提示，开发半小时改完。在测试环境发现，开发要回忆上下文，半天。在生产发现，安全、运维、开发一起开会，几天。OWASP Top 10 把注入、失效访问控制、加密失败等列为常见应用风险，这些问题越早看见越好改。<a href="https://owasp.org/www-project-top-ten/">OWASP Top 10</a></p>
<p>别追求“全量扫描每个提交”。追求“在正确的位置，用正确的规则，给出正确的动作”。动作分三类：阻断、提醒、记录。密钥泄露、高危注入、明确的反序列化漏洞，阻断。低危配置建议、缺少安全响应头，提醒。依赖版本落后但无已知利用，记录并排期。规则没有动作分类，门禁就会变成噪音制造机。</p>
<p>OWASP SAMM 把软件保证实践拆成策略、设计、实现、验证、运营等维度，适合用来评估当前成熟度，不是拿来一次打满分。<a href="https://owasp.org/www-project-samm/">OWASP SAMM</a> 左移落地先看现状：有没有统一代码托管、有没有 CI、PR 是否强制评审、依赖锁文件是否提交、镜像是否统一构建。这些基础比买工具重要。没有 CI 的团队，先做本地钩子和周扫描。有 CI 的团队，做增量门禁。别跳级。</p>
<br>https://hw.ijxzvm.cn/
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
<br>https://ej.iisxzf.cn/<h2>二、把扫描点铺在开发者已经待着的地方</h2>
<p>开发者不会为了安全扫描专门打开一个新平台。扫描要嵌进已有路径：IDE、提交钩子、PR/MR、CI、制品仓库、运行时。每个点解决不同问题。</p>
<p>IDE 和本地钩子解决“别提交”。密钥、调试后门、危险函数调用，适合本地拦截。PR/MR 解决“别合并”。增量 SAST、依赖漏洞、IaC 高危配置，适合这里。CI 主分支解决“别漏网”。全量扫描、SBOM 生成、镜像签名。制品仓库解决“别分发”。镜像扫描、签名验证、策略准入。运行时解决“别扩散”。DAST、RASP、WAF 日志、异常行为检测。</p>
<p>GitHub 的代码扫描文档把 CodeQL 等工具接入仓库，在 PR 和分支上运行，结果进入代码扫描界面，可以和分支保护规则联动。<a href="https://docs.github.com/en/code-security/code-scanning">GitHub Code Scanning</a> GitLab 的 SAST 文档也强调在 CI/CD 流水线中运行分析器，结果汇入合并请求和安全仪表盘。<a href="https://docs.gitlab.com/ee/user/application_security/sast/">GitLab SAST</a> 工具不同，模式一样：结果要出现在开发做决定的地方。</p>
<p>一个常见误区：所有扫描都放 CI。CI 变成慢速收费站。开发等十五分钟，只为看一条“缺少 X-Frame-Options”的低危提示。PR 门禁要快。全量深度扫描放夜间或主分支。分层，别一锅炖。</p>
<h2>三、先定规则：阻断、提醒、记录</h2>
<p>规则治理是左移的脏活。没有规则治理，工具越多，信任越少。建议每个规则有四个字段：规则 ID、严重级别、动作、负责人。严重级别不是拍脑袋。可以参考 CWE Top 25、OWASP Top 10、CVSS、EPSS、业务暴露面。CWE Top 25 列出最危险软件弱点，适合做 SAST 规则优先级参考。<a href="https://cwe.mitre.org/top25/">CWE Top 25</a></p>
<p>动作定义要写进工程规范。比如：</p>
<ul>
<li>硬编码云密钥、私钥、访问令牌：阻断合并，要求轮换密钥。</li>
<li>高危命令注入、SQL 注入、路径穿越：阻断合并，必须修复或安全负责人审批例外。</li>
<li>高危依赖漏洞且有已知利用：阻断合并，升级或替换。</li>
<li>中危依赖漏洞无已知利用：提醒，进入周排期。</li>
<li>缺少安全响应头：记录，季度治理。</li>
<li>测试目录里的示例密钥：白名单，但要有注释和过期时间。</li>
</ul>
<p>例外机制必须有。没有例外，开发会绕过门禁。例外不是“点一下忽略”。例外要有原因、负责人、到期时间、补偿措施。比如“该内部服务只在内网，WAF 已限制来源，30 天内升级”。到期自动重新打开。安全团队每周看例外列表，不靠记忆。</p>
<p>OWASP ASVS 提供应用安全验证要求，适合把“我们到底要验证什么”写清楚，避免扫描器牵着鼻子走。<a href="https://owasp.org/www-project-application-security-verification-standard/">OWASP ASVS</a> 扫描器能覆盖一部分，不能覆盖业务逻辑授权。别把 ASVS 合规全押在 SAST 上。</p>
<h2>四、本地第一道闸：pre-commit 与密钥扫描</h2>
<p>本地钩子是左移里性价比最高的一层。它不依赖网络，不占 CI 分钟，反馈最快。缺点是容易被 <code>--no-verify</code> 绕过。所以本地钩子负责“早发现”，CI 负责“最终兜底”。两层都要有。</p>
<p><code>pre-commit</code> 是常用的钩子管理工具，可以用 YAML 声明多个检查器，在提交前运行。<a href="https://pre-commit.com/">pre-commit</a> 下面示例包含密钥扫描、基础文件检查、Semgrep 本地规则。Semgrep 的规则语法适合写团队自己的危险模式，文档里有 playground 和规则示例。<a href="https://semgrep.dev/docs/">Semgrep Docs</a></p>
<pre><code class="language-yaml"># .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
        name: gitleaks secret scan
        args: [&quot;--verbose&quot;, &quot;--redact&quot;]

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-added-large-files
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: local
    hooks:
      - id: semgrep-local
        name: semgrep local rules
        entry: semgrep --config .semgrep/ --error --quiet
        language: system
        types: [python, javascript, typescript, java, go]
        pass_filenames: false
</code></pre>
<p>Semgrep 自定义规则示例。规则不必多，先写团队真正会犯的错。比如 Python 里 <code>eval</code> 接收外部输入、Java 里字符串拼接 SQL、Node 里 <code>child_process.exec</code> 拼接用户参数。规则写得越宽，误报越多。先窄后宽。</p>
<pre><code class="language-yaml"># .semgrep/python-danger.yml
rules:
  - id: python-eval-user-input
    languages: [python]
    severity: ERROR
    message: &quot;避免对不可信输入使用 eval。改用 ast.literal_eval 或显式解析。&quot;
    patterns:
      - pattern: eval($X)
      - pattern-not: eval(&quot;...&quot;)
      - pattern-not: eval(b&quot;...&quot;)
    metadata:
      category: security
      cwe: &quot;CWE-95&quot;
      owasp: &quot;A03:2021&quot;

  - id: python-subprocess-shell-true
    languages: [python]
    severity: WARNING
    message: &quot;shell=True 容易引入命令注入。确认参数来源，优先使用参数列表。&quot;
    patterns:
      - pattern: subprocess.$FUNC(..., shell=True, ...)
    metadata:
      category: security
      cwe: &quot;CWE-78&quot;
</code></pre>
<p>密钥扫描要特别注意误报。测试夹具、文档示例、CI 变量名都可能触发。Gitleaks 支持配置文件和白名单。白名单要写路径、规则、过期时间。别用全局忽略把整个 <code>tests/</code> 关掉。真实项目里，测试代码也可能连真实测试环境。密钥一旦提交，立刻轮换。扫描器只能告诉你泄露，不能替你止血。GitHub 的密钥扫描文档也强调检测到密钥后的撤销和轮换流程。<a href="https://docs.github.com/en/code-security/secret-scanning">GitHub Secret Scanning</a></p>
<p>本地钩子安装要简单。仓库根目录放 <code>make setup</code> 或 <code>./scripts/bootstrap.sh</code>。README 第一屏写清楚。新同学克隆后一条命令装好。别让安全配置靠口口相传。</p>
<h2>五、PR 门禁：增量扫描，十分钟内给结论</h2>
<p>PR/MR 是左移的主战场。这里做门禁，开发愿意改，因为代码上下文还在脑子里。这里做全量扫描，开发会骂人，因为等太久。原则：PR 只扫本次改动相关范围，主分支做全量。</p>
<p>GitHub Actions 示例：Semgrep 做增量 SAST，Gitleaks 做密钥扫描，Trivy 做文件系统和依赖扫描。Trivy 文档覆盖容器镜像、文件系统、Git 仓库、IaC 等扫描目标。<a href="https://aquasecurity.github.io/trivy/">Trivy Docs</a> 示例里用 <code>--exit-code</code> 控制门禁。注意：先让提醒模式跑两周，看误报，再开阻断。直接开阻断，团队会炸。</p>
<pre><code class="language-yaml"># .github/workflows/security-pr.yml
name: security-pr
on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  security-events: write
  pull-requests: write

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  semgrep:
    runs-on: ubuntu-latest
    container:
      image: semgrep/semgrep
    steps:
      - uses: actions/checkout@v4
      - name: semgrep ci
        run: semgrep ci --config auto --sarif --output semgrep.sarif
        env:
          SEMGREP_APP_TOKEN: ${{ secrets.SEMGREP_APP_TOKEN }}
      - name: upload sarif
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: semgrep.sarif

  trivy-fs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: trivy fs
        uses: aquasecurity/trivy-action@0.24.0
        with:
          scan-type: fs
          scan-ref: .
          format: sarif
          output: trivy.sarif
          severity: CRITICAL,HIGH
          exit-code: &quot;0&quot; # 先提醒，稳定后改 1
      - name: upload trivy sarif
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy.sarif
</code></pre>
<p>GitLab CI 示例。GitLab SAST 模板可以直接引入，但很多团队需要自定义规则和排除路径。下面用 Semgrep 和 Trivy 手动跑，结果存成制品。合并请求里用 <code>rules</code> 控制只在 MR 跑。注意镜像版本固定，别用 <code>latest</code>。供应链安全从固定版本开始。</p>
<pre><code class="language-yaml"># .gitlab-ci.yml
stages:
  - security

semgrep-sast:
  stage: security
  image: semgrep/semgrep:1.78.0
  rules:
    - if: $CI_PIPELINE_SOURCE == &quot;merge_request_event&quot;
  script:
    - semgrep ci --config auto --sarif --output semgrep.sarif
  artifacts:
    when: always
    paths:
      - semgrep.sarif
    expire_in: 7 days

trivy-fs:
  stage: security
  image:
    name: aquasec/trivy:0.53.0
    entrypoint: [&quot;&quot;]
  rules:
    - if: $CI_PIPELINE_SOURCE == &quot;merge_request_event&quot;
  script:
    - trivy fs --format sarif --output trivy.sarif --severity CRITICAL,HIGH --exit-code 0 .
  artifacts:
    when: always
    paths:
      - trivy.sarif
    expire_in: 7 days

gitleaks:
  stage: security
  image:
    name: zricethezav/gitleaks:v8.18.4
    entrypoint: [&quot;&quot;]
  rules:
    - if: $CI_PIPELINE_SOURCE == &quot;merge_request_event&quot;
  script:
    - gitleaks detect --source . --redact --verbose --report-format sarif --report-path gitleaks.sarif
  artifacts:
    when: always
    paths:
      - gitleaks.sarif
    expire_in: 7 days
</code></pre>
<p>增量扫描有坑。只扫 diff 容易漏掉“旧代码被新入口暴露”的问题。比如老接口本来只内网访问，新网关把它暴露公网。SAST 只扫新代码，看不到老接口。补偿措施：主分支每日全量扫描，架构变更评审加安全清单，DAST 对 staging 做暴露面验证。</p>
<p>PR 门禁的结果要可操作。报告里写清楚文件、行号、规则、修复建议、参考链接。别只写“CWE-79”。开发不是安全专家。给出“用参数化查询”“用 DOMPurify”“升级 lodash 到 4.17.21”这种能直接动手的建议。Semgrep 的 message 字段可以写修复建议。规则维护者要把这当成产品文案来写。</p>
<h2>六、依赖与供应链：别只看自己写的代码</h2>
<p>现代应用大部分代码来自依赖。SAST 扫自己写的代码，SCA 扫第三方组件。两个都要。依赖漏洞的麻烦在于：漏洞数据库更新快，依赖树深，传递依赖难升级。没有锁文件，每次构建依赖版本漂移，昨天没事今天爆炸。</p>
<p>OWASP Dependency-Check 是常见 SCA 工具，识别项目依赖并报告已知漏洞。<a href="https://owasp.org/www-project-dependency-check/">OWASP Dependency-Check</a> 商业工具和 GitHub Dependabot、GitLab Dependency Scanning 也能做。关键不是工具名，是流程：依赖清单、漏洞告警、升级责任人、例外期限。</p>
<p>GitHub Dependabot 可以自动提依赖升级 PR，配合安全公告更新。<a href="https://docs.github.com/en/code-security/dependabot">GitHub Dependabot</a> 实际使用建议：分组升级，别一个依赖一个 PR。小版本自动合并，大版本人工评审。测试覆盖率低的仓库，先别开自动合并。自动合并会把“依赖升级”变成“生产事故生成器”。</p>
<p>SBOM 是供应链左移的底账。CycloneDX 是常用 SBOM 标准，支持多种语言和制品。<a href="https://cyclonedx.org/">CycloneDX</a> 每次构建生成 SBOM，存到制品库。出事后能回答“哪个版本用了 log4j”。没有 SBOM，只能翻构建日志。</p>
<pre><code class="language-bash"># 生成 SBOM，以 Syft 为例
syft dir:. -o cyclonedx-json &gt; sbom.cdx.json

# 扫描 SBOM 中的漏洞
grype sbom:sbom.cdx.json -o table

# 在 CI 中失败阈值：只拦高危且有修复版本
grype sbom:sbom.cdx.json --fail-on high --only-fixed
</code></pre>
<p>供应链安全不止漏洞。SLSA 框架关注构建完整性，防止构建过程被篡改。<a href="https://slsa.dev/">SLSA</a> OpenSSF Scorecard 检查开源项目安全实践，适合引入新依赖前做尽调。<a href="https://openssf.org/projects/scorecard/">OpenSSF Scorecard</a> 引入新包时看一下维护者活跃度、分支保护、是否签名发布。别把一个两年没更新、没有维护者的包放进核心链路。</p>
<p>签名和验证是分发环节的左移。Sigstore 的 cosign 可以对容器镜像签名，部署时验证签名。<a href="https://docs.sigstore.dev/cosign/overview/">Sigstore Cosign</a> 下面示例展示签名和验证。私钥管理用 KMS 或密钥less 签名，别把私钥塞 CI 变量。</p>
<pre><code class="language-bash"># 构建并推送镜像
docker build -t registry.example.com/app:1.2.3 .
docker push registry.example.com/app:1.2.3

# 使用 cosign 签名
cosign sign --yes registry.example.com/app:1.2.3

# 部署前验证签名
cosign verify registry.example.com/app:1.2.3 \
  --certificate-identity-regexp &quot;https://github.com/example/app/.github/workflows/release.yml@refs/heads/main&quot; \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
</code></pre>
<p>供应链门禁要防“绕过构建”。开发本地构建镜像推仓库，跳过 CI 签名。制品仓库准入策略要拒绝未签名镜像。Kubernetes 准入控制可以用 Kyverno 或 OPA Gatekeeper 验证签名。策略即代码，别靠人盯。</p>
<h2>七、容器与 IaC：把配置错误拦在部署前</h2>
<p>容器扫描分两层：镜像层和配置层。镜像层扫 OS 包和语言依赖漏洞。配置层扫 Dockerfile、Kubernetes YAML、Terraform。Trivy 可以扫镜像，Checkov 和 Conftest 可以扫 IaC 配置。Open Policy Agent 的文档提供了策略语言和集成方式。<a href="https://www.openpolicyagent.org/docs/latest/">Open Policy Agent</a></p>
<p>Dockerfile 先做基础加固。别用 <code>latest</code>，用固定 digest 或明确版本。别用 root 运行。多阶段构建减少攻击面。下面示例是常见写法。注意：不是所有基础镜像都提供非 root 用户，构建时要验证。</p>
<pre><code class="language-dockerfile"># 多阶段构建
FROM golang:1.22.5-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags=&quot;-s -w&quot; -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT [&quot;/app&quot;]
</code></pre>
<p>Trivy 扫镜像示例。CI 中构建后立刻扫描，别等推仓库后。高危漏洞有修复版本时阻断。没有修复版本的，记录并评估补偿措施。别一刀切“有高危就不发版”，业务会绕过流程。风险接受要有签字和到期时间。</p>
<pre><code class="language-bash"># 构建镜像
docker build -t app:local .

# 扫描镜像，按严重级别过滤，输出表格
trivy image --severity CRITICAL,HIGH app:local

# CI 门禁：只拦有修复版本的高危
trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 app:local
</code></pre>
<p>Kubernetes 配置扫描示例。Checkov 支持多种 IaC 框架。<a href="https://www.checkov.io/">Checkov</a> 下面 YAML 是故意有问题的 Deployment：没有设置 securityContext、允许特权、没有资源限制。扫描会报。修复建议写进规则说明。</p>
<pre><code class="language-yaml"># k8s/deployment-bad.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: demo
          image: nginx:latest
          securityContext:
            privileged: true
</code></pre>
<pre><code class="language-bash"># 扫描 Kubernetes YAML
checkov -d k8s --framework kubernetes

# 扫描 Terraform
checkov -d infra/terraform --framework terraform
</code></pre>
<p>Conftest 适合写团队自己的策略。比如禁止 <code>latest</code> 标签、禁止 <code>hostNetwork: true</code>、要求资源限制。策略用 Rego 写。下面示例检查容器镜像不能使用 <code>latest</code>。策略测试要跟代码一起评审，别让策略成为个人黑盒。</p>
<pre><code class="language-rego"># policy/kubernetes/no_latest.rego
package main

deny[msg] {
  input.kind == &quot;Deployment&quot;
  container := input.spec.template.spec.containers[_]
  endswith(container.image, &quot;:latest&quot;)
  msg := sprintf(&quot;容器 %s 使用了 latest 标签，请固定版本或 digest&quot;, [container.name])
}
</code></pre>
<pre><code class="language-bash"># 用 conftest 执行策略
conftest test k8s/deployment.yaml -p policy/kubernetes
</code></pre>
<p>IaC 扫描有个组织问题：谁修？平台团队修模块，业务团队修参数。策略报错指向模块内部，业务团队改不了。解决：平台团队维护“安全基线模块”，业务团队引用模块。策略只检查业务可控制的字段。模块内部问题由平台团队统一修。别把不可修的告警丢给业务。</p>
<h2>八、DAST 回到开发：用 staging 验证暴露面</h2>
<p>DAST 常被放在上线前，容易被当成安全团队的活。左移的做法：DAST 在 staging 自动跑，结果回到 MR 或缺陷系统。开发在合并前能看到“这个接口暴露了什么”。OWASP ZAP 提供 baseline 扫描和 API 扫描，适合 CI 集成。<a href="https://www.zaproxy.org/">OWASP ZAP</a></p>
<p>ZAP baseline 不需要登录，适合快速检查常见 Web 问题。复杂业务需要认证扫描，维护登录脚本。别指望 DAST 覆盖业务逻辑越权。越权要靠代码评审、权限矩阵测试、API 自动化测试。DAST 负责暴露面和常见配置问题。</p>
<pre><code class="language-yaml"># .github/workflows/dast-staging.yml
name: dast-staging
on:
  workflow_dispatch:
  schedule:
    - cron: &quot;0 2 * * *&quot;

jobs:
  zap-baseline:
    runs-on: ubuntu-latest
    steps:
      - name: ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.12.0
        with:
          target: &quot;https://staging.example.com&quot;
          rules_file_name: &quot;.zap/rules.tsv&quot;
          cmd_options: &quot;-a&quot;
</code></pre>
<p>ZAP 的规则文件可以调整告警级别。别默认全信。先跑两周，把误报写进规则文件。比如 staging 故意允许目录列表，那就把目录列表规则降级。规则文件要进仓库，跟代码一起评审。</p>
<p>API 扫描用 OpenAPI 规范。ZAP 支持导入 OpenAPI。CI 里启动 staging 服务，跑 API 扫描。注意：扫描会发真实请求，别打生产。测试数据要隔离。扫描频率别太高，避免触发限流和告警。</p>
<h2>九、漏洞修复闭环：找到不等于修好</h2>
<p>扫描器最擅长“发现”，最不擅长“推动修复”。左移能不能成，看修复闭环。每个漏洞要有：唯一 ID、严重级别、资产归属、责任人、修复期限、状态、验证记录。漏洞去重很重要。同一个依赖漏洞在十个仓库出现，应该合并成一条供应链任务，不是十条告警。</p>
<p>SLA 建议按严重级别和暴露面定。公网高危 7 天，内网高危 30 天，中危 90 天。别拍脑袋。SLA 要跟业务协商。支付链路和内部报表系统风险不同。漏洞有已知利用时，SLA 缩短。EPSS 和 CISA KEV 可以作为参考。CISA 的已知被利用漏洞目录适合做紧急响应输入。<a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog">CISA KEV</a></p>
<p>例外流程要透明。开发在 PR 里点“忽略”，必须填原因、补偿措施、到期时间。安全团队每周审。到期自动重开。别让例外变成永久关闭。例外数量本身是度量指标：例外多，说明规则不合理或修复资源不足。</p>
<p>修复验证要自动。开发说修了，扫描重新跑。依赖升级后，SCA 重新扫。镜像重建后，Trivy 重新扫。密钥轮换后，确认旧密钥失效。没有验证，漏洞状态永远不准。工具之间要能打通：Jira、GitHub Issues、GitLab Issues、Slack。别让安全团队手工抄报告。</p>
<h2>十、度量：别用漏洞总数考核开发</h2>
<p>漏洞总数适合看趋势，不适合考核个人。按团队排名漏洞数，结果一定是：少报、瞒报、把问题扫进白名单。左移度量应该看流程健康度：</p>
<ul>
<li>扫描覆盖率：多少仓库接入了 PR 门禁。</li>
<li>门禁平均耗时：PR 安全扫描是否超过十分钟。</li>
<li>高危漏洞平均修复时间：从发现到关闭。</li>
<li>逃逸率：生产发现的高危漏洞中，有多少本应在 PR 阶段发现。</li>
<li>例外数量与到期率：例外是否被清理。</li>
<li>误报率：开发标记的误报占告警比例。</li>
<li>依赖升级及时率：高危依赖漏洞在 SLA 内升级比例。</li>
<li>SBOM 覆盖率：多少制品有 SBOM。</li>
<li>签名验证覆盖率：多少镜像部署前验证签名。</li>
</ul>
<p>这些指标帮助改流程，不用于扣绩效。误报率高，去修规则。门禁慢，去优化增量扫描。例外多，去看规则是否脱离业务。度量要能被工程团队理解。别搞安全团队自嗨的复杂公式。</p>
<h2>十一、组织落地：平台团队做护栏，安全团队做规则</h2>
<p>左移不是安全团队单打独斗。最有效的组织模式：平台团队负责把扫描嵌进 CI/CD、制品仓库、开发门户；安全团队负责规则、威胁建模、例外审批、应急响应；业务团队负责修。安全冠军（Security Champion）在每个团队里做联络人，参加月度评审，反馈误报和流程痛点。</p>
<p>培训别做成一年一次的安全意识考试。做短、具体、跟代码相关。比如“本周安全规则：不要拼接 SQL”“密钥泄露后怎么轮换”“依赖升级冲突怎么处理”。新员工入职跑一遍本地扫描，看一次真实告警修复。安全团队写“修复手册”，每个高频规则配错误示例和正确示例。手册比 PPT 有用。</p>
<p>工具选型别追求大而全。先解决三个高频问题：密钥泄露、高危依赖、注入类漏洞。跑顺了再加容器、IaC、DAST。工具越多，维护成本越高。小团队可以用 GitHub 原生能力 + Semgrep + Trivy + Gitleaks。中大团队再考虑商业平台。商业平台的价值在聚合、去重、策略、报表，不在“多一个扫描器”。</p>
<h2>十二、一个 90 天落地计划</h2>
<p>第 1—2 周：盘点。列出仓库、语言、CI 平台、制品仓库、部署方式。找三个试点仓库，选活跃、有测试、开发愿意配合的团队。别选最核心的交易系统做第一站，压力太大。</p>
<p>第 3—4 周：本地钩子。统一 <code>pre-commit</code>，接入 Gitleaks、基础文件检查、两三条 Semgrep 规则。写 README。收集误报。先不阻断，只提醒。每周看一次钩子绕过率。</p>
<p>第 5—6 周：PR 门禁。接入增量 SAST、Secret Scanning、依赖扫描。门禁先提醒。报告进 PR 评论。设定十分钟超时。超时就降级为异步扫描，别卡合并。</p>
<p>第 7—8 周：依赖与 SBOM。开启 Dependabot 或 Renovate。生成 SBOM。建立高危依赖 SLA。试点仓库开阻断。处理第一批例外。</p>
<p>第 9—10 周：容器与 IaC。镜像构建后扫描。高危有修复版本时阻断。IaC 扫描先覆盖 Kubernetes 和 Terraform。平台团队修基线模块。</p>
<p>第 11—12 周：DAST 与复盘。staging 跑 ZAP baseline。整理指标：覆盖率、耗时、修复时间、误报率、例外数。开复盘会。决定下一季度扩展范围。别急着全公司推广。先让试点团队说“这东西有用”。</p>
<h2>十三、常见坑</h2>
<p>坑一：把安全扫描当 CI 唯一任务。PR 里跑全量扫描，二十分钟没结果。开发绕过。解决：增量扫描，主分支全量。</p>
<p>坑二：规则太宽。<code>eval</code> 全禁，测试代码也报。开发学会忽略。解决：规则加路径过滤、输入来源判断、白名单带过期。</p>
<p>坑三：没有例外流程。开发直接改配置关规则。解决：例外入口、到期时间、审批人。</p>
<p>坑四：只报不修。报告进邮箱，没人看。解决：结果进 PR、进缺陷系统、有责任人。</p>
<p>坑五：安全团队独占规则。业务不理解，误报不改。解决：规则开源到仓库，安全冠军参与评审。</p>
<p>坑六：忽略供应链。只扫自己代码，依赖漏洞一堆。解决：SCA、SBOM、签名、准入策略。</p>
<p>坑七：度量变成排名。团队瞒报。解决：看流程指标，不看个人漏洞数。</p>
<p>坑八：工具版本漂移。CI 里用 <code>latest</code>，今天能跑明天挂。解决：固定版本，定期升级。</p>
<h2>结语</h2>
<p>安全左移不是一场工具采购。它是一套反馈系统：本地钩子让问题早出现，PR 门禁让问题不扩散，依赖和制品扫描让供应链可见，DAST 和运行时验证真实暴露面，漏洞闭环让发现变成修复。每个环节都要有人负责，规则要能解释，例外要能收敛。开发愿意用，左移才成立。开发绕过去，扫描器再多也只是摆设。</p>
<p>先从一个小仓库开始。装一个密钥扫描钩子。接一个增量 SAST。把一条高危规则跑通。看开发怎么说。修掉误报。再加下一条。左移是磨出来的，不是发文件发出来的。</p>