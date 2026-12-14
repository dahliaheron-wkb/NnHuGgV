<h1>语义化版本管理：SemVer 的正确打开方式</h1>
<p>版本号经常被当成发布仪式的一部分。改完代码，顺手把 <code>1.4.2</code> 改成 <code>1.4.3</code>，提交，发版。用户那边看到升级提示，点一下，构建失败。问题不在工具，问题在版本号没有表达清楚兼容性。</p>
<p>SemVer 想解决的就是这件事。它用一段可比较的字符串，告诉消费者：这次升级会不会弄坏你的代码。规范写得很短，落地很麻烦。麻烦的地方不在 <code>MAJOR.MINOR.PATCH</code> 这三个单词，而在“什么算公开 API”“什么算不兼容”“预发布怎么排序”“依赖范围怎么写”。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>这篇文章按工程实践拆 SemVer。先看规范硬规则，再看判定边界，最后落到发布流程、依赖范围、自动化脚本和团队清单。代码示例会给出 JavaScript、Go、Rust、Python 的片段。版本号不是写给发布者自己看的，是写给下游依赖者看的。</p>
<h2>版本号是契约，不是计数器</h2>
<p>一个库发布 <code>1.4.2</code>。下游项目在 <code>package.json</code> 里写 <code>&quot;lib&quot;: &quot;^1.4.0&quot;</code>。这个范围的含义是：允许安装 <code>1.x</code> 中不低于 <code>1.4.0</code> 的版本。发布者如果把不兼容改动塞进 <code>1.5.0</code>，下游的锁文件一更新，构建就可能断。版本号没有说谎，是发布者让版本号说了谎。</p>
<p>SemVer 把版本号定义为兼容性声明。主版本递增表示不兼容的公开 API 变化。次版本递增表示向后兼容的功能增加。补丁版本递增表示向后兼容的问题修复。规范还允许预发布和构建元数据附加在版本号后面。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>版本号不是项目热度。<code>2.0.0</code> 不代表“两周年”。<code>0.9.0</code> 也不代表“快发布了”。版本号只回答一个问题：从上一个版本升级过来，消费者要付出什么代价。</p>
<p>很多团队把版本号交给发布同学手动改。发布同学看了一堆 commit，挑一个看起来顺眼的数字。这个流程迟早出错。正确做法是把变更分类纳入代码评审。每个 PR 回答：它改了公开 API 吗？它新增了能力吗？它只修了 bug 吗？版本号由分类结果推导，不由发布日期推导。</p>
<br>https://rm.ijxzvm.cn/
<br>https://rm.axznbh.cn/
<br>https://rm.xzruck.cn/
<br>https://rm.oxzdpn.cn/
<br>https://rm.iisxzf.cn/
<br>https://vc.ijxzvm.cn/
<br>https://vc.axznbh.cn/
<br>https://vc.xzruck.cn/
<br>https://vc.oxzdpn.cn/
<br>https://vc.iisxzf.cn/
<br>https://zs.ijxzvm.cn/
<br>https://zs.axznbh.cn/
<br>https://zs.xzruck.cn/
<br>https://zs.oxzdpn.cn/
<br>https://zs.iisxzf.cn/
<br>https://di.ijxzvm.cn/
<br>https://di.axznbh.cn/
<br>https://di.xzruck.cn/
<br>https://di.oxzdpn.cn/
<br>https://di.iisxzf.cn/
<br>https://hy.ijxzvm.cn/
<br>https://hy.axznbh.cn/
<br>https://hy.xzruck.cn/
<br>https://hy.oxzdpn.cn/
<br>https://hy.iisxzf.cn/
<br>https://lo.ijxzvm.cn/
<br>https://lo.axznbh.cn/
<br>https://lo.xzruck.cn/
<br>https://lo.oxzdpn.cn/
<br>https://lo.iisxzf.cn/
<br>https://pe.ijxzvm.cn/
<br>https://pe.axznbh.cn/
<br>https://pe.xzruck.cn/
<br>https://pe.oxzdpn.cn/
<br>https://pe.iisxzf.cn/
<br>https://tu.ijxzvm.cn/
<br>https://tu.axznbh.cn/
<br>https://tu.xzruck.cn/
<br>https://tu.oxzdpn.cn/
<br>https://tu.iisxzf.cn/
<br>https://xk.ijxzvm.cn/
<br>https://xk.axznbh.cn/
<br>https://xk.xzruck.cn/
<br>https://xk.oxzdpn.cn/
<br>https://xk.iisxzf.cn/
<br>https://ba.ijxzvm.cn/
<br>https://ba.axznbh.cn/
<br>https://ba.xzruck.cn/
<br>https://ba.oxzdpn.cn/
<br>https://ba.iisxzf.cn/
<br>https://fq.ijxzvm.cn/
<br>https://fq.axznbh.cn/
<br>https://fq.xzruck.cn/
<br>https://fq.oxzdpn.cn/
<br>https://fq.iisxzf.cn/
<br>https://jg.ijxzvm.cn/
<br>https://jg.axznbh.cn/
<br>https://jg.xzruck.cn/
<br>https://jg.oxzdpn.cn/
<br>https://jg.iisxzf.cn/
<br>https://nw.ijxzvm.cn/
<br>https://nw.axznbh.cn/
<br>https://nw.xzruck.cn/
<br>https://nw.oxzdpn.cn/
<br>https://nw.iisxzf.cn/
<br>https://lw.ijxzvm.cn/
<br>https://lw.axznbh.cn/
<br>https://lw.xzruck.cn/
<br>https://lw.oxzdpn.cn/
<br>https://lw.iisxzf.cn/
<br>https://pm.ijxzvm.cn/
<br>https://pm.axznbh.cn/
<br>https://pm.xzruck.cn/
<br>https://pm.oxzdpn.cn/
<br>https://pm.iisxzf.cn/
<br>https://tc.ijxzvm.cn/
<br>https://tc.axznbh.cn/
<br>https://tc.xzruck.cn/
<br>https://tc.oxzdpn.cn/
<br>https://tc.iisxzf.cn/
<br>https://xs.ijxzvm.cn/
<br>https://xs.axznbh.cn/
<br>https://xs.xzruck.cn/
<br>https://xs.oxzdpn.cn/
<br>https://xs.iisxzf.cn/
<br>https://bi.ijxzvm.cn/
<br>https://bi.axznbh.cn/
<br>https://bi.xzruck.cn/
<br>https://bi.oxzdpn.cn/
<br>https://bi.iisxzf.cn/
<br>https://xy.ijxzvm.cn/
<br>https://xy.axznbh.cn/
<br>https://xy.xzruck.cn/
<br>https://xy.oxzdpn.cn/
<br>https://xy.iisxzf.cn/
<br>https://bo.ijxzvm.cn/
<br>https://bo.axznbh.cn/
<br>https://bo.xzruck.cn/
<br>https://bo.oxzdpn.cn/
<br>https://bo.iisxzf.cn/
<br>https://fe.ijxzvm.cn/
<br>https://fe.axznbh.cn/
<br>https://fe.xzruck.cn/
<br>https://fe.oxzdpn.cn/
<br>https://fe.iisxzf.cn/
<br>https://ju.ijxzvm.cn/
<br>https://ju.axznbh.cn/
<br>https://ju.xzruck.cn/
<br>https://ju.oxzdpn.cn/
<br>https://ju.iisxzf.cn/
<br>https://nk.ijxzvm.cn/
<br>https://nk.axznbh.cn/
<br>https://nk.xzruck.cn/
<br>https://nk.oxzdpn.cn/
<br>https://nk.iisxzf.cn/
<br>https://rb.ijxzvm.cn/
<br>https://rb.axznbh.cn/
<br>https://rb.xzruck.cn/
<br>https://rb.oxzdpn.cn/
<br>https://rb.iisxzf.cn/
<br>https://vr.ijxzvm.cn/
<br>https://vr.axznbh.cn/
<br>https://vr.xzruck.cn/
<br>https://vr.oxzdpn.cn/
<br>https://vr.iisxzf.cn/
<br>https://zh.ijxzvm.cn/
<br>https://zh.axznbh.cn/
<br>https://zh.xzruck.cn/
<br>https://zh.oxzdpn.cn/
<br>https://zh.iisxzf.cn/
<br>https://dx.ijxzvm.cn/
<br>https://dx.axznbh.cn/
<br>https://dx.xzruck.cn/
<br>https://dx.oxzdpn.cn/
<br>https://dx.iisxzf.cn/
<br>https://hn.ijxzvm.cn/
<br>https://hn.axznbh.cn/
<br>https://hn.xzruck.cn/
<br>https://hn.oxzdpn.cn/
<br>https://hn.iisxzf.cn/
<br>https://ld.ijxzvm.cn/
<br>https://ld.axznbh.cn/
<br>https://ld.xzruck.cn/
<br>https://ld.oxzdpn.cn/
<br>https://ld.iisxzf.cn/
<br>https://pt.ijxzvm.cn/
<br>https://pt.axznbh.cn/
<br>https://pt.xzruck.cn/
<br>https://pt.oxzdpn.cn/
<br>https://pt.iisxzf.cn/
<br>https://tj.ijxzvm.cn/
<br>https://tj.axznbh.cn/
<br>https://tj.xzruck.cn/
<br>https://tj.oxzdpn.cn/
<br>https://tj.iisxzf.cn/
<br>https://xz.ijxzvm.cn/
<br>https://xz.axznbh.cn/
<br>https://xz.xzruck.cn/
<br>https://xz.oxzdpn.cn/
<br>https://xz.iisxzf.cn/
<br>https://bp.ijxzvm.cn/
<br>https://bp.axznbh.cn/
<br>https://bp.xzruck.cn/
<br>https://bp.oxzdpn.cn/
<br>https://bp.iisxzf.cn/
<br>https://ff.ijxzvm.cn/
<br>https://ff.axznbh.cn/
<br>https://ff.xzruck.cn/
<br>https://ff.oxzdpn.cn/
<br>https://ff.iisxzf.cn/
<br>https://jv.ijxzvm.cn/
<br>https://jv.axznbh.cn/
<br>https://jv.xzruck.cn/
<br>https://jv.oxzdpn.cn/
<br>https://jv.iisxzf.cn/
<br>https://nl.ijxzvm.cn/
<br>https://nl.axznbh.cn/
<br>https://nl.xzruck.cn/
<br>https://nl.oxzdpn.cn/
<br>https://nl.iisxzf.cn/
<br>https://rj.ijxzvm.cn/
<br>https://rj.axznbh.cn/
<br>https://rj.xzruck.cn/
<br>https://rj.oxzdpn.cn/
<br>https://rj.iisxzf.cn/
<br>https://vz.ijxzvm.cn/
<br>https://vz.axznbh.cn/
<br>https://vz.xzruck.cn/
<br>https://vz.oxzdpn.cn/
<br>https://vz.iisxzf.cn/
<br>https://zp.ijxzvm.cn/
<br>https://zp.axznbh.cn/
<br>https://zp.xzruck.cn/
<br>https://zp.oxzdpn.cn/
<br>https://zp.iisxzf.cn/
<br>https://dg.ijxzvm.cn/
<br>https://dg.axznbh.cn/
<br>https://dg.xzruck.cn/
<br>https://dg.oxzdpn.cn/
<br>https://dg.iisxzf.cn/<h2>规范里的硬规则先背下来</h2>
<p>SemVer 版本字符串的基本形式是 <code>MAJOR.MINOR.PATCH</code>。主版本、次版本、补丁必须是非负整数。数字不能有前导零。<code>1.02.3</code> 不合法，<code>1.2.03</code> 也不合法。<code>0</code> 本身可以，<code>00</code> 不行。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>预发布版本在补丁后面加连字符，再接一组点分隔标识符。例如 <code>1.0.0-alpha</code>、<code>1.0.0-alpha.1</code>、<code>1.0.0-rc.1</code>。标识符只能包含 ASCII 字母、数字和连字符。数字标识符不能有前导零。<code>1.0.0-alpha.01</code> 不合法。</p>
<p>构建元数据在版本号后面加加号。例如 <code>1.0.0+20240501</code>、<code>1.0.0-beta.1+sha.abc123</code>。构建元数据不参与版本优先级比较。两个版本只有构建元数据不同，SemVer 认为它们优先级相同。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>规范字符串本身不带 <code>v</code> 前缀。<code>v1.2.3</code> 是常见标签写法，不是严格 SemVer 字符串。Go 模块版本习惯写 <code>v1.2.3</code>，这是 Go 生态的约定。写库、写解析器、写 CI 检查时要区分“展示用标签”和“规范版本号”。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>硬规则看起来琐碎。它们决定了排序、范围匹配、包管理器去重能不能做对。版本号解析器不该靠正则随便捞三个数字。用成熟库，别自己发明比较规则。</p>
<h2>三类递增怎么判定</h2>
<p>主版本递增的条件是公开 API 不兼容。删掉一个导出函数，改函数签名，改配置项含义，改序列化格式，改命令行参数，改默认行为导致下游结果不同，这些都可能是不兼容。主版本递增不要求“只包含破坏性改动”。主版本里可以同时有功能、修复、重构。消费者看到主版本变化，知道必须读迁移说明。</p>
<p>次版本递增的条件是向后兼容地增加功能。新增导出函数，新增可选配置，新增命令行子命令，新增事件类型，新增 HTTP 端点，通常算次版本。新增功能不能破坏已有调用。已有代码不修改就能继续运行，这是底线。</p>
<p>补丁版本递增的条件是向后兼容地修复问题。修 bug、修安全漏洞、修文档错误、修性能问题，通常算补丁。补丁版本不应引入新功能。补丁版本也不应改变公开 API 的语义。一个“修复”让原本返回 <code>null</code> 的函数开始抛异常，这不算补丁，算不兼容变化。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>判定表可以写进 PR 模板：</p>
<table>
<thead>
<tr>
<th>变更类型</th>
<th>版本递增</th>
<th>例子</th>
</tr>
</thead>
<tbody>
<tr>
<td>不兼容的公开 API 变化</td>
<td>MAJOR</td>
<td>删除导出函数、改参数顺序、改返回结构</td>
</tr>
<tr>
<td>向后兼容的新功能</td>
<td>MINOR</td>
<td>新增可选参数、新增端点、新增导出类型</td>
</tr>
<tr>
<td>向后兼容的修复</td>
<td>PATCH</td>
<td>修边界条件、修文档、修内部实现</td>
</tr>
<tr>
<td>只改内部实现</td>
<td>不一定发版</td>
<td>重构私有函数、调整日志文案</td>
</tr>
</tbody>
</table>
<p>“只改内部实现”不一定需要发版。发版有成本。下游要更新锁文件，CI 要重新跑，安全扫描要重新过。没有消费者可见变化，可以不发。发了也不该随便升 MAJOR。</p>
<h2>公开 API 的边界要先画出来</h2>
<p>SemVer 规范把“公开 API”留给维护者声明。文档写出来的接口是公开 API。代码导出的符号是公开 API。命令行参数是公开 API。配置文件字段是公开 API。环境变量是公开 API。HTTP 请求和响应结构是公开 API。错误码、事件名、序列化格式也可能是公开 API。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>内部模块不是公开 API。名字带 <code>internal</code> 的包不是公开 API。文档明确标注“实验性”的接口可以另算。没有文档、没有导出、没有消费者依赖的私有函数，重构不需要 MAJOR。边界要写下来。只靠记忆，评审时一定吵架。</p>
<p>我见过一种常见事故：库把内部类型放进了公开函数的返回值。文档没写这个类型，但消费者能拿到它，能访问它的字段。后来库重构，把类型改了。发布者认为“文档没承诺”，消费者认为“我能用就是 API”。这种争议要在发布前解决。公开函数的签名里出现的东西，默认按公开 API 处理。</p>
<p>另一个边界是行为。函数返回列表的顺序、错误消息的格式、默认分页大小、浮点数精度、时区处理，这些算不算 API？看承诺。文档写了顺序稳定，顺序就是 API。文档没写，但大量消费者依赖顺序，改之前至少发次版本，加弃用提示，给迁移窗口。SemVer 给的是判断框架，不是免责声明。</p>
<h2>预发布版本：排序规则和使用场景</h2>
<p>预发布版本的优先级低于对应的正式版本。<code>1.0.0-alpha</code> 低于 <code>1.0.0</code>。<code>1.0.0-rc.1</code> 也低于 <code>1.0.0</code>。预发布标识符逐项比较。数字标识符按数值比较。数字标识符低于非数字标识符。非数字标识符按 ASCII 字典序比较。前缀相同，字段多的预发布版本优先级更高。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>官方规范给过一个排序示例：</p>
<pre><code class="language-text">1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.beta
1.0.0-beta
1.0.0-beta.2
1.0.0-beta.11
1.0.0-rc.1
1.0.0
</code></pre>
<p>注意 <code>beta.2</code> 低于 <code>beta.11</code>。数字标识符按数值比，不按字符串比。<code>alpha</code> 低于 <code>alpha.1</code>。字段多的版本优先级更高。<code>rc.1</code> 低于正式版。</p>
<p>预发布适合 alpha、beta、rc 阶段。<code>1.0.0-alpha.1</code> 给内部试用。<code>1.0.0-beta.1</code> 给外部早期用户。<code>1.0.0-rc.1</code> 给发布候选。预发布不是长期版本线。用 <code>1.0.0-alpha</code> 跑了半年，消费者不知道该锁哪个版本。预发布版本频繁变化，依赖范围很难写稳。</p>
<p>npm 的依赖范围默认不匹配预发布版本。<code>^1.0.0</code> 不会匹配 <code>1.1.0-alpha</code>。范围里显式写预发布，或者开启 <code>includePrerelease</code>，才会把预发布纳入匹配。这个设计避免普通用户误装不稳定版本。<a href="https://github.com/npm/node-semver">npm semver 文档</a></p>
<p>发布预发布版本时，dist-tag 要管好。<code>npm publish --tag next</code> 把预发布放到 <code>next</code> 标签。<code>latest</code> 留给稳定版。消费者安装 <code>pkg@next</code> 才拿到预发布。直接 <code>npm publish</code> 把 <code>1.0.0-beta.1</code> 推成 <code>latest</code>，会坑到所有普通安装者。<a href="https://docs.npmjs.com/cli/v10/commands/npm-dist-tag">npm dist-tag 文档</a></p>
<h2>构建元数据不是发布序号</h2>
<p>构建元数据用加号分隔。<code>1.0.0+20240501</code>、<code>1.0.0+linux.x64</code>、<code>1.0.0+sha.abc123</code> 都合法。规范明确说构建元数据不参与优先级比较。<code>1.0.0+1</code> 和 <code>1.0.0+2</code> 优先级相同。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>这个规则经常被误用。有人想用 <code>1.0.0+build.1</code>、<code>1.0.0+build.2</code> 表示两次发布。包管理器不认。版本优先级相同，注册表可能拒绝重复发布。发布序号应该进预发布标识符，或者进补丁版本。构建元数据适合记录构建环境、提交哈希、时间戳，不适合做版本排序。</p>
<p>Node 的 <code>semver</code> 库提供 <code>compare</code> 和 <code>compareBuild</code>。<code>compare</code> 忽略构建元数据。<code>compareBuild</code> 把构建元数据纳入比较。业务判断版本新旧，用 <code>compare</code>。需要区分同一版本的不同构建产物，才考虑 <code>compareBuild</code>，并且要清楚下游工具不一定支持。<a href="https://github.com/npm/node-semver">npm semver 文档</a></p>
<pre><code class="language-js">const semver = require('semver');

semver.compare('1.0.0+1', '1.0.0+2');      // 0
semver.compareBuild('1.0.0+1', '1.0.0+2'); // -1
semver.eq('1.0.0+1', '1.0.0+2');           // true
</code></pre>
<h2>版本比较算法要按规范走</h2>
<p>比较两个 SemVer 版本，先比主版本。主版本大的优先级高。主版本相同，比次版本。次版本相同，比补丁。前三段相同，有预发布版本的低于没有预发布版本的。两边都有预发布，逐项比较预发布标识符。预发布相同，构建元数据不参与比较。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>这段算法不难。难在边界。前导零非法。空标识符非法。数字标识符不能带前导零。非数字标识符不能为空。比较器要处理大小写。ASCII 字典序里大写字母排在小写字母前面。预发布标识符允许大小写，比较时按 ASCII。团队最好约定小写，减少意外。</p>
<pre><code class="language-js">const semver = require('semver');

const versions = [
  '1.0.0-alpha',
  '1.0.0-alpha.1',
  '1.0.0-alpha.beta',
  '1.0.0-beta',
  '1.0.0-beta.2',
  '1.0.0-beta.11',
  '1.0.0-rc.1',
  '1.0.0',
];

versions.sort(semver.compare);
console.log(versions);
</code></pre>
<p>不要用字符串排序代替版本排序。<code>1.10.0</code> 和 <code>1.9.0</code> 按字符串比，<code>1.10.0</code> 会排在前面。按 SemVer 比，<code>1.10.0</code> 高于 <code>1.9.0</code>。包管理器、发布脚本、更新检查都要用版本比较库。</p>
<h2>0.y.z 不是免死金牌</h2>
<p>SemVer 规范对 <code>0.y.z</code> 有特殊说明。主版本为 0 时，公开 API 不稳定。任何版本都可能变化。规范没有要求 <code>0.y.z</code> 的破坏性改动必须升主版本。团队可以自己约定。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p>这个特殊说明带来两种极端。一种团队永远停在 <code>0.x</code>，每次破坏性改动升次版本，消费者永远不知道什么时候能稳定。另一种团队把 <code>0.1.0</code> 当儿戏，今天改 API，明天改配置，下游天天修。<code>0.y.z</code> 是初始开发阶段的信号，不是长期免责条款。</p>
<p>实际项目可以定一条内部规则：<code>0.y.z</code> 阶段，破坏性改动升次版本，功能升补丁，修复也升补丁。这样 <code>0.2.0</code> 到 <code>0.3.0</code> 表示可能不兼容。消费者看到 <code>^0.2.0</code> 的范围，要知道 npm 的 caret 对 <code>0.x</code> 有特殊处理。<code>^0.2.3</code> 匹配 <code>&gt;=0.2.3 &lt;0.3.0</code>。<code>^0.0.3</code> 匹配 <code>&gt;=0.0.3 &lt;0.0.4</code>。范围很窄。<a href="https://github.com/npm/node-semver">npm semver 文档</a></p>
<p>更稳的做法是尽早发 <code>1.0.0</code>。不是功能完整才能叫 1.0.0。1.0.0 表示“公开 API 进入稳定承诺”。承诺之后，破坏性改动必须升主版本。团队愿意承担这个承诺，就可以发 1.0.0。不愿意承担，就继续 0.x，同时把不稳定性写进 README。</p>
<h2>依赖范围：发布者写版本，消费者写范围</h2>
<p>版本号是发布者写的。依赖范围是消费者写的。两者经常被混为一谈。<code>package.json</code> 里的 <code>&quot;lib&quot;: &quot;^1.2.3&quot;</code> 不是版本号，是范围。范围表达消费者愿意接受哪些版本。范围写得太松，可能装进不兼容版本。范围写得太紧，安全补丁进不来。</p>
<p>npm 的范围语法很丰富。<code>^1.2.3</code> 表示 <code>&gt;=1.2.3 &lt;2.0.0</code>。<code>~1.2.3</code> 表示 <code>&gt;=1.2.3 &lt;1.3.0</code>。<code>1.2.x</code> 表示 <code>&gt;=1.2.0 &lt;1.3.0</code>。<code>&gt;=1.2.3 &lt;2.0.0</code> 是显式比较器组合。<code>1.2.3 - 2.3.4</code> 是连字符范围。<code>*</code> 匹配任何非预发布版本。范围还可以用 <code>||</code> 取并集。<a href="https://docs.npmjs.com/cli/v10/configuring-npm/package-json#dependencies">npm package.json 文档</a></p>
<p><code>^0.x</code> 的行为要单独记。<code>^0.2.3</code> 是 <code>&gt;=0.2.3 &lt;0.3.0</code>。<code>^0.0.3</code> 是 <code>&gt;=0.0.3 &lt;0.0.4</code>。主版本为 0 时，插入符号不会跨次版本。这个规则和 SemVer 对 0.x 不稳定性的描述一致。</p>
<p>Cargo 的默认依赖写法也是插入符号。<code>serde = &quot;1.0&quot;</code> 等价于 <code>^1.0</code>，匹配 <code>&gt;=1.0.0 &lt;2.0.0</code>。<code>0.2</code> 匹配 <code>&gt;=0.2.0 &lt;0.3.0</code>。Cargo 把兼容性规则写进了依赖解析器。<a href="https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html">Cargo 依赖文档</a></p>
<p>Go modules 不走范围语法。<code>go.mod</code> 里写 <code>require example.com/lib v1.2.3</code>，这个版本是最低版本要求。Go 使用最小版本选择。构建时选满足所有模块要求的最低版本。升级要显式 <code>go get</code>。Go 的主版本规则也和路径绑定：模块版本 <code>v2</code> 及以上，模块路径要带 <code>/v2</code> 后缀。<a href="https://go.dev/ref/mod#versions">Go 模块版本参考</a></p>
<p>Python 的版本规范来自 PEP 440，不是 SemVer 的完全复制。兼容释放版本用 <code>~=</code>。<code>~=1.2.3</code> 表示 <code>&gt;=1.2.3, ==1.2.*</code>。<code>~=1.2</code> 表示 <code>&gt;=1.2, ==1.*</code>。Python 还支持 <code>rc</code>、<code>post</code>、<code>dev</code>、epoch 等写法。跨语言项目不要把 SemVer 字符串直接塞进 Python 版本规范，先确认解析器接受。<a href="https://packaging.python.org/en/latest/specifications/version-specifiers/">Python 版本说明符规范</a></p>
<p>范围策略没有万能答案。库的依赖范围可以放宽到下一个主版本，前提是库自己遵守 SemVer。应用的依赖范围可以收紧，锁文件负责可复现。内部工具可以精确锁版本。范围是风险偏好，不是道德标准。</p>
<h2>锁文件解决可复现，不解决兼容性</h2>
<p>依赖范围描述“允许什么”。锁文件描述“这次构建实际用了什么”。两者分工明确。<code>package-lock.json</code>、<code>pnpm-lock.yaml</code>、<code>yarn.lock</code>、<code>Cargo.lock</code>、<code>poetry.lock</code>、<code>go.sum</code> 都是锁文件或校验文件。应用要提交锁文件。CI 用 <code>npm ci</code>、<code>pnpm install --frozen-lockfile</code>、<code>cargo build --locked</code> 这类命令，保证构建可复现。<a href="https://docs.npmjs.com/cli/v10/commands/npm-ci">npm ci 文档</a></p>
<p>库要不要提交锁文件，生态有差异。npm 库通常不把锁文件发布到注册表，发布内容由 <code>files</code> 字段和 <code>.npmignore</code> 控制。仓库里是否提交锁文件看团队习惯。Cargo 对二进制项目建议提交 <code>Cargo.lock</code>，对库的建议历史上不同。Go 的 <code>go.sum</code> 必须提交，它记录模块校验和。Python 应用通常提交 <code>poetry.lock</code> 或 <code>requirements.txt</code>，库不锁死依赖。<a href="https://doc.rust-lang.org/cargo/faq.html#why-do-binaries-have-cargolock-in-version-control-but-not-libraries">Cargo 常见问题</a></p>
<p>锁文件不能修复错误的版本号。发布者把破坏性改动放进补丁版本，消费者锁文件里的版本一升级，照样断。锁文件只是把“这次用哪个版本”固定下来。兼容性承诺仍然靠 SemVer。</p>
<h2>生态差异：同一套原则，不同细节</h2>
<p>npm 生态范围语法最灵活。预发布默认不匹配普通范围。dist-tag 决定 <code>latest</code> 指向。<code>peerDependencies</code> 表达宿主依赖兼容范围。<code>engines</code> 表达 Node 版本要求。发布者要同时管版本号、范围、标签、发布内容。<a href="https://docs.npmjs.com/cli/v10/configuring-npm/package-json">npm package.json 文档</a></p>
<p>Cargo 生态把 SemVer 兼容性写进解析器。插入符号是默认。<code>Cargo.toml</code> 里写 <code>version = &quot;1.2.3&quot;</code> 是包自己的版本。依赖写 <code>serde = &quot;1.0&quot;</code> 是范围。Cargo 还会检查依赖的公开 API 是否泄漏。改 MSRV 是否算破坏性变化，Cargo 文档有专门讨论。团队要在 README 写清楚最低 Rust 版本。<a href="https://doc.rust-lang.org/cargo/reference/semver.html">Cargo SemVer 兼容性文档</a></p>
<p>Go modules 的主版本和导入路径绑定。<code>v1</code> 和 <code>v0</code> 不写后缀。<code>v2</code> 开始要写 <code>/v2</code>。<code>v2.0.0</code> 和 <code>v2.1.0</code> 在同一个主版本线。升 <code>v3</code> 要改模块路径。Go 的代理和校验和数据库对版本格式有要求。发布 Go 模块时，git tag 要写 <code>v1.2.3</code>，模块路径要匹配。<a href="https://go.dev/ref/mod#versions">Go 模块版本参考</a></p>
<p>Python 的版本规范更复杂。PEP 440 支持 <code>1.0.0rc1</code>、<code>1.0.0.post1</code>、<code>1.0.0.dev1</code>、<code>1!1.0.0</code>。<code>packaging.version.Version</code> 可以解析和比较。<code>packaging.specifiers.SpecifierSet</code> 可以匹配范围。Python 社区常用 <code>major.minor.patch</code>，但不是所有项目都严格按 SemVer 递增。跨语言工具要把版本解析交给对应生态的库。<a href="https://packaging.python.org/en/latest/specifications/version-specifiers/">Python packaging 版本规范</a></p>
<h2>发布流程：版本号从变更分类里长出来</h2>
<p>手动改版本号容易漏。发布流程要把变更分类前置到 PR。PR 模板加三栏：是否破坏公开 API，是否新增功能，是否只修 bug。评审人确认分类。合并后由工具计算版本号。Conventional Commits 提供了一种 commit 分类格式。<code>fix:</code> 对应补丁，<code>feat:</code> 对应次版本，<code>BREAKING CHANGE:</code> 或 <code>!</code> 对应主版本。<a href="https://www.conventionalcommits.org/">Conventional Commits 规范</a></p>
<p>commit 分类不是万能。一个 <code>feat:</code> commit 可能顺手改了默认行为，变成不兼容。一个 <code>fix:</code> commit 可能改了错误类型，下游按错误类型分支，也算不兼容。工具只看 commit 前缀，不看语义。发布前要有 API 评审。自动化负责算数字，人负责判断兼容性。</p>
<p>Changesets 走另一条路。开发者提交变更时写一个 changeset 文件，说明这次变更影响哪些包、升哪种版本、写什么发布说明。发布时合并 changesets，统一升版本、生成 changelog、发布。monorepo 里常用。Changesets 把“版本决策”留在 PR 里，评审时可以讨论。<a href="https://github.com/changesets/changesets">Changesets 文档</a></p>
<p>semantic-release 根据 commit 历史自动决定版本、生成发布说明、发布包。适合 commit 规范执行严格的仓库。release-please 根据 Conventional Commits 创建 release PR，合并后打标签、发版。工具不同，核心一致：版本号由变更类型推导，发布说明和版本号一起生成。<a href="https://semantic-release.gitbook.io/semantic-release/">semantic-release 文档</a> <a href="https://github.com/googleapis/release-please">release-please 文档</a></p>
<h2>自动化脚本示例：从 commit 到下一个版本</h2>
<p>下面这个 Node 脚本演示基本逻辑。输入当前版本和一组变更，输出下一个版本。0.x 阶段用团队约定：破坏性改动升次版本，功能升补丁，修复升补丁。1.x 之后按标准 SemVer。</p>
<pre><code class="language-js">const semver = require('semver');

function nextVersion(current, changes, options = {}) {
  const { zeroMajorBreakingAsMinor = true } = options;
  const currentVersion = semver.parse(current);

  if (!currentVersion) {
    throw new Error(`Invalid semver: ${current}`);
  }

  const hasBreaking = changes.some((c) =&gt; c.breaking);
  const hasFeature = changes.some((c) =&gt; c.type === 'feat');
  const hasFix = changes.some((c) =&gt; c.type === 'fix');

  if (hasBreaking) {
    if (currentVersion.major === 0 &amp;&amp; zeroMajorBreakingAsMinor) {
      return semver.inc(current, 'minor');
    }
    return semver.inc(current, 'major');
  }

  if (hasFeature) {
    if (currentVersion.major === 0) {
      return semver.inc(current, 'patch');
    }
    return semver.inc(current, 'minor');
  }

  if (hasFix) {
    return semver.inc(current, 'patch');
  }

  return current;
}

const current = '0.4.2';
const changes = [
  { type: 'feat', breaking: false },
  { type: 'fix', breaking: false },
];

console.log(nextVersion(current, changes)); // 0.4.3
</code></pre>
<p>这段脚本不处理预发布。预发布要单独走流程。<code>semver.inc('1.2.3', 'prerelease', 'beta')</code> 可以生成 <code>1.2.4-beta.0</code>。发布候选通常从目标版本生成：<code>1.3.0-rc.1</code>、<code>1.3.0-rc.2</code>。不要用 <code>1.3.0-rc.1</code> 直接当正式版。正式版是 <code>1.3.0</code>。<a href="https://github.com/npm/node-semver">npm semver 文档</a></p>
<h2>发布前检查：版本号不能倒退，也不能重复</h2>
<p>CI 里至少加三项检查。第一，版本号是合法 SemVer。第二，新版本高于注册表里的最新稳定版。第三，预发布不会误发到 <code>latest</code>。npm 可以用 <code>npm view pkg version</code> 拿最新版。Cargo 用 <code>cargo search</code> 或注册表 API。Go 用 <code>go list -m -versions</code>。Python 用 PyPI JSON API。</p>
<pre><code class="language-js">const semver = require('semver');
const { execSync } = require('node:child_process');

function publishedVersion(pkg) {
  try {
    return execSync(`npm view ${pkg} version`, { encoding: 'utf8' }).trim();
  } catch {
    return null;
  }
}

function assertPublishable(pkg, next) {
  if (!semver.valid(next)) {
    throw new Error(`Invalid version: ${next}`);
  }

  const current = publishedVersion(pkg);
  if (!current) return;

  if (semver.lte(next, current)) {
    throw new Error(`Version ${next} is not greater than published ${current}`);
  }

  if (semver.prerelease(next) &amp;&amp; !process.env.NPM_TAG) {
    throw new Error('Prerelease must be published with an explicit dist-tag');
  }
}
</code></pre>
<p>版本号重复发布在 npm 上会直接失败。预发布发到 <code>latest</code> 不一定失败，但会污染普通安装。CI 检查能把这类事故挡在发布前。发布脚本里不要用 <code>npm publish</code> 裸命令。写清楚 <code>--tag</code>、<code>--access</code>、<code>--otp</code>。发布权限交给 CI 的短期令牌，别把长期 token 放在开发者机器上。</p>
<h2>弃用要跨版本完成</h2>
<p>删除公开 API 之前先弃用。弃用标记放在次版本里发布。文档写迁移方式。代码里加警告。下一个主版本再删除。这个节奏给消费者时间。SemVer 没有规定弃用必须跨几个版本，工程上至少跨一个次版本，最好跨一个主版本周期。</p>
<p>JavaScript 可以用 JSDoc <code>@deprecated</code>。TypeScript 编辑器会显示删除线。Rust 用 <code>#[deprecated(since = &quot;1.4.0&quot;, note = &quot;use new_fn&quot;)]</code>。Go 用文档注释 <code>// Deprecated: use NewFunc instead.</code>。Python 用 <code>warnings.warn(..., DeprecationWarning)</code>。这些标记不改变版本号，但改变消费者行为。加弃用标记通常算次版本，因为它是向后兼容的新信息。<a href="https://keepachangelog.com/">Keep a Changelog</a></p>
<pre><code class="language-ts">/
 * @deprecated since 1.4.0, use fetchUserV2 instead.
 */
export function fetchUser(id: string) {
  return fetchUserV2({ id });
}
</code></pre>
<pre><code class="language-rust">#[deprecated(since = &quot;1.4.0&quot;, note = &quot;use fetch_user_v2 instead&quot;)]
pub fn fetch_user(id: &amp;str) -&gt; User {
    fetch_user_v2(id)
}
</code></pre>
<p>弃用说明要写进 changelog。只写“deprecated old API”不够。写清楚替代 API、迁移示例、计划删除的主版本。消费者读发布说明，才知道要不要改。</p>
<h2>Changelog 和版本号一起维护</h2>
<p>版本号告诉消费者“能不能升”。Changelog 告诉消费者“升了要改什么”。两者缺一不可。Keep a Changelog 建议按 <code>Added</code>、<code>Changed</code>、<code>Deprecated</code>、<code>Removed</code>、<code>Fixed</code>、<code>Security</code> 分类。顶部保留 <code>Unreleased</code>。发布时把 <code>Unreleased</code> 改成版本号和日期。<a href="https://keepachangelog.com/">Keep a Changelog</a></p>
<pre><code class="language-markdown"> [Unreleased]

 Added
- Add `fetchUserV2` with pagination support.

 Deprecated
- Deprecate `fetchUser`. Use `fetchUserV2` instead.

 [1.4.0] - 2024-05-01

 Fixed
- Handle empty response body in `fetchUser`.
</code></pre>
<p>Changelog 不是 commit 列表。commit 列表对消费者没有帮助。消费者关心公开 API 变化、配置变化、迁移步骤、安全问题。破坏性变更要单独一节，给前后对比和代码示例。版本号里的 MAJOR 和 changelog 里的 Breaking Changes 要对得上。</p>
<h2>团队落地清单</h2>
<ol>
<li>在 README 写清楚哪些是公开 API。导出符号、命令行、配置项、HTTP 接口、事件、错误码都要列。</li>
<li>PR 模板加变更分类：破坏性、功能、修复、内部。评审人确认。</li>
<li>版本号由工具计算。手动改版本号要写理由。</li>
<li>禁止前导零。禁止用 <code>v</code> 前缀当规范版本号。展示标签和包版本分开。</li>
<li>0.x 阶段写清楚不稳定策略。破坏性改动升次版本还是补丁，团队统一。</li>
<li>预发布用 <code>alpha</code>、<code>beta</code>、<code>rc</code>。发布预发布必须指定 dist-tag。</li>
<li>构建元数据只记录构建信息。不要用 <code>+build.1</code> 表示发布序号。</li>
<li>依赖范围按生态写。npm 用 <code>^</code>、<code>~</code>，Cargo 用插入符号，Go 用最低版本，Python 用 <code>~=</code>。</li>
<li>应用提交锁文件。CI 用 frozen lockfile 安装。</li>
<li>发布前检查版本号合法、递增、未重复。</li>
<li>删除公开 API 前先弃用。弃用信息写进 changelog。</li>
<li>主版本发布附迁移指南。迁移指南进仓库，不只发博客。</li>
<li>安全修复走补丁版本。需要不兼容修复时升主版本，并在 changelog 标 Security。</li>
<li>monorepo 用 Changesets 或 release-please 管理多包版本。包之间依赖范围要同步更新。</li>
<li>每季度抽查一次已发布版本和 changelog 是否对得上。</li>
</ol>
<p>这份清单不追求一次做完。先做第 1、2、3、10 条。公开 API 边界、变更分类、版本计算、发布检查，这四件事能挡掉大部分事故。剩下的逐步补。</p>
<h2>FAQ：那些反复出现的争论</h2>
<p><strong>问：0.x 版本算不算 SemVer？</strong></p>
<p>算。<code>0.y.z</code> 是 SemVer 规范里的合法版本。规范只是说初始开发阶段公开 API 不稳定。团队仍然可以用 SemVer 格式和比较规则。要不要承诺兼容性，是团队策略。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p><strong>问：补丁版本能不能加功能？</strong></p>
<p>不能。补丁版本表示向后兼容的问题修复。加功能应该升次版本。偷偷加功能再发补丁，消费者按补丁策略自动升级，可能遇到行为变化。功能开关默认关闭、不改变公开 API 的情况，可以讨论。默认开启的新功能，按次版本处理更稳。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p><strong>问：改依赖版本算不算破坏性变化？</strong></p>
<p>看是否影响消费者。库升级内部依赖，公开 API 不变，通常不算。库把依赖的主版本暴露在公开类型里，升级依赖导致类型不兼容，算破坏性变化。Cargo 的 SemVer 兼容性文档专门讨论依赖泄漏。发布前跑下游集成测试，比争论更有效。<a href="https://doc.rust-lang.org/cargo/reference/semver.html">Cargo SemVer 兼容性文档</a></p>
<p><strong>问：预发布版本能满足 <code>^1.0.0</code> 吗？</strong></p>
<p>npm 默认不能。范围里没有预发布标识符时，预发布版本不参与匹配。需要显式写 <code>^1.0.0-alpha</code> 或开启 <code>includePrerelease</code>。其他生态规则不同，写范围前查对应文档。<a href="https://github.com/npm/node-semver">npm semver 文档</a></p>
<p><strong>问：Go 模块为什么有 <code>/v2</code>？</strong></p>
<p>Go 把主版本写进模块路径。<code>v2</code> 及以上的模块路径要带 <code>/v2</code>。这样不同主版本可以共存，导入路径明确。<code>v0</code> 和 <code>v1</code> 不写后缀。发布 <code>v2.0.0</code> 时，git tag 和模块路径都要对。<a href="https://go.dev/ref/mod#versions">Go 模块版本参考</a></p>
<p><strong>问：Python 的 <code>1.0.0rc1</code> 是 SemVer 吗？</strong></p>
<p>格式接近，规范来源不同。Python 用 PEP 440。<code>rc1</code>、<code>post1</code>、<code>dev1</code>、epoch 都是 PEP 440 的概念。用 <code>packaging.version.Version</code> 解析，别自己写正则。跨语言发布时，版本字符串按目标生态的规范生成。<a href="https://packaging.python.org/en/latest/specifications/version-specifiers/">Python 版本说明符规范</a></p>
<p><strong>问：主版本可以只包含修复吗？</strong></p>
<p>可以。主版本表示“可能不兼容”。不要求一定包含破坏性改动。只修了一个安全漏洞，但修复改变了错误行为，需要主版本，也可以发主版本。消费者看到主版本会读迁移说明。发布者要把“为什么升主版本”写清楚。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>
<p><strong>问：内部重构要不要发版？</strong></p>
<p>消费者可见变化没有，可以不发。发了也不该升主版本。内部重构如果改变性能特征、日志格式、错误消息，先判断这些是不是公开 API。文档承诺过的，按公开 API 处理。没承诺的，按内部实现处理。边界写清楚，争议少一半。</p>
<h2>代码示例：跨语言解析和比较</h2>
<p>JavaScript 用 <code>semver</code> 库。解析、比较、范围匹配、递增都覆盖。不要手写正则。</p>
<pre><code class="language-js">const semver = require('semver');

const v = semver.parse('1.2.3-beta.1+build.5');
console.log(v.major);      // 1
console.log(v.minor);      // 2
console.log(v.patch);      // 3
console.log(v.prerelease); // [ 'beta', 1 ]
console.log(v.build);      // [ 'build', '5' ]

console.log(semver.satisfies('1.2.3', '^1.0.0'));        // true
console.log(semver.satisfies('2.0.0', '^1.0.0'));        // false
console.log(semver.satisfies('1.3.0-beta.1', '^1.0.0')); // false

console.log(semver.inc('1.2.3', 'patch')); // 1.2.4
console.log(semver.inc('1.2.3', 'minor')); // 1.3.0
console.log(semver.inc('1.2.3', 'major')); // 2.0.0
</code></pre>
<p>Go 用 <code>golang.org/x/mod/semver</code>。Go 的版本字符串带 <code>v</code> 前缀。比较函数按 Go 模块规则处理。</p>
<pre><code class="language-go">package main

import (
    &quot;fmt&quot;
    &quot;golang.org/x/mod/semver&quot;
)

func main() {
    fmt.Println(semver.IsValid(&quot;v1.2.3&quot;))        // true
    fmt.Println(semver.IsValid(&quot;1.2.3&quot;))         // false
    fmt.Println(semver.Compare(&quot;v1.2.3&quot;, &quot;v1.3.0&quot;)) // -1
    fmt.Println(semver.Major(&quot;v2.1.0&quot;))          // v2
    fmt.Println(semver.Prerelease(&quot;v1.2.3-beta.1&quot;)) // -beta.1
}
</code></pre>
<p>Rust 用 <code>semver</code> crate。Cargo 的依赖范围解析也遵循这套规则。手写比较容易漏预发布规则。</p>
<pre><code class="language-rust">use semver::{Version, VersionReq};

fn main() {
    let v = Version::parse(&quot;1.2.3-beta.1+build.5&quot;).unwrap();
    assert_eq!(v.major, 1);
    assert_eq!(v.minor, 2);
    assert_eq!(v.patch, 3);

    let req = VersionReq::parse(&quot;^1.0.0&quot;).unwrap();
    assert!(req.matches(&amp;Version::parse(&quot;1.2.3&quot;).unwrap()));
    assert!(!req.matches(&amp;Version::parse(&quot;2.0.0&quot;).unwrap()));
}
</code></pre>
<p>Python 用 <code>packaging</code>。注意 PEP 440 的版本字符串和 SemVer 不完全一样。</p>
<pre><code class="language-python">from packaging.version import Version
from packaging.specifiers import SpecifierSet

v1 = Version(&quot;1.0.0rc1&quot;)
v2 = Version(&quot;1.0.0&quot;)
print(v1 &lt; v2)  # True

spec = SpecifierSet(&quot;~=1.2.3&quot;)
print(spec.contains(&quot;1.2.9&quot;))  # True
print(spec.contains(&quot;1.3.0&quot;))  # False
</code></pre>
<p>这些库的共同点：按规范解析，按规范比较，按规范匹配范围。项目里出现“版本比较函数”时，先看能不能用生态标准库。不能用的场景很少。</p>
<h2>最后：把版本号当接口设计</h2>
<p>SemVer 不是发布清单上的一个填空题。它是公开 API 设计的一部分。版本号变化之前，先问：消费者会不会被迫改代码？如果会，主版本。如果不会但多了新能力，次版本。如果只是修了问题，补丁。判断不了，就把变更拆小。一个 PR 同时做重构、加功能、改默认行为，版本号永远算不清。</p>
<p>工具能帮忙。<code>semver</code> 库能解析和比较。Conventional Commits 能分类。Changesets 能管理多包发布。semantic-release 能自动发版。工具不能替团队定义公开 API，也不能替团队判断兼容性。版本号是契约，契约要人写清楚。</p>
<p>从今天开始可以做三件事。把公开 API 写进 README。把变更分类写进 PR 模板。把版本号检查放进 CI。三件事做完，版本号就不再是发布时随手改的数字，而是下游敢不敢升级的依据。<a href="https://semver.org/lang/zh-CN/">语义化版本 2.0.0 规范</a></p>