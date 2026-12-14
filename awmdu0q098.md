<h1>敏捷开发里的三根承重梁：CI、TDD 与重构</h1>
<p>敏捷开发经常被讲成站会、看板、迭代评审、回顾会。仪式摆得很齐，交付还是慢。问题常出在工程实践的地基。持续集成、测试驱动开发、重构，这三件事单看都不新鲜。放在一个团队里长期执行，才会改变代码的演化方式。它们不是三个可选工具。它们是一组互相咬合的约束。</p>
<p>《敏捷宣言》背后的原则提到，要频繁交付可工作的软件，要用技术卓越和良好设计增强敏捷能力。这句话没有给捷径。频繁交付需要自动化反馈。技术卓越需要可验证的设计。良好设计需要持续重构。<a href="https://agilemanifesto.org/principles.html">敏捷宣言原则</a></p>
<p>我见过一种团队：每天合并代码，CI 天天红，测试跑四十分钟，失败用例没人认领。也见过另一种团队：TDD 写得很虔诚，测试一大堆，生产代码没人敢动，重构一拖再拖。还见过第三种团队：重构很猛，提交很大，CI 只跑编译，线上问题靠回滚。三种团队都觉得自己在做敏捷。三种团队都卡在同一个地方：反馈链路不完整。</p>
<p>CI、TDD、重构缺一不可。CI 提供快速、可信的集成反馈。TDD 提供设计压力和回归安全网。重构提供持续改善结构的合法通道。少一个，另外两个会变形。CI 没有测试安全网，会变成红灯接力。TDD 没有重构，会变成测试用例堆积。重构没有 CI 和测试，会变成冒险改代码。</p>
<h2>CI 不是定时任务，是提交级反馈</h2>
<p>持续集成的核心不复杂：团队成员频繁集成代码，每次集成都通过自动化构建验证，包括测试，尽早发现集成错误。重点在“频繁”和“每次”。每周合并一次，跑一次流水线，不叫 CI。每天合并，流水线只在晚上跑，也不叫 CI。提交进了主干，反馈隔天到，集成错误已经长了一圈。<a href="https://martinfowler.com/articles/continuousIntegration.html">Martin Fowler 对持续集成的定义</a></p>
<p>CI 的第一价值是缩短反馈时间。开发者刚写完一段逻辑，几分钟内知道编译过不过、单测过不过、静态检查有没有新问题。这个反馈越短，修复成本越低。超过十分钟，人会切任务。超过半小时，人会开始怀疑流水线。超过一小时，失败会被当成背景噪音。</p>
<p>流水线设计要围绕“失败快”排序。编译、格式检查、静态检查、单元测试放前面。集成测试、端到端测试放后面。能并行就并行。能缓存依赖就缓存。能只跑受影响模块就跑受影响模块。不要把全部测试塞进一个巨型 Job。一个失败把全部结果吞掉，排查像在黑箱里摸线。</p>
<p><br>https://wf.ijxzvm.cn/
<br>https://wf.axznbh.cn/
<br>https://wf.xzruck.cn/
<br>https://wf.oxzdpn.cn/
<br>https://wf.iisxzf.cn/
<br>https://nj.ijxzvm.cn/
<br>https://nj.axznbh.cn/
<br>https://nj.xzruck.cn/
<br>https://nj.oxzdpn.cn/
<br>https://nj.iisxzf.cn/
<br>https://ql.ijxzvm.cn/
<br>https://ql.axznbh.cn/
<br>https://ql.xzruck.cn/
<br>https://ql.oxzdpn.cn/
<br>https://ql.iisxzf.cn/
<br>https://sh.ijxzvm.cn/
<br>https://sh.axznbh.cn/
<br>https://sh.xzruck.cn/
<br>https://sh.oxzdpn.cn/
<br>https://sh.iisxzf.cn/
<br>https://xq.ijxzvm.cn/
<br>https://xq.axznbh.cn/
<br>https://xq.xzruck.cn/
<br>https://xq.oxzdpn.cn/
<br>https://xq.iisxzf.cn/
<br>https://ck.ijxzvm.cn/
<br>https://ck.axznbh.cn/
<br>https://ck.xzruck.cn/
<br>https://ck.oxzdpn.cn/
<br>https://ck.iisxzf.cn/
<br>https://es.ijxzvm.cn/
<br>https://es.axznbh.cn/
<br>https://es.xzruck.cn/
<br>https://es.oxzdpn.cn/
<br>https://es.iisxzf.cn/
<br>https://ii.ijxzvm.cn/
<br>https://ii.axznbh.cn/
<br>https://ii.xzruck.cn/
<br>https://ii.oxzdpn.cn/
<br>https://ii.iisxzf.cn/
<br>https://my.ijxzvm.cn/
<br>https://my.axznbh.cn/
<br>https://my.xzruck.cn/
<br>https://my.oxzdpn.cn/
<br>https://my.iisxzf.cn/
<br>https://qo.ijxzvm.cn/
<br>https://qo.axznbh.cn/
<br>https://qo.xzruck.cn/
<br>https://qo.oxzdpn.cn/
<br>https://qo.iisxzf.cn/
<br>https://ue.ijxzvm.cn/
<br>https://ue.axznbh.cn/
<br>https://ue.xzruck.cn/
<br>https://ue.oxzdpn.cn/
<br>https://ue.iisxzf.cn/
<br>https://yu.ijxzvm.cn/
<br>https://yu.axznbh.cn/
<br>https://yu.xzruck.cn/
<br>https://yu.oxzdpn.cn/
<br>https://yu.iisxzf.cn/
<br>https://ga.ijxzvm.cn/
<br>https://ga.axznbh.cn/
<br>https://ga.xzruck.cn/
<br>https://ga.oxzdpn.cn/
<br>https://ga.iisxzf.cn/
<br>https://kq.ijxzvm.cn/
<br>https://kq.axznbh.cn/
<br>https://kq.xzruck.cn/
<br>https://kq.oxzdpn.cn/
<br>https://kq.iisxzf.cn/
<br>https://og.ijxzvm.cn/
<br>https://og.axznbh.cn/
<br>https://og.xzruck.cn/
<br>https://og.oxzdpn.cn/
<br>https://og.iisxzf.cn/
<br>https://sx.ijxzvm.cn/
<br>https://sx.axznbh.cn/
<br>https://sx.xzruck.cn/
<br>https://sx.oxzdpn.cn/
<br>https://sx.iisxzf.cn/
<br>https://wn.ijxzvm.cn/
<br>https://wn.axznbh.cn/
<br>https://wn.xzruck.cn/
<br>https://wn.oxzdpn.cn/
<br>https://wn.iisxzf.cn/
<br>https://zd.ijxzvm.cn/
<br>https://zd.axznbh.cn/
<br>https://zd.xzruck.cn/
<br>https://zd.oxzdpn.cn/
<br>https://zd.iisxzf.cn/
<br>https://dt.ijxzvm.cn/
<br>https://dt.axznbh.cn/
<br>https://dt.xzruck.cn/
<br>https://dt.oxzdpn.cn/
<br>https://dt.iisxzf.cn/
<br>https://hj.ijxzvm.cn/
<br>https://hj.axznbh.cn/
<br>https://hj.xzruck.cn/
<br>https://hj.oxzdpn.cn/
<br>https://hj.iisxzf.cn/
<br>https://lz.ijxzvm.cn/
<br>https://lz.axznbh.cn/
<br>https://lz.xzruck.cn/
<br>https://lz.oxzdpn.cn/
<br>https://lz.iisxzf.cn/
<br>https://pp.ijxzvm.cn/
<br>https://pp.axznbh.cn/
<br>https://pp.xzruck.cn/
<br>https://pp.oxzdpn.cn/
<br>https://pp.iisxzf.cn/
<br>https://tf.ijxzvm.cn/
<br>https://tf.axznbh.cn/
<br>https://tf.xzruck.cn/
<br>https://tf.oxzdpn.cn/
<br>https://tf.iisxzf.cn/
<br>https://xv.ijxzvm.cn/
<br>https://xv.axznbh.cn/
<br>https://xv.xzruck.cn/
<br>https://xv.oxzdpn.cn/
<br>https://xv.iisxzf.cn/
<br>https://bl.ijxzvm.cn/
<br>https://bl.axznbh.cn/
<br>https://bl.xzruck.cn/
<br>https://bl.oxzdpn.cn/
<br>https://bl.iisxzf.cn/
<br>https://fb.ijxzvm.cn/
<br>https://fb.axznbh.cn/
<br>https://fb.xzruck.cn/
<br>https://fb.oxzdpn.cn/
<br>https://fb.iisxzf.cn/
<br>https://jz.ijxzvm.cn/
<br>https://jz.axznbh.cn/
<br>https://jz.xzruck.cn/
<br>https://jz.oxzdpn.cn/
<br>https://jz.iisxzf.cn/
<br>https://fp.ijxzvm.cn/
<br>https://fp.axznbh.cn/
<br>https://fp.xzruck.cn/
<br>https://fp.oxzdpn.cn/
<br>https://fp.iisxzf.cn/
<br>https://jf.ijxzvm.cn/
<br>https://jf.axznbh.cn/
<br>https://jf.xzruck.cn/
<br>https://jf.oxzdpn.cn/
<br>https://jf.iisxzf.cn/
<br>https://nv.ijxzvm.cn/
<br>https://nv.axznbh.cn/
<br>https://nv.xzruck.cn/
<br>https://nv.oxzdpn.cn/
<br>https://nv.iisxzf.cn/
<br>https://rl.ijxzvm.cn/
<br>https://rl.axznbh.cn/
<br>https://rl.xzruck.cn/
<br>https://rl.oxzdpn.cn/
<br>https://rl.iisxzf.cn/
<br>https://vb.ijxzvm.cn/
<br>https://vb.axznbh.cn/
<br>https://vb.xzruck.cn/
<br>https://vb.oxzdpn.cn/
<br>https://vb.iisxzf.cn/
<br>https://zr.ijxzvm.cn/
<br>https://zr.axznbh.cn/
<br>https://zr.xzruck.cn/
<br>https://zr.oxzdpn.cn/
<br>https://zr.iisxzf.cn/
<br>https://dh.ijxzvm.cn/
<br>https://dh.axznbh.cn/
<br>https://dh.xzruck.cn/
<br>https://dh.oxzdpn.cn/
<br>https://dh.iisxzf.cn/
<br>https://hx.ijxzvm.cn/
<br>https://hx.axznbh.cn/
<br>https://hx.xzruck.cn/
<br>https://hx.oxzdpn.cn/
<br>https://hx.iisxzf.cn/
<br>https://ln.ijxzvm.cn/
<br>https://ln.axznbh.cn/
<br>https://ln.xzruck.cn/
<br>https://ln.oxzdpn.cn/
<br>https://ln.iisxzf.cn/
<br>https://pd.ijxzvm.cn/
<br>https://pd.axznbh.cn/
<br>https://pd.xzruck.cn/
<br>https://pd.oxzdpn.cn/
<br>https://pd.iisxzf.cn/
<br>https://tt.ijxzvm.cn/
<br>https://tt.axznbh.cn/
<br>https://tt.xzruck.cn/
<br>https://tt.oxzdpn.cn/
<br>https://tt.iisxzf.cn/
<br>https://xj.ijxzvm.cn/
<br>https://xj.axznbh.cn/
<br>https://xj.xzruck.cn/
<br>https://xj.oxzdpn.cn/
<br>https://xj.iisxzf.cn/
<br>https://bz.ijxzvm.cn/
<br>https://bz.axznbh.cn/
<br>https://bz.xzruck.cn/
<br>https://bz.oxzdpn.cn/
<br>https://bz.iisxzf.cn/CI 触发策略也要明确。主干提交触发完整流水线。合并请求触发预合并流水线。夜间跑更重的兼容性测试、性能基线、安全扫描。夜间任务不替代提交级反馈。它补的是提交级流水线跑不起的慢检查。</p>
<p>一个可落地的 GitHub Actions 例子：</p>
<pre><code class="language-yaml">name: ci

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: gradle

      - name: Validate wrapper
        run: ./gradlew --version

      - name: Compile and static checks
        run: ./gradlew compileJava compileTestJava checkstyleMain checkstyleTest --no-daemon

      - name: Unit tests
        run: ./gradlew test --no-daemon

      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
</code></pre>
<p>这段配置不花哨。关键点在超时、并发取消、依赖缓存、检查顺序、报告留存。超时防止僵尸任务占资源。并发取消减少过期提交浪费。报告留存让失败可追溯。CI 不是“跑起来就行”。CI 要让人愿意看结果。</p>
<p>CI 失败处理是团队文化试金石。失败必须有人管。主干红了，修复优先级高于新功能。不能把红灯留给“下一个提交”。不能让“已知失败”长期挂在流水线里。一条失败用例被忽略三次，整个测试套件的可信度就开始掉。</p>
<p>我见过一个团队给流水线加“失败责任人自动提醒”。提交触发失败，机器人把日志摘要和最近提交人拉进临时会话。十分钟没人认领，升级到 Tech Lead。规则听起来硬。效果很好。红灯停留时间从平均四小时降到二十分钟。CI 的权威来自及时响应。</p>
<p>CI 还要管构建可重复性。本地能过，CI 不过，常见原因有：JDK 版本不一致、依赖锁缺失、环境变量隐式依赖、时区差异、文件大小写、测试顺序依赖。CI 环境要尽量声明式。版本写死。依赖锁提交。测试隔离。随机端口。临时目录。数据库容器化。不要让“CI 机器上就是不行”成为口头禅。</p>
<p>CI 的另一个隐形收益是提交习惯改变。流水线十五分钟跑完，人会倾向小步提交。小步提交让冲突小、审查快、回滚准。流水线一小时跑完，人会攒大提交。大提交让失败定位难、合并冲突多、回滚牵连广。工具反过来塑造行为。</p>
<p>CI 指标不要只看“构建次数”。看主干绿灯率、失败恢复时长、流水线时长 P95、失败原因分布、 flaky 测试比例。主干绿灯率低于 90%，先修流程。流水线 P95 超过十五分钟，先拆并行。flaky 测试超过 2%，先隔离并修复。指标用来找瓶颈，不用来排名。</p>
<p>持续交付把 CI 再往前推一步：让软件始终处于可发布状态。可发布不等于每天发布。可发布意味着构建、测试、部署验证链路可信。CI 是这条链路的入口。入口不稳，后面全是补丁。<a href="https://martinfowler.com/bliki/ContinuousDelivery.html">Martin Fowler 对持续交付的解释</a></p>
<h2>TDD 不是写测试，是控制设计节奏</h2>
<p>测试驱动开发的循环很短：先写一个失败测试，再写刚好让测试通过的实现，最后重构。红、绿、重构。红表示需求被表达成可执行断言。绿表示实现达到最小目标。重构表示结构被整理。三步都重要。跳过红，测试可能测的是已有实现。跳过绿，测试可能过度设计。跳过重构，测试会保护坏结构。<a href="https://martinfowler.com/bliki/TestDrivenDevelopment.html">Martin Fowler 对 TDD 的说明</a></p>
<p>TDD 最大的误会是“测试先行”。测试先行只是表面。TDD 真正作用是把设计决策切成小步。写测试时，开发者被迫想清楚输入、输出、边界、命名、依赖。实现前先面对接口。接口难测，往往设计有问题。依赖太深，往往职责没切开。断言难写，往往行为不清晰。</p>
<p>一个订单折扣的 Java 例子。先写失败测试：</p>
<pre><code class="language-java">import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.junit.jupiter.api.Assertions.assertEquals;

class DiscountPolicyTest {

    @Test
    void shouldApplyTenPercentDiscountForVipCustomer() {
        DiscountPolicy policy = new DiscountPolicy();
        BigDecimal discount = policy.discountFor(
                new Customer(&quot;C001&quot;, CustomerLevel.VIP),
                new BigDecimal(&quot;200.00&quot;)
        );
        assertEquals(new BigDecimal(&quot;20.00&quot;), discount);
    }
}
</code></pre>
<p>这时 <code>DiscountPolicy</code> 还不存在。测试编译失败。编译失败也是红。接着写最小实现：</p>
<pre><code class="language-java">import java.math.BigDecimal;

enum CustomerLevel { NORMAL, VIP }

record Customer(String id, CustomerLevel level) {}

class DiscountPolicy {
    BigDecimal discountFor(Customer customer, BigDecimal amount) {
        if (customer.level() == CustomerLevel.VIP) {
            return amount.multiply(new BigDecimal(&quot;0.10&quot;));
        }
        return BigDecimal.ZERO;
    }
}
</code></pre>
<p>测试通过。再补边界测试：VIP 金额为零、普通客户、金额为负、折扣上限。每个测试都推动一点实现。实现不会一次膨胀成“大而全”的折扣引擎。设计在测试压力下长出来。</p>
<p>TDD 的测试粒度值得讨论。单元测试测行为，不测私有方法。测可观察结果，不测内部调用顺序。测稳定契约，不测偶然实现。测试名字要像需求句子。一个失败测试，读名字就知道哪条业务规则破了。测试代码也是代码。重复夹具要抽。魔法数字要命名。断言要具体。</p>
<p>测试金字塔仍然有用。大量快速单元测试打底。少量集成测试验证模块协作。更少量端到端测试验证关键路径。端到端测试成本高、脆、慢。它们适合守关键用户旅程，不适合覆盖所有分支。<a href="https://martinfowler.com/articles/practicalTestPyramid.html">Martin Fowler 的实用测试金字塔</a></p>
<p>TDD 和测试覆盖率不是一回事。覆盖率能说明哪些代码被执行过，不能说明断言有没有效。为了覆盖率写“调用一下不断言”的测试，是自欺。覆盖率适合当雷达：核心模块低覆盖要查，新增代码低覆盖要问。不要把覆盖率当 KPI。KPI 一压，测试质量会变形。</p>
<p>TDD 也会遇到难点。遗留代码没有测试缝。依赖静态方法、全局状态、数据库直连。先写测试很难。做法不是一口气补全测试。找关键路径，引入接缝，先包一层可测接口。用特征测试锁定现有行为，再改结构。TDD 在遗留系统里更像“测试引导重构”，不是教科书式红绿循环。</p>
<p>TDD 写多了会有测试维护成本。测试重复、夹具复杂、断言过细，都会让重构变难。重构时测试大面积失败，团队会开始讨厌测试。测试应该测行为契约。实现重命名、方法抽取、内部结构调整，测试不该大面积红。测试对实现细节耦合太深，安全网就变成了铁丝网。</p>
<p>Kent Beck 的测试原则里提到，测试要隔离、可组合、快速、清晰、稳定。这些原则直接影响 TDD 可持续性。测试慢，循环断。测试不稳定，信任断。测试难读，维护断。测试只测行为，重构才有空间。<a href="https://kentbeck.github.io/TestDesiderata/">Kent Beck 的 Test Desiderata</a></p>
<p>TDD 对接口设计的影响很直接。先写测试，客户端视角先出现。开发者会自然减少参数、收窄返回类型、隐藏实现细节。测试难写时，常见信号是依赖太多。把依赖注入进来。把时间、随机数、网络、文件系统包成接口。把大方法拆成小职责。TDD 不是万能设计方法。它提供及时的设计反馈。</p>
<p>团队推行 TDD 不要从“全员必须 100% TDD”开始。先从缺陷密集模块、核心领域逻辑、新功能开始。给结对时间。给测试重构时间。代码评审看测试是否表达行为。迭代回顾看测试稳定性。三到四个迭代后，再看缺陷逃逸率和回归成本。TDD 的收益滞后，指标要选对。</p>
<h2>重构不是重写，是小步改善结构</h2>
<p>重构的定义很明确：在不改变外部行为的前提下，改善代码内部结构。关键词是“不改变外部行为”。大重写不是重构。换框架不是重构。顺手改需求不是重构。重构有安全边界。边界靠测试和 CI 守住。<a href="https://refactoring.com/">Refactoring 的定义与目录</a></p>
<p>重构的最小单位很小。重命名变量。抽取方法。内联临时变量。搬移字段。拆分循环。用卫语句替换嵌套条件。引入参数对象。消除重复。每次改动后跑测试。测试绿，继续。测试红，回退或修复。小步让错误范围可控。</p>
<p>一个常见坏味道：长方法里混着校验、计算、持久化、通知。重构前：</p>
<pre><code class="language-java">public void placeOrder(Order order) {
    if (order == null) {
        throw new IllegalArgumentException(&quot;order&quot;);
    }
    if (order.items().isEmpty()) {
        throw new IllegalArgumentException(&quot;empty&quot;);
    }
    BigDecimal total = BigDecimal.ZERO;
    for (Item item : order.items()) {
        total = total.add(item.price().multiply(BigDecimal.valueOf(item.quantity())));
    }
    if (total.compareTo(new BigDecimal(&quot;1000&quot;)) &gt; 0) {
        total = total.multiply(new BigDecimal(&quot;0.95&quot;));
    }
    orderRepository.save(order.withTotal(total));
    emailService.send(order.customerEmail(), &quot;Order placed&quot;);
}
</code></pre>
<p>先抽校验：</p>
<pre><code class="language-java">public void placeOrder(Order order) {
    validate(order);
    BigDecimal total = calculateTotal(order);
    orderRepository.save(order.withTotal(total));
    emailService.send(order.customerEmail(), &quot;Order placed&quot;);
}

private void validate(Order order) {
    if (order == null) {
        throw new IllegalArgumentException(&quot;order&quot;);
    }
    if (order.items().isEmpty()) {
        throw new IllegalArgumentException(&quot;empty&quot;);
    }
}
</code></pre>
<p>再抽金额计算：</p>
<pre><code class="language-java">private BigDecimal calculateTotal(Order order) {
    BigDecimal subtotal = subtotal(order);
    return applyDiscount(subtotal);
}

private BigDecimal subtotal(Order order) {
    BigDecimal total = BigDecimal.ZERO;
    for (Item item : order.items()) {
        total = total.add(item.price().multiply(BigDecimal.valueOf(item.quantity())));
    }
    return total;
}

private BigDecimal applyDiscount(BigDecimal total) {
    if (total.compareTo(new BigDecimal(&quot;1000&quot;)) &gt; 0) {
        return total.multiply(new BigDecimal(&quot;0.95&quot;));
    }
    return total;
}
</code></pre>
<p>代码变长了一点。职责清楚了。校验、计价、持久化、通知分开。下一步可以把计价搬到 <code>OrderPricing</code>。可以把通知改成领域事件。每次搬一点。测试一直跑。CI 一直绿。重构不是追求一步到位。重构是让下一步更容易。</p>
<p>重构需要安全网。单测覆盖行为。集成测试覆盖协作。CI 在每次提交跑安全网。没有安全网的重构，靠人眼和运气。人眼会漏。运气会用完。重构前先补特征测试，锁定现有行为。哪怕代码丑，先有可验证基线。再动结构。</p>
<p>重构和技术债有关系。技术债不是所有丑代码。技术债是当前选择带来的未来成本。有些债是主动借的：为了赶市场先做简单方案。有些债是被动欠的：设计没跟上变化。重构是还债方式之一。还债要有优先级。影响交付速度的债先还。高频修改文件的债先还。缺陷密集模块的债先还。没人碰的丑代码可以排后面。<a href="https://martinfowler.com/bliki/TechnicalDebt.html">Martin Fowler 对技术债的解释</a></p>
<p>重构要控制提交大小。一个提交只做一类结构改动。重命名和逻辑修改混在一起，评审看不出风险。格式化和大范围搬移混在一起，diff 噪音淹没关键变化。小提交让回滚容易。CI 失败时，定位范围小。代码评审时，讨论焦点清楚。</p>
<p>重构和代码评审要配合。评审者看命名是否表达意图。看方法是否过长。看条件嵌套是否可读。看重复是否该抽。看测试是否保护行为。评审不是风格警察。评审是结构守门。团队可以把高频坏味道写进评审清单。清单短而具体。太长没人看。</p>
<p>重构不是开发者的私人爱好。它要进入迭代计划。每个故事留一点结构改善时间。每次缺陷修复顺手清理相关坏味道。每个迭代安排一笔技术债偿还。不要把所有重构塞进“技术债冲刺”。冲刺结束，债又回来。持续小步更稳。</p>
<p>重构也有停止条件。结构足够表达当前需求。修改成本可接受。测试清晰。团队能读懂。继续抽象可能过度设计。为了“未来可能变化”加多层接口，常常把当前变化挡住。重构服务于变化。变化没来，抽象先等。</p>
<h2>三者的咬合关系</h2>
<p>CI 提供反馈速度。TDD 提供反馈质量。重构提供结构演化。三者组成一个循环。写失败测试，跑测试，写实现，跑测试，重构，提交，CI 验证。循环越短，团队越敢改。</p>
<p>CI 没有 TDD，测试可能覆盖不足。流水线绿，不代表行为对。测试可能只测编译、只测 happy path、只测实现细节。CI 变成“构建通过器”。集成错误发现得晚，回归缺陷漏得多。</p>
<p>TDD 没有 CI，本地测试绿，主干可能红。多人并行开发，依赖版本、环境差异、测试顺序问题会在集成时爆发。TDD 的快速反馈局限在个人机器。团队级反馈缺失。</p>
<p>重构没有 CI，结构改善像走钢丝。本地测试可能过，集成环境可能挂。大范围搬移后，问题在发布前才暴露。团队会害怕重构。代码结构逐渐僵化。</p>
<p>CI 没有重构，流水线会越来越慢。测试越堆越多，重复夹具越积越厚，构建脚本越来越绕。没有人整理结构，CI 维护成本上升。最后大家开始跳过慢测试。反馈质量下降。</p>
<p>TDD 没有重构，测试会保护坏设计。实现越来越绕，测试越来越多。每个新需求都要在旧结构上打补丁。测试通过，代码难读。开发者开始绕过测试。TDD 变成形式。</p>
<p>重构没有 TDD，安全网靠人。改完靠手点、靠测试同学、靠线上观察。反馈慢，风险高。重构频率下降。技术债上涨。</p>
<p>三者一起，行为才稳定。测试表达行为。重构保持结构。CI 验证集成。一个提交从本地到主干，经过同一组约束。约束不是负担。约束让变化可控。</p>
<h2>落地时容易踩的坑</h2>
<p>第一个坑：把 CI 当运维项目。CI 由平台团队搭好，开发团队只负责提交。流水线失败，平台团队修。测试失败，开发团队说“环境问题”。CI 变成外部服务。正确做法是开发团队拥有流水线。谁提交，谁看红灯。谁写测试，谁维护测试稳定性。平台团队提供能力，不背业务失败。</p>
<p>第二个坑：TDD 变成测试数量竞赛。每个方法都要有测试。每个分支都要断言。测试代码比生产代码多三倍。维护成本爆炸。TDD 的目标是设计反馈和回归保护。测试要覆盖重要行为。边缘分支按风险补。不要为了数量写测试。</p>
<p>第三个坑：重构提交太大。一次改十几个文件。重命名、抽接口、改逻辑、调格式。评审看不动。CI 红了，不知道哪步错。回滚牵连多。重构要小步。一个提交一个意图。测试频繁跑。</p>
<p>第四个坑：流水线只跑单元测试。集成问题到预发才暴露。数据库迁移、消息序列化、HTTP 契约、配置加载，单元测试覆盖不到。补集成测试。数量不用多。关键协作路径要覆盖。端到端测试守核心旅程。测试分层，各司其职。</p>
<p>第五个坑：flaky 测试长期存在。今天红明天绿。团队开始重跑。重跑三次通过就合并。flaky 测试会训练团队忽略红灯。发现 flaky，隔离、修复、加检测。不要长期挂“已知不稳定”。测试可信度一旦掉，CI 权威就没了。</p>
<p>第六个坑：重构没有业务价值叙事。跟产品经理说“我们要重构”，容易被当成技术自嗨。换一种说法：这个模块每次改需求要五天，重构后预计两天。这个缺陷反复出现，根因是结构耦合，重构能降低复发。用交付数据说话。重构是投资，不是美容。</p>
<p>第七个坑：TDD 只在 kata 里练。工作中不写。原因是“需求不清”“时间不够”“遗留代码太难”。需求不清时，TDD 反而能逼出例子。时间不够时，先写关键测试。遗留代码难时，先找接缝。练习要贴生产代码。每周挑一个真实缺陷，先写复现测试，再修。团队会看到 TDD 的直接价值。</p>
<p>第八个坑：CI 只检查代码，不检查部署。构建产物能部署吗？配置能加载吗？数据库迁移能跑吗？健康检查能过吗？持续交付要求部署链路可验证。CI 后面接部署流水线。环境要可重复。部署脚本要版本化。回滚要演练。</p>
<h2>一个可执行的团队习惯</h2>
<p>早上站会前看主干状态。红灯优先处理。新增失败用例当天认领。流水线超过十五分钟，迭代内安排优化。测试不稳定，进入缺陷队列。重构任务进入故事拆分。每个故事留结构改善时间。代码评审看测试行为。回顾会看失败恢复时长和 flaky 比例。习惯不花哨。坚持两个季度，变化会很明显。</p>
<p>新项目启动时，先搭最小 CI。编译、单测、静态检查。再写第一批 TDD 测试。核心领域逻辑用 TDD。基础设施代码用集成测试。第一周就建立重构习惯：小步提交，测试保护，评审看结构。不要等代码烂了再补。</p>
<p>遗留项目改造时，不要全面开花。选一个高频修改模块。补特征测试。搭模块级 CI。做小步重构。度量修改前置时间、缺陷率、测试稳定性。三个月后复盘。有效再推广。全面推行容易反弹。局部成功更有说服力。</p>
<p>团队角色也要清楚。开发者对测试和重构负责。Tech Lead 对流水线质量和架构边界负责。产品经理对技术债优先级有知情权。运维对部署链路负责。责任不清，实践会变成口号。</p>
<p>工具选择不是核心。GitHub Actions、GitLab CI、Jenkins、Buildkite 都能做 CI。JUnit、TestNG、Vitest、pytest 都能写 TDD。IDE 重构工具都能帮忙。核心是反馈时间、测试可信度、重构小步。工具换得再勤，习惯不对，效果一样。</p>
<p>代码示例再补一个“先测试后修复缺陷”的流程。线上发现空购物车下单报错。先写复现测试：</p>
<pre><code class="language-java">@Test
void shouldRejectEmptyCartWhenPlacingOrder() {
    OrderService service = new OrderService(repository, emailService);
    Order order = new Order(&quot;O001&quot;, List.of(), &quot;a@example.com&quot;);

    assertThrows(IllegalArgumentException.class, () -&gt; service.placeOrder(order));
    verifyNoInteractions(repository);
    verifyNoInteractions(emailService);
}
</code></pre>
<p>测试红。修实现。测试绿。再重构校验逻辑。提交。CI 跑全量测试。这个流程把缺陷变成资产。下次同类问题会被测试挡住。缺陷修复不再靠记忆。</p>
<p>TDD 的测试命名也值得统一。用“应该……当……”或“given/when/then”都行。团队选一种。名字要能读。不要 <code>test1</code>、<code>testOrder</code>、<code>testSuccess</code>。失败时日志里第一眼看到名字。名字清楚，排查快一半。</p>
<p>CI 日志要可读。失败步骤高亮。测试报告直接展示失败用例和堆栈。构建产物保留。环境信息打印。不要让开发者下载巨型日志手工搜。流水线是产品。产品体验差，使用率低。</p>
<p>重构工具要会用。IDE 的 Rename、Extract Method、Inline、Move Class 比手工改安全。自动重构后立刻跑测试。不要一次点十个重构再跑。小步验证。版本控制提交要清晰。重构提交和功能提交分开。评审和回滚都轻松。</p>
<h2>度量与反思</h2>
<p>CI 看四个数：主干绿灯率、失败恢复时长、流水线 P95 时长、flaky 比例。TDD 看三个数：新增代码测试覆盖、缺陷逃逸率、回归缺陷修复时长。重构看三个数：高频文件修改前置时间、重复代码趋势、模块复杂度趋势。指标不要太多。多了会失真。</p>
<p>度量要避免激励错位。按测试数量排名，会写出大量低价值测试。按重构行数排名，会制造大提交。按 CI 构建次数排名，会频繁空跑。度量用于团队复盘，不用于个人考核。数据背后要问原因。红灯多，是测试不稳还是提交太大？流水线慢，是测试多还是并行不够？重构少，是没时间还是没安全网？</p>
<p>复盘要具体。不要说“加强测试意识”。说“支付模块 flaky 用例本周清零”。不要说“优化流水线”。说“单测并行后 P95 从 22 分钟降到 11 分钟”。不要说“推进重构”。说“订单计价逻辑从服务类抽到领域对象，修改前置时间目标降 30%”。具体动作才能落地。</p>
<h2>结语</h2>
<p>CI、TDD、重构不是敏捷的装饰。它们决定团队能不能小步走、敢不敢改、改完能不能信。CI 把集成反馈变成日常。TDD 把行为约束变成设计压力。重构把结构改善变成持续动作。三件事互相支撑。缺一件，另外两件都会走形。</p>
<p>团队不必一天做到完美。先让主干常绿。再让核心逻辑有行为测试。再让重构进入每个迭代。每一步都小。每一步都可验证。半年后回看，交付节奏、缺陷率、代码可读性会给出答案。敏捷不是更快地堆功能。敏捷是更稳地响应变化。工程实践是这份稳的来源。</p>