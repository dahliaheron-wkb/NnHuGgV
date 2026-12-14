<h1>团队编码规范制定：从讨论到自动化约束</h1>
<p>规范这件事，最怕两种走向。一种是把 style guide 抄进仓库，没人看，工具也不管。另一种是规则一开几百条，CI 天天红，团队开始绕路。真正能活下来的规范，通常不是写得最全的那份，而是讨论得够具体、约束得够轻、反馈够快的那份。</p>
<p>我见过一个前端团队，review 里一半评论在争单引号还是双引号、尾逗号要不要、import 顺序怎么排。半年后他们把这些全交给 Prettier，review 评论量掉了一半。人终于开始聊状态管理、错误边界、接口契约。规范的价值不在“统一审美”，在把重复决策拿走，把注意力留给设计判断。Google 的代码评审指南也把评审重点放在设计、功能、复杂度、测试上，格式问题应该被工具先处理掉。来源：<a href="https://google.github.io/engineering-practices/code-review/">Google 工程实践：代码评审</a>。</p>
<p>这篇文章聊一套可落地的流程：先讨论，形成最小规范；把规范拆成编辑器、提交前、CI、仓库侧四层约束；用渐进方式推旧代码；给例外留出口；定期清理规则。文章里会有代码示例，Node/TypeScript 为主，也会提 Python、Go 的工具链差异。不是万能模板，是一套可以拿去改的工作方法。</p>
<h2>一、先定规范要解决的问题</h2>
<p>团队开始写规范前，先别急着列规则。拿一张纸，把最近三个月的 review 评论翻出来，按类型归类：命名、格式化、错误处理、日志、测试、目录结构、依赖管理、安全。每类数一下出现次数。出现频率高、争议大、能自动检查的，优先进入规范。出现频率低、依赖上下文判断的，先写原则，不急着上工具。</p>
<p>规范要解决的核心问题很具体：减少重复争论，降低新人上手成本，让机器先拦住低级问题，让人专注于机器判断不了的部分。Google 的风格指南覆盖多种语言，但它的组织方式不是“把所有偏好写死”，而是按语言给出可执行约定和理由。团队可以借鉴这种结构，不必照抄条目。来源：<a href="https://google.github.io/styleguide/">Google Style Guides</a>。</p>
<p>还有一个常被忽略的问题：规范的服务对象是谁。只服务 reviewer，规范会变成挑刺清单。只服务新人，规范会写成教程。只服务工具，规范会变成配置文件的注释。比较稳的做法是同时服务三类人：写代码的人、评审代码的人、维护工具链的人。每一条规则都要能回答：谁受益，违反时会发生什么，能不能自动发现，例外怎么处理。</p>
<p>规则分三类更实用。第一类是可自动修复的，比如缩进、引号、分号、import 排序，交给 formatter。第二类是可自动检测但需要人判断的，比如未处理 Promise、危险的正则、过深的嵌套，交给 linter，必要时加解释。第三类是机器很难判断的，比如命名是否表达业务含义、模块边界是否合理、错误信息是否可行动，写进评审清单和设计原则。三类混在一起，工具链会肿，文档会虚。</p>
<br>https://jm.ijxzvm.cn/
<br>https://jm.axznbh.cn/
<br>https://jm.xzruck.cn/
<br>https://jm.oxzdpn.cn/
<br>https://jm.iisxzf.cn/
<br>https://nc.ijxzvm.cn/
<br>https://nc.axznbh.cn/
<br>https://nc.xzruck.cn/
<br>https://nc.oxzdpn.cn/
<br>https://nc.iisxzf.cn/
<br>https://rs.ijxzvm.cn/
<br>https://rs.axznbh.cn/
<br>https://rs.xzruck.cn/
<br>https://rs.oxzdpn.cn/
<br>https://rs.iisxzf.cn/
<br>https://vi.ijxzvm.cn/
<br>https://vi.axznbh.cn/
<br>https://vi.xzruck.cn/
<br>https://vi.oxzdpn.cn/
<br>https://vi.iisxzf.cn/
<br>https://zy.ijxzvm.cn/
<br>https://zy.axznbh.cn/
<br>https://zy.xzruck.cn/
<br>https://zy.oxzdpn.cn/
<br>https://zy.iisxzf.cn/
<br>https://do.ijxzvm.cn/
<br>https://do.axznbh.cn/
<br>https://do.xzruck.cn/
<br>https://do.oxzdpn.cn/
<br>https://do.iisxzf.cn/
<br>https://he.ijxzvm.cn/
<br>https://he.axznbh.cn/
<br>https://he.xzruck.cn/
<br>https://he.oxzdpn.cn/
<br>https://he.iisxzf.cn/
<br>https://lu.ijxzvm.cn/
<br>https://lu.axznbh.cn/
<br>https://lu.xzruck.cn/
<br>https://lu.oxzdpn.cn/
<br>https://lu.iisxzf.cn/
<br>https://pk.ijxzvm.cn/
<br>https://pk.axznbh.cn/
<br>https://pk.xzruck.cn/
<br>https://pk.oxzdpn.cn/
<br>https://pk.iisxzf.cn/
<br>https://lj.ijxzvm.cn/
<br>https://lj.axznbh.cn/
<br>https://lj.xzruck.cn/
<br>https://lj.oxzdpn.cn/
<br>https://lj.iisxzf.cn/
<br>https://pz.ijxzvm.cn/
<br>https://pz.axznbh.cn/
<br>https://pz.xzruck.cn/
<br>https://pz.oxzdpn.cn/
<br>https://pz.iisxzf.cn/
<br>https://tp.ijxzvm.cn/
<br>https://tp.axznbh.cn/
<br>https://tp.xzruck.cn/
<br>https://tp.oxzdpn.cn/
<br>https://tp.iisxzf.cn/
<br>https://xf.ijxzvm.cn/
<br>https://xf.axznbh.cn/
<br>https://xf.xzruck.cn/
<br>https://xf.oxzdpn.cn/
<br>https://xf.iisxzf.cn/
<br>https://bv.ijxzvm.cn/
<br>https://bv.axznbh.cn/
<br>https://bv.xzruck.cn/
<br>https://bv.oxzdpn.cn/
<br>https://bv.iisxzf.cn/
<br>https://fl.ijxzvm.cn/
<br>https://fl.axznbh.cn/
<br>https://fl.xzruck.cn/
<br>https://fl.oxzdpn.cn/
<br>https://fl.iisxzf.cn/
<br>https://jb.ijxzvm.cn/
<br>https://jb.axznbh.cn/
<br>https://jb.xzruck.cn/
<br>https://jb.oxzdpn.cn/
<br>https://jb.iisxzf.cn/
<br>https://nr.ijxzvm.cn/
<br>https://nr.axznbh.cn/
<br>https://nr.xzruck.cn/
<br>https://nr.oxzdpn.cn/
<br>https://nr.iisxzf.cn/
<br>https://rh.ijxzvm.cn/
<br>https://rh.axznbh.cn/
<br>https://rh.xzruck.cn/
<br>https://rh.oxzdpn.cn/
<br>https://rh.iisxzf.cn/
<br>https://vy.ijxzvm.cn/
<br>https://vy.axznbh.cn/
<br>https://vy.xzruck.cn/
<br>https://vy.oxzdpn.cn/
<br>https://vy.iisxzf.cn/
<br>https://zo.ijxzvm.cn/
<br>https://zo.axznbh.cn/
<br>https://zo.xzruck.cn/
<br>https://zo.oxzdpn.cn/
<br>https://zo.iisxzf.cn/
<br>https://ce.ijxzvm.cn/
<br>https://ce.axznbh.cn/
<br>https://ce.xzruck.cn/
<br>https://ce.oxzdpn.cn/
<br>https://ce.iisxzf.cn/
<br>https://gu.ijxzvm.cn/
<br>https://gu.axznbh.cn/
<br>https://gu.xzruck.cn/
<br>https://gu.oxzdpn.cn/
<br>https://gu.iisxzf.cn/
<br>https://ct.ijxzvm.cn/
<br>https://ct.axznbh.cn/
<br>https://ct.xzruck.cn/
<br>https://ct.oxzdpn.cn/
<br>https://ct.iisxzf.cn/
<br>https://gj.ijxzvm.cn/
<br>https://gj.axznbh.cn/
<br>https://gj.xzruck.cn/
<br>https://gj.oxzdpn.cn/
<br>https://gj.iisxzf.cn/
<br>https://kz.ijxzvm.cn/
<br>https://kz.axznbh.cn/
<br>https://kz.xzruck.cn/
<br>https://kz.oxzdpn.cn/
<br>https://kz.iisxzf.cn/
<br>https://op.ijxzvm.cn/
<br>https://op.axznbh.cn/
<br>https://op.xzruck.cn/
<br>https://op.oxzdpn.cn/
<br>https://op.iisxzf.cn/
<br>https://sf.ijxzvm.cn/
<br>https://sf.axznbh.cn/
<br>https://sf.xzruck.cn/
<br>https://sf.oxzdpn.cn/
<br>https://sf.iisxzf.cn/
<br>https://wv.ijxzvm.cn/
<br>https://wv.axznbh.cn/
<br>https://wv.xzruck.cn/
<br>https://wv.oxzdpn.cn/
<br>https://wv.iisxzf.cn/
<br>https://al.ijxzvm.cn/
<br>https://al.axznbh.cn/
<br>https://al.xzruck.cn/
<br>https://al.oxzdpn.cn/
<br>https://al.iisxzf.cn/
<br>https://eb.ijxzvm.cn/
<br>https://eb.axznbh.cn/
<br>https://eb.xzruck.cn/
<br>https://eb.oxzdpn.cn/
<br>https://eb.iisxzf.cn/
<br>https://ir.ijxzvm.cn/
<br>https://ir.axznbh.cn/
<br>https://ir.xzruck.cn/
<br>https://ir.oxzdpn.cn/
<br>https://ir.iisxzf.cn/
<br>https://mh.ijxzvm.cn/
<br>https://mh.axznbh.cn/
<br>https://mh.xzruck.cn/
<br>https://mh.oxzdpn.cn/
<br>https://mh.iisxzf.cn/
<br>https://gr.ijxzvm.cn/
<br>https://gr.axznbh.cn/
<br>https://gr.xzruck.cn/
<br>https://gr.oxzdpn.cn/
<br>https://gr.iisxzf.cn/
<br>https://cc.ijxzvm.cn/
<br>https://cc.axznbh.cn/
<br>https://cc.xzruck.cn/
<br>https://cc.oxzdpn.cn/
<br>https://cc.iisxzf.cn/
<br>https://ym.ijxzvm.cn/
<br>https://ym.axznbh.cn/
<br>https://ym.xzruck.cn/
<br>https://ym.oxzdpn.cn/
<br>https://ym.iisxzf.cn/
<br>https://ys.ijxzvm.cn/
<br>https://ys.axznbh.cn/
<br>https://ys.xzruck.cn/
<br>https://ys.oxzdpn.cn/
<br>https://ys.iisxzf.cn/
<br>https://ci.ijxzvm.cn/
<br>https://ci.axznbh.cn/
<br>https://ci.xzruck.cn/
<br>https://ci.oxzdpn.cn/
<br>https://ci.iisxzf.cn/
<br>https://gy.ijxzvm.cn/
<br>https://gy.axznbh.cn/
<br>https://gy.xzruck.cn/
<br>https://gy.oxzdpn.cn/
<br>https://gy.iisxzf.cn/
<br>https://ko.ijxzvm.cn/
<br>https://ko.axznbh.cn/
<br>https://ko.xzruck.cn/
<br>https://ko.oxzdpn.cn/
<br>https://ko.iisxzf.cn/
<br>https://oe.ijxzvm.cn/
<br>https://oe.axznbh.cn/
<br>https://oe.xzruck.cn/
<br>https://oe.oxzdpn.cn/
<br>https://oe.iisxzf.cn/<h2>二、讨论阶段：把隐性规则摊开</h2>
<p>讨论会不要开成“大家说一下喜欢什么风格”。这种会容易变成嗓门大的赢。有效做法是提前收集证据：review 里反复出现的评论、入职新人问过的问题、线上事故暴露的缺口、CI 里反复失败的检查、工具链里已经存在的配置。会上只讨论证据对应的规则，不讨论个人偏好。GitLab 的代码评审文档强调评审要围绕可维护性和一致性展开，规范讨论也可以借用这个思路：先看代码库现状，再定改法。来源：<a href="https://docs.gitlab.com/ee/development/code_review.html">GitLab Code Review Guidelines</a>。</p>
<p>会议议程可以很短。十分钟对齐目标：这次规范要解决哪三个问题。二十分钟过候选规则：每条规则写清范围、级别、例子、工具可行性、维护人。十五分钟定优先级：哪些进第一版，哪些进观察列表，哪些不做。最后五分钟定时间点和负责人。没有负责人的规则，基本等于没写。</p>
<p>规则准入标准建议写死。一条规则要进规范，至少满足四条：能说清适用范围；能给出正例和反例；能定义违反后的处理方式；有明确维护人。能自动化的再加一条：工具能在合理时间内跑完。不能自动化的规则，要能放进评审清单，不能只靠记忆。ESLint 的规则文档之所以好用，是因为每条规则都有适用范围、示例、配置项和版本信息，团队内部规范也可以照这个结构写。来源：<a href="https://eslint.org/docs/latest/">ESLint 文档</a>。</p>
<p>讨论阶段要允许反对意见进入记录。很多规范失败，不是规则错，是反对意见被压下去了，落地时没人配合。把“为什么不做某条规则”也写下来。半年后有人重新提，能直接看历史，不用再吵一遍。架构决策记录（ADR）适合干这个事：一个短文档，写背景、决策、后果。规范里争议大的条目，可以单独挂一份 ADR。来源：<a href="https://adr.github.io/">Architecture Decision Records</a>。</p>
<p>第一版规范不要追求全覆盖。选十到二十条规则足够。格式化、命名、错误处理、日志、测试目录、依赖声明、提交信息，这些是高频区。先把高频区管住，团队感受到收益，再扩。Google 的工程实践文档也强调小步、可评审的变更，规范落地同样适用。来源：<a href="https://google.github.io/engineering-practices/">Google 工程实践</a>。</p>
<h2>三、规范文档长什么样</h2>
<p>规范文档不建议写成长篇散文。它更像一个规则目录：每条规则有编号、范围、级别、理由、示例、工具映射、例外方式、维护人、生效日期。文档头部放版本号和变更记录。规则编号稳定，后面 CI 报错、评审评论、豁免记录都能引用。别用“第 3.2 条”这种容易漂移的编号。</p>
<p>一条规则可以这样写：</p>
<pre><code class="language-markdown"> TS-ERR-001 Promise 必须被 await 或 catch

- 范围：TypeScript 源码，排除测试夹具
- 级别：error
- 理由：未处理的 Promise rejection 会变成进程级未捕获异常，定位成本高
- 正例：
  ```ts
  await saveUser(user)
</code></pre>
<ul>
<li>反例：<pre><code class="language-ts">saveUser(user)
</code></pre>
</li>
<li>工具：@typescript-eslint/no-floating-promises</li>
<li>例外：事件回调里显式 void 并写原因</li>
<li>维护人：@frontend-infra</li>
<li>生效日期：2025-03-01</li>
</ul>
<pre><code>
文档放在代码仓库里，跟代码一起评审。位置可以固定为 `docs/engineering/coding-standards.md`，规则配置放 `eslint.config.mjs`、`.prettierrc`、`.editorconfig`。文档和配置同仓库，改规则必须一起改，避免“文档说 A，工具跑 B”。GitHub 的 CODEOWNERS 可以给规范和工具配置指定负责人，规则变更自动找对人评审。来源：[GitHub CODEOWNERS 文档](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)。

规范需要版本化。版本号不用太复杂，日期加序号就行。每次变更记录三件事：改了什么、为什么改、影响范围。提交信息可以用 Conventional Commits，规范变更走 `docs(standards): ...`，工具规则变更走 `chore(lint): ...`。提交信息规范本身也可以自动化检查。Conventional Commits 的好处是变更历史可读，后面生成 changelog 也方便。来源：[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)。

文档里要写“不做什么”。比如：不强制所有函数写 JSDoc；不强制每个文件一个导出；不强制 100% 测试覆盖率；不禁止 `any` 但要求新增 `any` 有注释和豁免记录。边界写清楚，团队才知道规范不是无限扩张的法律。PEP 8 这种经典规范也有“一致性”章节，提醒团队在局部一致和项目一致之间做取舍。来源：[PEP 8](https://peps.python.org/pep-0008/)。

 四、自动化约束的四层结构

规范落地不要只靠 CI。CI 反馈慢，开发者提交后等几分钟才看到红色，体验很差。比较稳的是四层：编辑器层、提交前层、CI 层、仓库侧强制层。每层职责不同，规则放置也不同。快反馈放前面，重检查放后面。

编辑器层解决“保存即格式化”。EditorConfig 统一缩进、换行符、字符集、末尾空行这些基础项，跨编辑器生效。它不是 linter，但能消掉大量无意义 diff。团队里有人用 VS Code，有人用 JetBrains，有人用 Vim，EditorConfig 是成本最低的公约数。来源：[EditorConfig](https://editorconfig.org/)。

```ini
# .editorconfig
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
</code></pre>
<p>提交前层解决“别把明显问题提交上去”。JS/TS 团队常用 Husky 加 lint-staged，只对暂存文件跑 formatter 和 linter。Python 团队常用 pre-commit，配置集中，语言无关。提交前检查要快，控制在几秒到十几秒。全量类型检查、全量测试不要放这里，放 CI。lint-staged 的文档明确它的定位是只跑 staged 文件，避免全仓库扫描。来源：<a href="https://github.com/lint-staged/lint-staged">lint-staged</a>。</p>
<pre><code class="language-json">// package.json（节选）
{
  &quot;scripts&quot;: {
    &quot;lint&quot;: &quot;eslint .&quot;,
    &quot;lint:fix&quot;: &quot;eslint . --fix&quot;,
    &quot;format&quot;: &quot;prettier . --write&quot;,
    &quot;format:check&quot;: &quot;prettier . --check&quot;,
    &quot;typecheck&quot;: &quot;tsc --noEmit&quot;,
    &quot;test&quot;: &quot;vitest run&quot;
  },
  &quot;lint-staged&quot;: {
    &quot;*.{ts,tsx,js,jsx,mjs,cjs}&quot;: [
      &quot;eslint --fix&quot;,
      &quot;prettier --write&quot;
    ],
    &quot;*.{json,md,yml,yaml,css,scss}&quot;: [
      &quot;prettier --write&quot;
    ]
  }
}
</code></pre>
<pre><code class="language-bash"># .husky/pre-commit
npx lint-staged
</code></pre>
<pre><code class="language-yaml"># .pre-commit-config.yaml（Python 团队示例）
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-yaml
</code></pre>
<p>CI 层解决“合并前必须过”。CI 跑全量 lint、format check、typecheck、单测、安全扫描。GitHub Actions 适合做编排，缓存依赖，矩阵跑多版本。CI 里的检查要稳定，不能今天红明天绿。规则升级和依赖升级分开提交，方便定位。来源：<a href="https://docs.github.com/en/actions">GitHub Actions 文档</a>。</p>
<pre><code class="language-yaml"># .github/workflows/ci.yml
name: ci

on:
  pull_request:
  push:
    branches: [main]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run format:check
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
</code></pre>
<p>仓库侧强制层解决“规则不是建议”。GitHub 分支保护可以把 CI 检查设为 required，CODEOWNERS 让规范和关键目录必须由负责人评审。合并队列、自动合并、依赖升级机器人也可以接进来。Renovate 可以自动提依赖升级 PR，减少工具链陈旧带来的规则失效。来源：<a href="https://docs.renovatebot.com/">Renovate 文档</a>。</p>
<p>四层不是越多越好。小团队可能只需要 EditorConfig 加 CI。前端团队加 lint-staged 收益明显。后端团队如果构建慢，提交前只跑 formatter，lint 放 CI。原则是：越靠前越轻，越靠后越全。别让 pre-commit 跑三分钟，开发者会直接 <code>--no-verify</code>。</p>
<h2>五、格式化和 lint 要分工</h2>
<p>格式化工具和 linter 打架，是规范落地最常见的坑。Prettier 负责排版，ESLint 负责代码质量和部分语义规则。让 ESLint 管缩进、引号、换行，规则会越来越多，冲突也越来越多。ESLint 官方已经废弃了一批格式化规则，把这类事交给 formatter。来源：<a href="https://eslint.org/blog/2023/10/deprecating-formatting-rules/">ESLint 废弃格式化规则说明</a>。</p>
<p>Prettier 的文档也明确它和 linter 的边界：Prettier 管格式，linter 管代码质量。两者同时用，需要关掉 linter 里和格式冲突的规则。<code>eslint-config-prettier</code> 就是干这个的。来源：<a href="https://prettier.io/docs/en/">Prettier 文档</a>。</p>
<p>TypeScript 项目可以用 flat config 把推荐规则、类型感知规则、Prettier 兼容配置串起来。下面是一个可用的骨架，实际项目按需删减。</p>
<pre><code class="language-js">// eslint.config.mjs
import js from &quot;@eslint/js&quot;;
import tseslint from &quot;typescript-eslint&quot;;
import eslintConfigPrettier from &quot;eslint-config-prettier&quot;;

export default tseslint.config(
  {
    ignores: [&quot;dist/&quot;, &quot;coverage/&quot;, &quot;node_modules/&quot;]
  },
  js.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname
      }
    },
    rules: {
      &quot;@typescript-eslint/no-floating-promises&quot;: &quot;error&quot;,
      &quot;@typescript-eslint/consistent-type-imports&quot;: [
        &quot;error&quot;,
        { prefer: &quot;type-imports&quot; }
      ],
      &quot;no-console&quot;: [&quot;warn&quot;, { allow: [&quot;warn&quot;, &quot;error&quot;] }]
    }
  },
  eslintConfigPrettier
);
</code></pre>
<pre><code class="language-json">// .prettierrc
{
  &quot;semi&quot;: true,
  &quot;singleQuote&quot;: true,
  &quot;trailingComma&quot;: &quot;all&quot;,
  &quot;printWidth&quot;: 100
}
</code></pre>
<p>规则冲突的排查方法很土但有效：先跑 <code>prettier --check</code>，再跑 <code>eslint .</code>。如果同一行既被要求改又被要求改回去，基本就是职责重叠。把 ESLint 里对应规则关掉，或者把 Prettier 配置调整到团队能接受。不要为了保留某条 ESLint 格式规则去改 Prettier 插件，维护成本高。</p>
<p>TypeScript 的类型感知规则很强，但也会拖慢 lint。大仓库可以分目录配置：应用代码开类型感知，脚本和配置文件用轻量规则。TypeScript ESLint 文档给了 flat config 和类型感知的配置方式，升级前先看迁移说明。来源：<a href="https://typescript-eslint.io/">typescript-eslint 文档</a>。</p>
<h2>六、渐进式落地：新代码严格，旧代码别一次翻修</h2>
<p>旧仓库最怕“一次性全量修复”。几千个文件格式化，PR 巨大，review 没法看， blame 全乱。比较稳的策略是：新代码严格执行，旧代码只约束修改过的部分。SonarQube 的 Clean as You Code 就是这个思路：不要求一次清完历史债务，先把新代码做干净。来源：<a href="https://docs.sonarsource.com/sonarqube/latest/user-guide/clean-as-you-code/">SonarQube Clean as You Code</a>。</p>
<p>落地节奏可以分四步。第一步，工具先以 warning 运行，收集基线。第二步，新目录和新文件开 error。第三步，修改旧文件时顺手修掉该文件的违规。第四步，设置 ratchet：违规总数只能降不能升。ratchet 可以用脚本统计，也可以借助 lint 工具的 baseline 功能。关键不是工具多高级，是团队能看到数字在降。</p>
<p>ESLint 的 <code>--max-warnings</code> 可以防止 warning 增长。CI 里设一个阈值，超过就失败。初期阈值可以宽一点，每周收紧。代码示例：</p>
<pre><code class="language-json">// package.json（节选）
{
  &quot;scripts&quot;: {
    &quot;lint:ci&quot;: &quot;eslint . --max-warnings 120&quot;
  }
}
</code></pre>
<p>Python 团队可以用 Ruff。Ruff 速度快，规则覆盖广，支持 <code>--fix</code> 和配置文件。Ruff 文档里有规则分组和迁移指南，适合从 flake8、isort、pyupgrade 迁过来。来源：<a href="https://docs.astral.sh/ruff/">Ruff 文档</a>。</p>
<p>Go 团队常用 golangci-lint。它把多个 linter 聚合到一个二进制，CI 里跑一次就行。规则多，建议从默认集加少量团队规则开始，不要一次开全部。来源：<a href="https://golangci-lint.run/">golangci-lint 文档</a>。</p>
<p>渐进落地要配合沟通。每次收紧规则，提前一周发公告，给出修复脚本和负责人。CI 红了，报错信息要能直接告诉开发者怎么修。ESLint 的报错通常带规则名和文档链接，团队可以在规范文档里给每条规则加内部说明。报错信息越可行动，绕过工具的动力越小。</p>
<h2>七、例外和豁免要能追踪</h2>
<p>规范一定有例外。业务代码要兼容旧浏览器，测试里要 mock 私有方法，生成代码不能手改。例外不可怕，可怕的是例外没有记录。ESLint 支持行内禁用注释，团队应该要求禁用时写原因。没有原因的 <code>eslint-disable</code> 在评审里直接打回。来源：<a href="https://eslint.org/docs/latest/use/configure/rules#disabling-rules">ESLint 禁用规则文档</a>。</p>
<pre><code class="language-ts">// 这个回调由第三方 SDK 调用，返回值不被使用
// eslint-disable-next-line @typescript-eslint/no-floating-promises -- SDK 回调签名要求 void
thirdPartySdk.onReady(() =&gt; {
  loadUserPreferences();
});
</code></pre>
<p>更重的例外走豁免清单。清单字段：规则 ID、文件或目录、原因、负责人、到期日、关联 issue。豁免不要永久。到期前两周提醒负责人。到期未续期，CI 自动恢复检查。豁免清单本身进仓库，跟规范一起评审。</p>
<p>有些团队用 <code>eslint-disable</code> 注释代替豁免清单，结果注释散落各处，搜索困难。折中方案：行内禁用只允许单行、必须带原因；文件级禁用必须走豁免清单。这样既保留灵活性，又能审计。</p>
<p>例外处理还要区分“规则错了”和“代码特殊”。如果同一条规则被频繁豁免，大概率规则本身有问题，或者规则范围太宽。每月看一次豁免清单，高频规则回到讨论会重新评估。规范不是刻在石头上，工具配置也要跟着改。</p>
<h2>八、评审阶段：机器先跑，人看判断</h2>
<p>自动化跑完，评审者不该再花时间挑格式。Google 的代码评审指南把评审关注点分成设计、功能、复杂度、测试、命名、注释、风格、文档。风格部分如果工具已经覆盖，评审者只处理工具覆盖不了的命名和注释质量问题。来源：<a href="https://google.github.io/engineering-practices/code-review/">Google 工程实践：代码评审</a>。</p>
<p>评审清单可以按风险排序。正确性：边界条件、错误处理、并发、空值。可维护性：模块边界、重复逻辑、命名是否表达意图。测试：新增行为有没有测试，失败路径有没有覆盖。安全：输入校验、权限、日志脱敏。性能：有没有明显 N+1、无界循环、大对象拷贝。格式和 lint 结果放最前面，CI 已经显示，不用重复评论。</p>
<p>评审评论也要有规范。评论分三类：必须改、建议改、提问。必须改的引用规则 ID 或具体风险。建议改的写清取舍。提问的不要用反问句。团队可以在 PR 模板里放一个短清单，提醒作者自查：本地 lint 过了吗，类型检查过了吗，测试加了吗，规范相关变更更新文档了吗。GitHub 的 PR 模板文档支持这种清单。来源：<a href="https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates">GitHub PR 模板文档</a>。</p>
<p>评审者也要克制。自动化能发现的问题，不要重复评论。评审时间有限，优先看设计变更、公共 API、数据迁移、权限逻辑。小改动快速过。规范的作用是让评审者更快进入高价值讨论，不是制造更多检查项。</p>
<h2>九、度量：看趋势，不搞排名</h2>
<p>规范落地需要一点度量，但别搞成 KPI。可以看几个轻量指标：新增违规数、豁免数量、CI 平均时长、review 评论按类型分布、规则变更频率、依赖升级滞后时间。指标用来发现问题，不用来排名个人。DORA 指标关注交付吞吐和稳定性，规范度量可以作为工程效能的一部分参考，但不要硬套。来源：<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 指标指南</a>。</p>
<p>新增违规数按周看趋势。连续上升，说明规则太严或培训没跟上。豁免数量突然上涨，说明某条规则和业务冲突。CI 时长超过十分钟，开发者会开始抱怨，考虑拆分任务或缓存。review 评论里格式类占比下降，说明自动化生效。规则变更频率过高，说明规范不稳定，团队会疲于跟随。</p>
<p>度量数据要公开，但解读要谨慎。某条规则违规多，不一定代码差，可能是规则覆盖了历史代码。某团队豁免多，不一定不守规范，可能是业务场景特殊。数据放周会过一遍，发现问题就改规则或补工具，不要用来指责。</p>
<h2>十、工具链维护：规则也会腐烂</h2>
<p>规范不是写完就结束。语言版本升级、框架升级、lint 工具大版本升级，都会让规则失效或误报。工具链需要 owner。owner 不一定是全职，但要有明确的人负责升级、评估新规则、处理误报。没有 owner 的配置，半年后没人敢动。</p>
<p>依赖升级可以自动化。Renovate 支持分组升级、计划任务、自动合并低风险更新。lint 相关依赖可以单独分组，升级后跑全量 CI，失败再人工看。来源：<a href="https://docs.renovatebot.com/">Renovate 文档</a>。</p>
<p>规则升级要分两步。先升级工具版本，规则行为不变。再逐条启用新规则。两步分开，出问题容易回滚。大版本升级前看迁移指南，比如 ESLint flat config 迁移、typescript-eslint 大版本变更。迁移指南里通常会列 breaking changes 和推荐迁移路径。来源：<a href="https://eslint.org/docs/latest/use/migrate-to-9.0.0">ESLint 迁移指南</a>。</p>
<p>规范文档要跟工具配置一起版本化。每次规则变更，文档、配置、CI 三处一起改。PR 里加一个检查清单：规则 ID 是否新增，文档是否有示例，CI 是否覆盖，豁免是否需要迁移。小团队可以用脚本检查文档里的规则 ID 和配置里的规则名是否对得上。对不上就报警。</p>
<h2>十一、一个 TypeScript 团队的落地案例</h2>
<p>假设一个 20 人 TypeScript 团队，两个前端应用，一个 Node 服务，monorepo。历史代码五年，ESLint 配置三份，Prettier 配置两份，review 里格式争论多，新人配环境要半天。目标：三个月内统一规范，CI 稳定，review 噪音下降。</p>
<p>第一周，收集证据。导出最近 200 条 review 评论，归类。格式类占 38%，错误处理类占 21%，命名类占 15%，测试类占 12%。翻 CI 失败记录，lint 失败占多数。新人问卷提到不知道用哪份 ESLint 配置。结论：先统一格式和 lint 配置，再处理错误处理和测试规范。</p>
<p>第二周，开规范讨论会。定第一版 15 条规则：Prettier 统一格式；ESLint flat config 统一基础规则；TypeScript 严格模式；禁止浮动 Promise；限制 <code>any</code> 新增；统一 import 类型；提交信息用 Conventional Commits；测试文件命名；日志级别；环境变量读取；目录边界；依赖声明；CI 必过项；豁免流程；规则 owner。每条规则写进 Markdown 模板，挂 owner。</p>
<p>第三周，搭工具链。根目录放 <code>.editorconfig</code>、<code>.prettierrc</code>、<code>eslint.config.mjs</code>、<code>commitlint.config.cjs</code>。Husky 加 lint-staged。CI 加 format check、lint、typecheck、test。配置示例：</p>
<pre><code class="language-js">// commitlint.config.cjs
module.exports = {
  extends: [&quot;@commitlint/config-conventional&quot;],
  rules: {
    &quot;scope-enum&quot;: [
      2,
      &quot;always&quot;,
      [&quot;app-web&quot;, &quot;app-admin&quot;, &quot;api&quot;, &quot;ui&quot;, &quot;infra&quot;, &quot;docs&quot;, &quot;deps&quot;]
    ]
  }
};
</code></pre>
<pre><code class="language-bash"># .husky/commit-msg
npx --no -- commitlint --edit &quot;$1&quot;
</code></pre>
<p>第四周，试点。选一个活跃应用，新代码开 error，旧代码 warning。CI 加 <code>--max-warnings</code>，初始阈值按基线设。每周收紧 10%。review 模板加自查清单。新人环境配置写进 README，一条命令跑起来。</p>
<p>第五周，处理例外。建 <code>docs/engineering/lint-exemptions.md</code>。文件级禁用必须登记。行内禁用必须带原因。每周过一遍豁免清单。发现 <code>no-console</code> 在服务端误报多，调整为允许 <code>console.error</code> 和 <code>console.warn</code>，其他环境用 logger。规则调整写进 changelog。</p>
<p>第六周，推广到全仓库。旧代码不强制全量修复。修改旧文件时，lint-staged 只跑暂存文件。CI 全量检查，但 warning 不阻塞。新增目录直接 error。两个月后，格式类 review 评论降到 5% 以下，CI lint 失败次数下降，新人配置时间从半天降到二十分钟。团队没有因此多写文档，规则都落在配置和模板里。</p>
<h2>十二、常见坑</h2>
<p>第一个坑，规则太多。第一版就开几百条，CI 天天红，团队开始批量禁用。规则要按收益排序，先解决高频、高争议、可自动的问题。低频规则放观察列表。</p>
<p>第二个坑，工具打架。ESLint 和 Prettier 管同一件事，开发者改来改去。格式化交给 Prettier，ESLint 关掉冲突规则。TypeScript 项目注意类型感知规则的范围，别让整个仓库都跑重型检查。</p>
<p>第三个坑，CI 太慢。全量 lint 加全量测试加类型检查，二十分钟起步。拆分 job，加缓存，只跑受影响包。monorepo 可以用 Turborepo、Nx 或 pnpm filter。慢反馈会催生绕过行为。</p>
<p>第四个坑，豁免泛滥。到处 <code>eslint-disable</code>，没有原因，没有到期日。行内禁用必须带原因，文件级禁用走清单。每月清理一次。</p>
<p>第五个坑，文档和工具不一致。文档说禁止 <code>any</code>，配置里没开规则。文档说用单引号，Prettier 配置是双引号。规范变更必须三处同步：文档、配置、CI。</p>
<p>第六个坑，只靠人。规范写进 wiki，评审靠记忆，新人靠问。能自动的尽量自动，不能自动的放进评审清单和 PR 模板。人负责判断，机器负责重复检查。</p>
<p>第七个坑，忽略语言生态。前端一套规则，后端一套规则，脚本又一套。按语言和目录覆盖配置，不要一个配置打天下。Python 用 Ruff/Black，Go 用 gofmt/golangci-lint，Java 用 Checkstyle/Spotless。工具选生态里维护活跃的。</p>
<h2>十三、可以直接拿走的清单</h2>
<p>规范讨论会前：收集 review 评论、CI 失败记录、新人问题、事故复盘。给每条候选规则写范围、级别、例子、工具可行性、owner。会议只讨论证据对应的规则。</p>
<p>第一版规范：十到二十条。覆盖格式化、命名、错误处理、日志、测试、依赖、提交信息。每条规则有 ID、正反例、工具映射、例外方式、生效日期。文档和配置同仓库。</p>
<p>自动化四层：EditorConfig 统一基础格式；提交前只跑暂存文件的 formatter 和轻量 lint；CI 跑全量 format check、lint、typecheck、test；仓库侧用 required checks 和 CODEOWNERS 强制。</p>
<p>渐进落地：新代码严格，旧代码按修改范围修。warning 起步，逐步收紧。设 <code>--max-warnings</code> 阈值。每周看趋势，不搞个人排名。</p>
<p>例外管理：行内禁用必须写原因；文件级禁用进豁免清单，有 owner 和到期日。高频豁免回到讨论会评估规则。</p>
<p>维护：工具链有 owner。依赖升级自动化。规则升级分两步：先升工具，再开规则。文档、配置、CI 三处同步。每季度清理一次不再适用的规则。</p>
<p>规范的目标不是让所有人写得一模一样。目标是让重复问题不再占用讨论时间，让评审者把精力放在设计、边界和风险上。讨论阶段把隐性规则摊开，自动化阶段把能机器判断的拿走，剩下的交给人。这套流程不新，难的是克制：规则少一点，反馈快一点，例外有记录，维护有 owner。做到这几点，规范才活得久。</p>