<h1>Monorepo 与 Polyrepo：多仓库管理的取舍</h1>
<p>仓库怎么切，表面看是 Git 目录结构，实际是团队协作方式、发布节奏、权限边界和工具链投入的综合投影。一个团队把所有代码塞进一个仓库，不等于它真的在做 Monorepo；一个团队给每个服务建一个仓库，也不等于它天然拥有自治。真正的问题是：代码变更的频率有多高，发布能不能独立，权限要不要硬隔离，工具链能不能跟上。仓库形态只是这些约束的外化。</p>
<p>Martin Fowler 在讨论 Monorepo 时把它描述为“多个项目放在同一个仓库里”，重点不在目录数量，而在项目之间是否共享同一套版本控制历史与提交边界（<a href="https://martinfowler.com/bliki/Monorepo.html">Martin Fowler 对 Monorepo 的说明</a>）。Atlassian 的 Git 教程也把 monorepo 放进团队协作与工具选择的语境里讨论，而不是简单把它当成“大仓库”的同义词（<a href="https://www.atlassian.com/git/tutorials/monorepos">Atlassian 的 Monorepo 教程</a>）。这两个说法放在一起看，意思很清楚：仓库形态要服务于协作，不是反过来让团队迁就目录。</p>
<h2>先把词说清楚</h2>
<p>Monorepo 不是“所有代码只有一个 package.json”。它可以是多语言、多构建系统、多发布单元。前端应用、后端服务、共享库、基础设施配置、文档站点放在同一个仓库里，只要它们共享同一份 Git 历史，并且通过某种构建图或工作区机制管理依赖，就可以算 Monorepo。Google 那篇著名论文描述的是极端规模下的单一代码仓库，配套的是自研工具链和严格的代码审查文化，不是“把代码 push 到一起”就结束了（<a href="https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/">Google 单一代码仓库论文</a>）。</p>
<p>Polyrepo 也不是“每个文件一个仓库”的极端化。它通常指按服务、按产品、按团队、按发布单元拆成多个仓库。拆分的粒度可以很粗，也可以很细。一个平台团队维护核心 SDK 仓库，业务团队各自维护应用仓库，这也是一种 Polyrepo。很多组织还会在中间加一层 meta repo，用 submodule、脚本或清单文件把多个仓库串起来，形成“逻辑上的多仓库协作”。</p>
<p>多仓库管理真正难的地方，不是 <code>git clone</code> 几次，而是依赖版本怎么对齐、跨仓库改动怎么评审、CI 怎么避免重复跑、权限怎么不靠人肉记忆、发布失败怎么定位。仓库数量只是表象，下面这些机制才是成本大头。</p>
<p>Bazel 文档在讲 monorepo 时强调构建图、目标可见性和增量构建，这些词听起来偏工程，却点中了 Monorepo 的命门：仓库合并之后，必须有工具知道“谁依赖谁”“改这个文件要测哪些目标”（<a href="https://bazel.build/basics/monorepos">Bazel 的 Monorepo 说明</a>）。没有这层能力，大仓库很快会变成大型 <code>npm install</code> 现场。</p>
<h2>这不是二选一</h2>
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
<br>https://ej.iisxzf.cn/现实里的组织很少纯 Monorepo 或纯 Polyrepo。更常见的形态是混合：核心平台、共享组件、协议定义放在一个 Monorepo 里，边缘服务、强合规系统、供应商交付物放在独立仓库里。这样做的理由不玄学。共享组件需要高频联动，放一起改起来快；边缘服务发布节奏独立，拆出去可以减少互相牵制。</p>
<p>Nx 的 mental model 文档把项目、任务、依赖图和缓存拆开讲，背后其实在表达一件事：Monorepo 的收益来自“知道变更影响范围”，不是来自“大家在一个仓库里工作”（<a href="https://nx.dev/concepts/mental-model">Nx 的 mental model 文档</a>）。同样，Turborepo 文档反复讲任务管线和远程缓存，也是在补 Monorepo 最容易被低估的工程债（<a href="https://turborepo.com/docs">Turborepo 文档</a>）。仓库合并只是第一步，后面是构建系统、缓存、任务编排、权限和发布流程的长期维护。</p>
<p>我不建议把“选 Monorepo 还是 Polyrepo”问成一次性的战略问题。更实用的问法是：未来半年，哪些项目会频繁一起改？哪些项目必须独立发布？哪些代码需要硬权限隔离？团队有没有人愿意维护构建平台？这几个答案往往指向混合方案，而不是非黑即白。</p>
<h2>Monorepo 的真实收益</h2>
<p>Monorepo 最直接的收益是原子变更。一个共享库改了函数签名，调用方可以在同一个提交里一起改，CI 能一次性验证。Polyrepo 里，这类改动会变成一串 PR：先改库、发版、升级依赖、再改调用方。中间任何一步卡住，主分支就可能短暂不可用。原子变更不是语法糖，它减少了跨仓库协调的时间窗口。</p>
<p>第二个收益是代码复用和一致性。共享组件、工具函数、配置、类型定义放在同一个仓库里，复用路径短，版本漂移少。团队更容易统一 lint、格式化、测试框架、构建脚本。Polyrepo 里每个仓库都能自由选择工具，短期很爽，长期会出现“同一个组织里五套构建脚本、三种测试姿势、四种发布流程”的局面。统一不是目的，降低认知负担才是。</p>
<p>第三个收益是跨项目重构。重命名一个内部 API、拆一个包、调整目录结构，在 Monorepo 里可以借助 IDE 和构建图做全局搜索与替换。Polyrepo 里，你得先确认哪些仓库还在用、哪些版本还在维护、哪些下游团队没空配合。跨仓库重构最难的不是改代码，是找到所有该改的地方，并让相关团队在同一时间窗口里行动。</p>
<p>Google 的论文之所以被反复引用，不只是因为仓库大，而是因为它展示了单一仓库配合代码搜索、构建系统、代码审查和发布工具之后，能支撑极大规模的协作（<a href="https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/">Google 单一代码仓库论文</a>）。这里的因果关系要看清：不是“大仓库导致高效”，而是“大仓库 + 强工具链 + 强治理”共同起作用。少了后两者，大仓库只会放大混乱。</p>
<p>Monorepo 还适合做“受影响范围”计算。CI 不必每次跑全量测试，构建系统可以根据依赖图只跑被改动目标影响到的任务。Nx、Turborepo、Bazel 都在解决这件事（<a href="https://nx.dev/concepts/mental-model">Nx 文档</a>、<a href="https://turborepo.com/docs">Turborepo 文档</a>、<a href="https://bazel.build/basics/monorepos">Bazel 文档</a>）。这件事做成了，Monorepo 的 CI 成本可以接近多仓库；做不成，每次提交都像全量回归，团队很快会回到“拆仓库保平安”的老路。</p>
<h2>Monorepo 的账单</h2>
<p>Monorepo 第一个账单是仓库体积和本地开发体验。代码全在一个仓库里，clone、checkout、IDE 索引都会变重。Git 的部分克隆、稀疏检出能缓解一部分问题，但它们不是免费午餐，团队需要培训，脚本需要适配，CI 也要区分“完整仓库”和“最小工作集”。如果团队还在用“全量 clone + 全量 install + 全量 build”的老习惯，Monorepo 会迅速变成开发机杀手。</p>
<p>第二个账单是构建和 CI 复杂度。大仓库需要增量构建、远程缓存、任务编排、受影响项目检测、并行执行。Turborepo 的远程缓存和 Nx 的任务图能帮忙，但前提是团队愿意把构建配置当代码维护（<a href="https://turborepo.com/docs/core-concepts/remote-caching">Turborepo 缓存文档</a>、<a href="https://nx.dev/concepts/mental-model">Nx mental model</a>）。没有平台投入，Monorepo 的 CI 时间会随着项目数量线性上涨，最后大家开始用“只跑自己目录”的土办法绕过问题，跨项目问题就被漏掉了。</p>
<p>第三个账单是所有权和权限。一个仓库不等于所有人对所有人有写权限。GitHub 的 CODEOWNERS 可以让不同目录有不同评审人，但它不是强安全边界，更多是流程约束（<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub CODEOWNERS 文档</a>）。涉及支付、隐私、密钥、生产配置的代码，单靠目录隔离往往不够。仓库拆分有时是合规要求，不是技术偏好。</p>
<p>第四个账单是耦合。Monorepo 让跨项目修改变容易，也让随意跨项目引用变容易。今天 A 项目直接 import B 项目的内部文件，明天 B 改目录，A 就炸。没有可见性规则、没有公共 API 边界、没有 lint 约束，Monorepo 会从“复用方便”滑向“处处隐式依赖”。构建工具能画依赖图，但画不出组织意图。团队需要明确哪些包是公共的、哪些是内部的、哪些不允许跨层引用。</p>
<p>第五个账单是评审负担。原子变更很方便，但一个提交里同时改十个项目，评审人会疯。Monorepo 需要更细的变更说明、更清晰的提交拆分、更可靠的自动化检查。代码审查不是形式，它是大仓库里防止局部改动引发全局事故的最后一道人工闸门。</p>
<h2>Polyrepo 的真实收益</h2>
<p>Polyrepo 最明显的收益是边界清晰。一个服务一个仓库，负责人、发布流程、CI 配置、权限都跟着仓库走。新同学进来，先看自己团队的仓库，认知负担小。团队可以选自己的语言、框架、部署方式，不必等平台团队统一。组织规模大、业务差异大时，这种自治很值钱。</p>
<p>第二个收益是故障隔离和发布独立。一个仓库的 CI 挂了，不至于阻塞全公司；一个服务的依赖升级失败，不至于影响另一个产品线。发布节奏可以按业务需要走，不用跟大仓库的全局发布列车绑定。对强监管业务、外包交付、供应商组件，独立仓库还能提供更清楚的审计边界。</p>
<p>第三个收益是权限和合规。仓库级权限比目录级权限更容易解释，也更容易审计。哪些人能读、哪些人能写、哪些人能改 CI 密钥，边界清楚。金融、医疗、政企项目里，这种硬边界有时比开发效率优先。</p>
<p>第四个收益是工具选择自由。小团队可以用最简单的 GitHub Actions，不必先搭一套 Monorepo 构建平台。Polyrepo 的上手成本低，仓库模板一复制，CI 一配，就能跑。对早期产品、实验性项目、临时工具，这种轻量很实际。</p>
<p>SemVer 在 Polyrepo 里也更自然。每个包独立版本，下游按需升级，破坏性变更通过主版本号表达（<a href="https://semver.org/">Semantic Versioning 规范</a>）。Monorepo 也能做独立版本，但需要 Changesets 这类工具管理内部依赖和发布说明（<a href="https://github.com/changesets/changesets">Changesets 文档</a>）。Polyrepo 把版本问题分散到各个仓库，Monorepo 把版本问题集中到发布工具。两种方式都有代价，只是代价出现的位置不同。</p>
<h2>Polyrepo 的账单</h2>
<p>Polyrepo 第一个账单是依赖漂移。十个服务用同一个内部库，可能装着五个版本。有人升了，有人没升，有人改了 fork。线上问题排查时，先要确认每个服务实际跑的版本。依赖机器人能提醒升级，但提醒不等于升级，升级不等于验证。跨仓库的版本矩阵会慢慢变成一张没人敢动的网。</p>
<p>第二个账单是跨仓库改动。一个公共 API 要改，得先改库仓库、发版、等下游升级、再删旧接口。中间涉及多个团队、多个 PR、多个发布时间。紧急修复时，这种链条很要命。很多团队最后会写脚本批量提 PR，或者搞一个 meta repo 做协调。脚本能省事，但协调责任还在人身上。</p>
<p>第三个账单是工具链重复。每个仓库都有一份 CI 配置、一份 lint 配置、一份发布脚本。复制粘贴开始时很爽，半年后修一个安全漏洞要改二十个仓库。GitHub Actions 的 reusable workflow 能缓解，但它要求组织层面有规范。没有规范，Polyrepo 会变成“每个仓库一个小王国”。</p>
<p>第四个账单是代码搜索和影响分析。跨仓库搜索依赖平台能力。GitHub 代码搜索能查组织内代码，但依赖关系、构建图、运行时影响不会自动出现。一个库改了，哪些服务受影响，往往靠人问、靠文档、靠扫依赖文件。Monorepo 里构建图能回答的问题，Polyrepo 里常常要另建系统。</p>
<p>第五个账单是 submodule 和 meta repo 的复杂度。Git submodule 能把多个仓库固定到某个提交，但它对新手不友好，更新、冲突、CI 检出都容易踩坑（<a href="https://git-scm.com/book/en/v2/Git-Tools-Submodules">Git submodule 文档</a>）。meta repo 用脚本串仓库，灵活，却缺少统一的事务边界。跨仓库提交不是原子的，回滚也不是原子的。用之前要想清楚：这些复杂度换来的自治，值不值。</p>
<h2>决策维度：别只看团队人数</h2>
<p>团队人数是维度，但不是唯一维度。五个人的团队也可能因为合规必须拆仓库；五百人的组织也可能因为共享组件太多而选择 Monorepo。更可靠的判断方式是看变更耦合度：两个项目是否经常在同一个需求里一起改？如果答案是“每周都有”，放同一个仓库会减少协调成本；如果答案是“半年一次”，拆开更清爽。</p>
<p>发布节奏是第二个维度。两个项目是否必须同时发布？如果共享同一套版本号、同一套上线窗口，Monorepo 的原子发布更顺手。如果一个是周更的 Web 应用，一个是月更的移动 SDK，独立仓库和独立版本更自然。发布节奏差异越大，Monorepo 越需要独立版本工具，否则会被全局版本号拖死。</p>
<p>权限和合规是第三个维度。代码是否需要硬隔离？是否有外部人员参与？是否有不同级别的密钥和审计要求？这些问题的答案往往比“开发爽不爽”更有决定性。仓库边界是权限边界的一种实现方式，但不是唯一方式。目录权限、分支保护、CODEOWNERS、CI 密钥隔离也能做，只是解释成本和审计成本不同。</p>
<p>工具链投入是第四个维度。团队有没有平台工程师？愿不愿意维护构建图、远程缓存、受影响项目检测、发布流水线？Monorepo 的收益不是白来的，它需要持续投入。没有平台能力，Monorepo 会变成“大仓库 + 全量 CI + 人肉协调”；有平台能力，它才可能变成“原子变更 + 增量构建 + 统一治理”。</p>
<p>组织拓扑是第五个维度。Conway 定律说系统结构会反映组织沟通结构（<a href="https://martinfowler.com/bliki/ConwaysLaw.html">Martin Fowler 对 Conway 定律的说明</a>）。仓库结构也一样。团队边界清楚、服务边界稳定，Polyrepo 更顺；平台团队强、共享组件多、跨团队协作频繁，Monorepo 更容易形成合力。仓库拆分如果逆着组织沟通走，最后会被各种同步会议和临时脚本拉回原点。</p>
<h2>代码示例：两套骨架</h2>
<p>先看一个典型的 Monorepo 骨架。目录不需要花哨，关键是把应用、共享包、工具配置分开，让构建系统能识别项目边界。</p>
<pre><code class="language-text">monorepo/
  apps/
    web/
      package.json
    admin/
      package.json
  packages/
    ui/
      package.json
    config/
      package.json
  pnpm-workspace.yaml
  turbo.json
  package.json
</code></pre>
<p>pnpm workspace 用一份 YAML 声明工作区范围，安装依赖时可以把内部包链接起来（<a href="https://pnpm.io/workspaces">pnpm workspace 文档</a>）。这比每个包手动 <code>npm link</code> 可靠得多。</p>
<pre><code class="language-yaml"># pnpm-workspace.yaml
packages:
  - &quot;apps/*&quot;
  - &quot;packages/*&quot;
</code></pre>
<p>根 <code>package.json</code> 负责统一脚本入口。注意，不是把所有依赖都堆到根目录。应用依赖放应用，共享依赖放包，根目录只放工具链和任务编排。</p>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;acme-monorepo&quot;,
  &quot;private&quot;: true,
  &quot;packageManager&quot;: &quot;pnpm@9.12.0&quot;,
  &quot;scripts&quot;: {
    &quot;build&quot;: &quot;turbo run build&quot;,
    &quot;test&quot;: &quot;turbo run test&quot;,
    &quot;lint&quot;: &quot;turbo run lint&quot;,
    &quot;dev:web&quot;: &quot;pnpm --filter @acme/web dev&quot;
  },
  &quot;devDependencies&quot;: {
    &quot;turbo&quot;: &quot;^2.0.0&quot;,
    &quot;typescript&quot;: &quot;^5.6.0&quot;
  }
}
</code></pre>
<p>Turborepo 的任务配置把构建、测试、lint 串成管线，并声明任务依赖。远程缓存打开后，CI 和本地可以复用构建产物（<a href="https://turborepo.com/docs/reference/configuration">Turborepo 配置文档</a>）。</p>
<pre><code class="language-json">{
  &quot;$schema&quot;: &quot;https://turbo.build/schema.json&quot;,
  &quot;tasks&quot;: {
    &quot;build&quot;: {
      &quot;dependsOn&quot;: [&quot;^build&quot;],
      &quot;outputs&quot;: [&quot;dist/&quot;]
    },
    &quot;test&quot;: {
      &quot;dependsOn&quot;: [&quot;build&quot;],
      &quot;outputs&quot;: [&quot;coverage/&quot;]
    },
    &quot;lint&quot;: {
      &quot;outputs&quot;: []
    }
  }
}
</code></pre>
<p>CI 里不要无脑全量跑。GitHub Actions 可以用路径过滤先缩小范围，再交给 Turborepo 做更细的受影响任务计算（<a href="https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onpushpull_requestpull_request_targetpathspaths-ignore">GitHub Actions 路径过滤文档</a>）。路径过滤不是万能的，但它能挡住大量无关提交。</p>
<pre><code class="language-yaml">name: ci

on:
  pull_request:
    paths:
      - &quot;apps/web/&quot;
      - &quot;packages/ui/&quot;
      - &quot;packages/config/&quot;
      - &quot;pnpm-workspace.yaml&quot;
      - &quot;turbo.json&quot;

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: pnpm/action-setup@v4
        with:
          version: 9
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run test --filter=...[origin/main]
</code></pre>
<p>CODEOWNERS 把目录和评审人绑定，适合 Monorepo 的所有权治理。它不替代权限系统，但能让 PR 自动找到该看的人（<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub CODEOWNERS 文档</a>）。</p>
<pre><code class="language-text"># .github/CODEOWNERS
/apps/web/        @acme/web-team
/apps/admin/      @acme/admin-team
/packages/ui/     @acme/design-system
/packages/config/ @acme/platform
</code></pre>
<p>如果仓库里有多语言或更复杂的构建图，Bazel 这类工具会把依赖和可见性写成 BUILD 文件。下面只是一个示意，真实项目会复杂得多（<a href="https://bazel.build/concepts/build-files">Bazel BUILD 文档</a>）。</p>
<pre><code class="language-python"># packages/ui/BUILD
ts_library(
    name = &quot;ui&quot;,
    srcs = glob([&quot;src//*.ts&quot;]),
    visibility = [&quot;//visibility:public&quot;],
)
</code></pre>
<p>发布独立包时，Changesets 适合管理版本号和变更说明。它能把“这次改了哪个包、应该升什么版本、要不要发版”变成 PR 里可评审的文件（<a href="https://github.com/changesets/changesets">Changesets 文档</a>）。</p>
<pre><code class="language-json">{
  &quot;$schema&quot;: &quot;https://unpkg.com/@changesets/config@3.0.0/schema.json&quot;,
  &quot;changelog&quot;: &quot;@changesets/cli/changelog&quot;,
  &quot;commit&quot;: false,
  &quot;linked&quot;: [],
  &quot;access&quot;: &quot;restricted&quot;,
  &quot;baseBranch&quot;: &quot;main&quot;,
  &quot;updateInternalDependencies&quot;: &quot;patch&quot;,
  &quot;ignore&quot;: []
}
</code></pre>
<p>再看 Polyrepo 的常见骨架。一个 meta repo 用 submodule 固定各仓库提交，适合需要“统一检出”的场景。代价是更新和冲突处理更麻烦，CI 也要记得初始化子模块（<a href="https://git-scm.com/book/en/v2/Git-Tools-Submodules">Git submodule 文档</a>）。</p>
<pre><code class="language-bash"># 初始化 meta repo
git init acme-platform
cd acme-platform

# 添加子模块
git submodule add git@github.com:acme/web.git apps/web
git submodule add git@github.com:acme/admin.git apps/admin
git submodule add git@github.com:acme/ui.git packages/ui

# 新环境检出
git clone --recurse-submodules git@github.com:acme/acme-platform.git
</code></pre>
<p>更新子模块时，不要直接在每个仓库里 <code>git pull</code> 然后忘记提交指针。更稳的做法是写脚本统一更新、运行集成测试、再提交 meta repo 的指针变更。</p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

git submodule update --remote --merge
pnpm install --frozen-lockfile
pnpm test
git add .
git commit -m &quot;chore: bump platform submodules&quot;
</code></pre>
<p>Polyrepo 的发布流程通常按仓库独立跑。下面是一个简化版 GitHub Actions 发布工作流，用 tag 触发，发布前跑测试，发布后上传制品。</p>
<pre><code class="language-yaml">name: release

on:
  push:
    tags:
      - &quot;v*&quot;

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 9
      - run: pnpm install --frozen-lockfile
      - run: pnpm test
      - run: pnpm build
      - run: pnpm publish --access restricted --no-git-checks
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
</code></pre>
<p>这些示例不是模板答案。Monorepo 的骨架可以很简单，难的是后面持续维护依赖图、缓存、权限和发布；Polyrepo 的骨架也很简单，难的是跨仓库版本对齐、集成测试和变更协调。代码只是把选择落地，治理才是长期成本。</p>
<h2>版本与发布：集中和分散各有坑</h2>
<p>Monorepo 里最常见的选择是“固定版本”还是“独立版本”。固定版本让所有包共享同一个版本号，发布简单，升级一致，但一个包的小改动会让所有包一起升版本。独立版本让每个包按需发布，下游按 SemVer 消费，但内部依赖关系需要工具管理。Changesets 这类工具的价值就在这里：它把版本决策写进 PR，让发布变成可审查的流程（<a href="https://github.com/changesets/changesets">Changesets 文档</a>）。</p>
<p>Polyrepo 里，SemVer 是默认语言。主版本破坏兼容，次版本加功能，补丁修 bug（<a href="https://semver.org/">Semantic Versioning 规范</a>）。问题在于，内部库的 SemVer 往往靠自觉。下游不升级，主版本号再规范也没用。依赖机器人能提 PR，但跨仓库的集成测试如果缺失，升级 PR 只能靠“CI 绿了”判断，风险不小。</p>
<p>发布频率差异会放大仓库形态的影响。Monorepo 适合“多个包需要一起发”的场景，比如设计系统、前端应用、类型定义同步更新。Polyrepo 适合“每个服务独立发”的场景，比如微服务、移动端 SDK、插件生态。混合场景下，可以把需要同步发布的包放 Monorepo，把独立服务放 Polyrepo。仓库边界不必跟组织架构完全重合，但要有清楚的发布责任。</p>
<h2>CI、权限与安全：仓库不是唯一答案</h2>
<p>Monorepo 的 CI 优化核心是“只跑该跑的”。受影响项目检测、远程缓存、并行任务、合并队列，都是围绕这个目标。Turborepo 的缓存和 Nx 的任务图能显著降低重复计算，但前提是任务输入输出声明清楚（<a href="https://turborepo.com/docs/core-concepts/remote-caching">Turborepo 缓存文档</a>、<a href="https://nx.dev/concepts/mental-model">Nx mental model</a>）。输入声明错了，缓存会骗人；输出声明错了，下游会拿到旧产物。缓存不是装完就完事，它需要和构建配置一起维护。</p>
<p>Polyrepo 的 CI 优化核心是“复用和编排”。每个仓库的 CI 可以独立跑，但组织层面要有 reusable workflow、统一的依赖缓存、统一的发布模板。跨仓库集成测试需要单独的流水线或环境。发布顺序需要清单或编排工具。Polyrepo 的 CI 看起来简单，规模上来后，协调成本会转移到平台团队。</p>
<p>权限方面，Monorepo 容易给人“一个仓库，大家都能看”的错觉。实际需要分支保护、CODEOWNERS、环境密钥隔离、CI 权限最小化。CODEOWNERS 能解决评审路由，不解决硬隔离（<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub CODEOWNERS 文档</a>）。真正的敏感代码，仓库拆分仍然是最容易解释的边界。</p>
<p>Polyrepo 的权限边界更直观，但也不是自动安全。每个仓库的 CI 密钥、部署权限、依赖供应链都要单独治理。仓库越多，遗漏的概率越高。安全团队通常更喜欢少而清晰的边界，而不是多而分散的例外。仓库形态要和权限模型一起设计，别等出事再补。</p>
<h2>迁移：别搞大爆炸</h2>
<p>从 Polyrepo 迁到 Monorepo，第一步不是合并仓库，而是统一工具链。先把包管理器、lint、测试、构建脚本、CI 模板统一，再考虑合并。否则，你只是把多个仓库的混乱搬进一个大仓库。合并历史可以用 <code>git filter-repo</code> 这类工具保留提交记录，但目录调整、依赖重写、CI 迁移的工作量往往比 Git 操作大得多。</p>
<p>从 Monorepo 拆到 Polyrepo，第一步也不是 <code>git filter-repo</code>，而是确认边界。哪些包独立发布？哪些权限需要隔离？哪些团队要独立 CI？边界清楚后再拆，能减少“拆完还要频繁跨仓库改”的痛苦。拆分后要补跨仓库集成测试和版本对齐机制，否则只是把 Monorepo 的耦合变成 Polyrepo 的漂移。</p>
<p>迁移要有灰度。可以先让新项目进新形态，老项目暂不迁；也可以先做只读镜像，观察工具链和 CI 表现；还可以先合并共享库，应用仓库暂时不动。大爆炸迁移看起来果断，实际风险高。仓库迁移影响所有开发者的日常操作，培训、脚本、IDE 配置、CI 密钥都要跟着改。没有回滚方案的迁移，不是迁移，是赌博。</p>
<h2>常见反模式</h2>
<p>Monorepo 反模式之一：把仓库当垃圾桶。什么代码都往里放，没有所有权，没有可见性规则，没有构建图。结果是 clone 巨大、CI 全量跑、评审找不到人、依赖关系一团乱。Monorepo 需要边界，只是边界从仓库级变成了目录级、包级、目标级。</p>
<p>Monorepo 反模式之二：每个团队拉自己的长期分支。大仓库里再搞分支隔离，等于把 Polyrepo 的协调问题搬回来，还失去了原子变更的收益。Monorepo 更适合主干开发、短分支、频繁集成。分支策略要跟仓库形态匹配，不能一边享受单一历史，一边用多仓库思维管理分支。</p>
<p>Polyrepo 反模式之一：每个仓库一套工具。短期自治，长期重复。修一个安全漏洞要改二十个 CI 文件，新人要学五套发布流程。Polyrepo 需要组织级模板和 reusable workflow，否则自治会变成碎片化。</p>
<p>Polyrepo 反模式之二：用 submodule 代替依赖管理。submodule 适合固定外部仓库提交，不适合替代包管理器。把内部库全做成 submodule，更新、冲突、CI 检出都会变复杂（<a href="https://git-scm.com/book/en/v2/Git-Tools-Submodules">Git submodule 文档</a>）。依赖管理该用包管理器就用包管理器，该用构建图就用构建图。</p>
<h2>结论</h2>
<p>Monorepo 和 Polyrepo 都不是免费的。Monorepo 用集中换原子变更和一致性，代价是工具链、构建、权限和评审治理。Polyrepo 用分散换自治和隔离，代价是依赖漂移、跨仓库协调和工具重复。选择的关键不是“哪种更先进”，而是“哪种成本结构更匹配当前团队”。</p>
<p>我的建议很实际：先画变更耦合图，再看发布节奏，再看权限硬边界，最后看平台投入。共享频繁、发布联动、平台能力强的团队，可以认真考虑 Monorepo；边界清楚、发布独立、合规要求强的团队，Polyrepo 更稳。大多数组织最终会走向混合：核心共享层集中，边缘服务分散，中间用清单、模板和自动化补协调。</p>
<p>仓库形态会随着组织变化。今天合适的拆分，明天可能变成障碍。每隔一段时间重新评估：跨仓库改动是不是变多了？CI 是不是越来越慢？权限例外是不是越来越多？这些信号比“别人家公司用什么”更有用。仓库管理没有终极答案，只有持续校准的取舍。</p>